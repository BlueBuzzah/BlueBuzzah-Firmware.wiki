# Synchronization Protocol

PRIMARY-SECONDARY bilateral synchronization protocol for coordinated therapy.

**Implementation**: `sync_protocol.h`, `sync_protocol.cpp`

## Overview

### Core Principles

1. **PRIMARY commands, SECONDARY obeys**: All motor activations initiated by PRIMARY
2. **Dynamic latency measurement**: PING/PONG with EMA smoothing
3. **Keepalive monitoring**: Connection health via the unified PING/PONG exchange (no separate heartbeat message)

### Sync Command Types

| Command | Direction | Purpose |
|---------|-----------|---------|
| `START_SESSION` | P→S | Begin therapy session |
| `PAUSE_SESSION` | P→S | Pause active session |
| `RESUME_SESSION` | P→S | Resume paused session |
| `STOP_SESSION` | P→S | End therapy session |
| `MC` (MACROCYCLE) | P→S | Batched therapy events (up to 12 per message) — the therapy path |
| `MC_ACK` (MACROCYCLE_ACK) | S→P | Acknowledge a macrocycle |
| `PING` | P→S | Latency measurement + keepalive |
| `PONG` | S→P | Latency measurement response |
| `DEBUG_FLASH` | P→S | Synchronized debug LED flash |
| `BUZZ` | — | Reserved / unused (see note) |
| `DEACTIVATE` | — | Reserved / unused (see note) |

> **Reserved types:** `BUZZ` and `DEACTIVATE` exist in the `SyncCommandType` enum and have factory/string-table entries, but neither is sent on the wire. Single-motor activation was superseded by `MC` batching, and motor turn-off is handled locally by the SECONDARY's paired activate/deactivate `ActivationQueue` — no over-the-air `DEACTIVATE` is emitted. They carry no payload parameters; if ever serialized they would be `BUZZ:seq|<micros>` / `DEACTIVATE:seq|<micros>` (the `<micros>` timestamp is the construction time the constructor stamps, not `0`).

## Message Format

All sync messages share one wire format: a colon separates the command name from its fields, and every field after that is pipe-delimited. Values are **positional** (no keys):

```
COMMAND:sequence_id|timestamp|value|value|...
```

| Field | Type | Description |
|-------|------|-------------|
| COMMAND | string | Command name (e.g., `START_SESSION`, `PING`, `MC`) |
| sequence_id | uint32 | Monotonically increasing ID |
| timestamp | uint64 | Construction time in microseconds since boot (`getMicros()`), always emitted; carries T1 for PING; ignored by the receiver (but still non-zero) for commands that don't use it, e.g. PONG / MC_ACK |
| value... | positional | Optional payload values, pipe-delimited |

- Field delimiter: `|` (pipe)
- Message terminator: `0x04` (EOT) — appended by the BLE manager, not by `serialize()`
- 64-bit values larger than 32 bits are split into high/low parts (ARM Cortex-M4 has no 64-bit `printf`)

### Examples

```
START_SESSION:1|50000
PING:5|1000000
PONG:5|1000550|1000500|1000600
MC:7|0|5050000|0|12345|100|12|0,0,100|167,1,100,7|...
MC_ACK:7|5050120
```

> `serialize()` **always** emits the `seq|timestamp` pair. The timestamp is the message's **construction time** (`getMicros()`, microseconds since boot, set by the `SyncCommand` constructor) — it is **not** `0` at runtime. `createPingWithT1` overrides it with T1; for messages that don't use it (`PONG`, `MC_ACK`, session control) the receiver ignores the field, but it still carries a construction-time value. When the timestamp exceeds 32 bits (uptime > ~71 min) it is emitted as `tsHigh` immediately followed by `tsLow` zero-padded to 9 digits, concatenated into the single timestamp field (no extra pipe).
>
> `PING:5|1000000` carries T1 in the timestamp field. In `PONG:5|1000550|1000500|1000600` the first field is the PONG's construction time (ignored by the PTP math); T2 and T3 follow as positional data values, plus two more anchor values when [connection-anchor timestamping](#connection-anchor-timestamping-experimental) is enabled. T1/T3 are stamped at SoftDevice handoff, not at message creation — see [Transmit Timestamping](#transmit-timestamping). The `MC` macrocycle format is separate and has no `timestamp` field (see [MACROCYCLE Command](#macrocycle-command)).

## PING/PONG Latency Measurement

Runtime latency measurement for synchronization compensation.

### Protocol Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'primaryColor': '#0d3a4d',
  'primaryTextColor': '#fafafa',
  'primaryBorderColor': '#35B6F2',
  'lineColor': '#35B6F2',
  'secondaryColor': '#05212D',
  'tertiaryColor': '#0a0a0a',
  'background': '#0a0a0a',
  'actorBkg': '#0d3a4d',
  'actorBorder': '#35B6F2',
  'actorTextColor': '#fafafa',
  'actorLineColor': '#35B6F2',
  'signalColor': '#35B6F2',
  'signalTextColor': '#fafafa',
  'labelBoxBkgColor': '#05212D',
  'labelBoxBorderColor': '#35B6F2',
  'labelTextColor': '#fafafa',
  'loopTextColor': '#fafafa',
  'noteBkgColor': '#05212D',
  'noteBorderColor': '#35B6F2',
  'noteTextColor': '#fafafa',
  'activationBkgColor': '#0d3a4d',
  'activationBorderColor': '#35B6F2',
  'sequenceNumberColor': '#fafafa'
}}}%%
sequenceDiagram
    participant P as PRIMARY
    participant S as SECONDARY

    P->>S: PING:seq|T1
    Note over S: Receives, replies with T2, T3
    S->>P: PONG:seq|tx_micros|T2|T3
    Note over P: Calculate RTT and PTP offset
```

### Measurement Algorithm

PRIMARY measures round-trip time and calculates one-way latency:

```cpp
uint32_t rtt = pong_received_time - ping_sent_time;
uint32_t oneWayLatency = rtt / 2;
```

### EMA Smoothing

Latency values are smoothed using Exponential Moving Average:

| Parameter | Value | Description |
|-----------|-------|-------------|
| Alpha (α) | 0.3 | Smoothing factor (`EMA_ALPHA_NUM`/`EMA_ALPHA_DEN` = 3/10) |
| MIN_SAMPLES | 3 | Minimum samples before using smoothed value and before outlier rejection arms |
| OUTLIER_MULT | 3 | Reject if > 3x current average |

```cpp
// EMA formula: new = α * measured + (1-α) * previous
smoothedLatency = (3 * oneWay + 7 * smoothedLatency) / 10;

// Outlier rejection (only after MIN_SAMPLES collected)
if (_sampleCount >= MIN_SAMPLES && oneWay > OUTLIER_MULT * smoothedLatency) {
    return;  // Reject spike, keep previous value
}
```

### Usage

- PING/PONG probing occurs periodically during therapy
- PRIMARY uses smoothed latency to schedule local motor activation
- Ensures both gloves buzz within acceptable sync window

## PTP-Style Clock Synchronization

BlueBuzzah uses a simplified IEEE 1588 PTP algorithm for clock offset calculation.

### Four-Timestamp Model

| Timestamp | Device | Description |
|-----------|--------|-------------|
| T1 | PRIMARY | PING send time |
| T2 | SECONDARY | PING receive time |
| T3 | SECONDARY | PONG send time |
| T4 | PRIMARY | PONG receive time |

### Offset Calculation

```cpp
// Round-trip time
RTT = (T4 - T1) - (T3 - T2)

// Clock offset (SECONDARY ahead = positive)
offset = ((T2 - T1) + (T3 - T4)) / 2
```

### Transmit Timestamping

T1 (PING sent) and T3 (PONG sent) are stamped at **SoftDevice handoff** — the moment the BLE stack accepts the packet — rather than at message creation. Both PING and PONG are enqueued as deferred-stamp TX entries and the timestamp is filled by the `onTxStamped` callback as the TX queue drains. This removes variable main-loop queuing delay from every PTP sample, which would otherwise appear as asymmetric propagation bias.

**Stale-PONG rejection:** PRIMARY validates that a PONG's sequence number matches the in-flight PING (`pingSeq`). A late PONG from a previous PING is discarded without consuming keepalive credit, so it cannot poison an offset sample or trigger a false timeout.

### Quality Filtering (initial convergence)

During initial sync, samples pass RTT and MAD-based outlier filters:

| Filter | Threshold | Purpose |
|--------|-----------|---------|
| RTT Quality | 60ms | Reject retransmission-affected samples |
| Offset Outlier | 5ms | Reject sudden jumps from EMA |

### Maintenance-Mode Quality Gates (post-convergence)

After sync has converged, each maintenance sample passes three gates in order before updating the EMA, so a single bad exchange cannot corrupt the offset mid-therapy:

| Gate | Rule | Purpose |
|------|------|---------|
| RTT hard ceiling | RTT ≤ 60ms | Discard retransmission-polluted exchanges |
| Lucky-packet | RTT ≤ minRTT + 10ms | Select low-jitter packets where the PTP symmetry assumption holds; the tracked `minRTT` decays up 200µs/sample to adapt if the link degrades |
| Innovation gate | jump ≤ 5ms, else reject | Reject transient jumps; if a jump persists 5 consecutive samples, **hard re-anchor** to the new value (treated as a genuine clock step) |

Drift rate is measured over a dedicated ≥500ms wall-time window (separate `_driftAnchor` pair) so the faster 4Hz therapy cadence cannot starve drift estimation of a long-enough interval.

### EMA Smoothing

Clock offset uses slow EMA (α = 0.1) for stability:
- Requires 5 valid samples before sync considered reliable
- Outliers >5ms from smoothed value are rejected

## Connection-Anchor Timestamping (Experimental)

> **Status:** Off by default (`SYNC_ANCHOR_TIMESTAMPING_ENABLED = 0`). Both gloves must be built with the same flag value — the flag changes the PONG wire format, so mismatched builds are incompatible.

Instead of inferring offset from round-trip timing, each glove hardware-timestamps the *same* BLE connection event and compares the two readings directly, sidestepping path-asymmetry error.

- A radio-notification ISR (SWI1, priority 2) fires ~800µs before each connection event and records the local `getMicros()` value into a 16-slot ring (`radio_anchor` module).
- SECONDARY attaches its most recent rx anchor to the PONG using a **6-data-field** wire format (`createPongWithAnchor`): `T2High|T2Low|T3High|T3Low|AnchorHigh|AnchorLow`. PRIMARY detects it via the presence of data field 4; legacy 2- and 4-field PONGs fall back to plain PTP.
- PRIMARY pairs that anchor with its own anchor of the same event and computes `anchorOffset = secondaryAnchor − primaryAnchor − SYNC_ANCHOR_BIAS_US`.
- A pre-filter rejects anchor pairs deviating > 1.5ms (`SYNC_ANCHOR_PREFILTER_US`) from the converged PTP median, falling back to PTP for that sample.

`SYNC_ANCHOR_BIAS_US` is a bench-calibration constant (default 0) for central-vs-peripheral timing asymmetry and must be characterized on hardware before the path is enabled. Dual-link PRIMARY (phone + SECONDARY) can suppress or mis-pair anchors; use with caution.

## PHY Change Detection

When BLE PHY upgrades (1M → 2M), RTT characteristics change significantly:

| PHY Mode | Typical RTT |
|----------|-------------|
| 1M | ~20ms |
| 2M | ~10-15ms |

The firmware detects PHY changes via `BLE_GAP_EVT_PHY_UPDATE` and:
1. Resets RTT latency statistics
2. Resets path asymmetry tracking
3. Conditionally resets clock sync if few samples collected

Only PHY changes on the glove link count; a phone PHY change is ignored. If sync is reset, PINGs run at the 70ms acquire cadence until it is valid again, so it reconverges in ~350ms.

## Path Asymmetry Tracking

Path asymmetry occurs when PRIMARY handles multiple BLE connections (phone + SECONDARY), causing different latencies on outbound vs return paths.

### Measurement

```cpp
asymmetry = (T2 - T1) - (T4 - T3)  // Outbound minus return
```

- **Positive asymmetry**: Outbound path slower
- **Negative asymmetry**: Return path slower

### Configuration

| Constant | Value | Description |
|----------|-------|-------------|
| `SYNC_ASYMMETRY_CORRECTION_ENABLED` | 0 | Phase 1: measurement only |
| `SYNC_ASYMMETRY_MIN_SAMPLES` | 10 | Samples before correction |
| `SYNC_ASYMMETRY_MAX_CORRECTION_US` | 20000 | Maximum correction cap |

### Current Status

**Phase 1 (current)**: Measurement and logging only - asymmetry values visible in debug output but not applied to offset calculation.

**Phase 2 (future)**: Active correction when enabled via feature flag.

## MACROCYCLE Command

The therapy path. PRIMARY batches a whole macrocycle of events into a single `MC` message instead of sending motors one at a time. SECONDARY applies the clock offset once to `baseTime`, schedules every event on its `ActivationQueue`, and replies `MC_ACK`.

### Wire Format (V5)

```
MC:seq|baseHigh|baseLow|offHigh|offLow|dur|count|d,f,a[,fo]|d,f,a[,fo]|...
```

| Field | Description |
|-------|-------------|
| seq | Sequence number, echoed in `MC_ACK` |
| baseHigh / baseLow | High/low 32 bits of `baseTime` (µs, PRIMARY clock) — split to preserve full µs precision and avoid 64-bit `printf` on Cortex-M4 |
| offHigh / offLow | High/low 32 bits of the signed `clockOffset` (µs) |
| dur | Common motor ON duration for every event in this macrocycle (ms) |
| count | Number of events that follow (typically 12: 3 patterns × 4 fingers) |
| d | Delta from `baseTime` to this event's activation (ms) |
| f | Finger index (0-3: Index, Middle, Ring, Pinky) |
| a | Amplitude percentage (0-100) |
| fo | Frequency offset (**optional**, omitted when 0): `fo = (freqHz − 200) / 5`, decoded as `freqHz = 200 + fo × 5` (`MACROCYCLE_FREQ_BASE` = 200, `MACROCYCLE_FREQ_STEP` = 5) |

### Example

```
MC:1|0|5050000|0|12345|100|12|0,0,100|167,1,100|334,2,100,7|...
```

Macrocycle seq 1, `baseTime` = 5050000µs, offset +12345µs, 100ms ON per event, 12 events. The first event fires `baseTime + 0ms` on finger 0 at 100% (no `fo` → frequency unchanged); the third fires `baseTime + 334ms` on finger 2 at 100% with `fo=7` → 235Hz.

### MACROCYCLE_ACK

```
MC_ACK:seq|<micros>
```

SECONDARY's acknowledgement carries no payload. Its always-present timestamp field holds the ACK's construction time (`getMicros()`), which PRIMARY ignores — ACK matching keys on `seq`.

### Frequency Randomization

For the Custom vCR profile, motor frequency is randomized per finger at the start of each pattern cycle and carried in each event's `fo` field (there is no `BUZZ` traffic):

- PRIMARY draws `freq = frequencyMin + random(0, steps+1) × 5`, where `steps = (frequencyMax − frequencyMin) / 5`.
- The default range is **210-260 Hz** in 5 Hz steps; the range is profile-configurable via `setFrequencyRange(minHz, maxHz)`.
- Each finger gets an independent random frequency, encoded as `fo` in the `MC` event and decoded by SECONDARY.

## Keepalive Protocol

Connection health monitoring is unified with clock sync — there is no separate heartbeat message. Every PING doubles as a keepalive (it proves PRIMARY is alive), and every PONG proves SECONDARY is alive.

### Parameters

| Parameter | Value |
|-----------|-------|
| Interval (acquiring) | 70ms until clock sync is valid (`SYNC_ACQUIRE_INTERVAL_MS`) |
| Interval (idle) | 1 second (`KEEPALIVE_INTERVAL_MS`) |
| Interval (therapy) | 250ms / 4Hz (`SYNC_ACTIVE_INTERVAL_MS`) |
| Timeout | 6 seconds (`KEEPALIVE_TIMEOUT_MS`, 6 missed) |

### Connection Loss Detection

SECONDARY monitors PING reception:

```cpp
if (millis() - lastKeepaliveReceived > KEEPALIVE_TIMEOUT_MS) {
    // 6 missed PINGs = connection lost
    stopAllMotors();
    transitionTo(CONNECTION_LOST);
}
```

## Session Control Commands

### START_SESSION

```
START_SESSION:seq|timestamp
```

PRIMARY sends when user starts therapy. SECONDARY begins accepting therapy commands.

### PAUSE_SESSION

```
PAUSE_SESSION:seq|timestamp
```

Temporarily halts therapy. Motors stop, timer freezes.

### RESUME_SESSION

```
RESUME_SESSION:seq|timestamp
```

Resumes paused session from where it stopped.

### STOP_SESSION

```
STOP_SESSION:seq|timestamp
```

Ends therapy session. Motors off, session state cleared.

## Clock Synchronization

The `SimpleSyncProtocol` class handles clock offset calculation:

```cpp
// Calculate offset between PRIMARY and SECONDARY clocks
int64_t offset = secondaryTime - primaryTime;

// Apply compensation to timestamp
uint64_t compensated = timestamp - offset;
```

### Offset Usage

- Positive offset: SECONDARY clock is ahead
- Negative offset: SECONDARY clock is behind
- Applied when scheduling motor activation

## Timing Constants

From `config.h`:

| Constant | Value | Description |
|----------|-------|-------------|
| `SYNC_ACQUIRE_INTERVAL_MS` | 70 | PING cadence until clock sync is valid (cold or warm start) |
| `KEEPALIVE_INTERVAL_MS` | 1000 | PING cadence when idle (1Hz, unified keepalive + clock sync) |
| `SYNC_ACTIVE_INTERVAL_MS` | 250 | PING cadence during therapy (4Hz) |
| `KEEPALIVE_TIMEOUT_MS` | 6000 | 6 missed PINGs = connection lost |
| `SYNC_TIMEOUT_MS` | 2000 | Sync command timeout |
| `SYNC_RTT_QUALITY_THRESHOLD_US` | 60000 | RTT filter threshold (60ms) |
| `SYNC_OUTLIER_THRESHOLD_US` | 5000 | Offset outlier threshold (5ms) |
| `SYNC_LUCKY_RTT_MARGIN_US` | 10000 | Lucky-packet gate: accept RTT ≤ minRTT + 10ms |
| `SYNC_MIN_RTT_DECAY_US` | 200 | Per-sample upward creep of tracked minRTT |
| `SYNC_INNOVATION_GATE_US` | 5000 | Reject offset jumps > 5ms (unless persistent) |
| `SYNC_INNOVATION_REJECT_LIMIT` | 5 | Persistent jumps trigger hard re-anchor |

## Implementation Details

### Sequence Generator

```cpp
class SequenceGenerator {
    uint32_t next();  // Returns monotonically increasing ID
    void reset();     // Reset to 1
};

extern SequenceGenerator g_sequenceGenerator;
```

### SyncCommand Class

Factory methods for creating commands:

```cpp
SyncCommand::createStartSession(sequenceId);
SyncCommand::createPauseSession(sequenceId);
SyncCommand::createResumeSession(sequenceId);
SyncCommand::createStopSession(sequenceId);
SyncCommand::createDeactivate(sequenceId);                 // reserved (not sent on the wire)
SyncCommand::createPing(sequenceId);                       // PING without timestamp
SyncCommand::createPingWithT1(sequenceId, t1);             // PING carrying T1
SyncCommand::createPong(sequenceId);                       // PONG without timestamps
SyncCommand::createPongWithTimestamps(sequenceId, t2, t3); // PONG carrying T2, T3
SyncCommand::createPongWithAnchor(sequenceId, t2, t3, anchorUs); // experimental anchor form
SyncCommand::createDebugFlash(sequenceId);
SyncCommand::createDebugFlashWithTime(sequenceId, flashTime);
SyncCommand::createMacrocycleAck(sequenceId);
```

> There is **no** `createBuzz` factory — the `BUZZ` enum value is reserved/unused. Macrocycles are serialized through `SyncCommand::serializeMacrocycle(buffer, size, macrocycle)` rather than a `create…` factory.

### Serialization

```cpp
SyncCommand cmd = SyncCommand::createPingWithT1(5, 1000000);
char buffer[128];
cmd.serialize(buffer, sizeof(buffer));
// Result: "PING:5|1000000"
```

### Deserialization

```cpp
SyncCommand received;
if (received.deserialize("PING:5|1000000")) {
    SyncCommandType type = received.getType();
    uint32_t seq = received.getSequenceId();
    uint64_t ts = received.getTimestamp();  // T1 for PING
}
```

## Related Documentation

- [System Concepts](System-Concepts) - Overview of bilateral sync
- [Architecture](Architecture) - SyncProtocol module design
- [BLE Protocol](BLE-Protocol) - Phone command interface
- [Boot Sequence](Boot-Sequence) - Connection establishment
