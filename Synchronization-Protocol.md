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
| `BUZZ` | P→S | Activate a single motor |
| `DEACTIVATE` | P→S | Deactivate motor |
| `MC` (MACROCYCLE) | P→S | Batched therapy events (12 per message) — primary therapy path |
| `MC_ACK` (MACROCYCLE_ACK) | S→P | Acknowledge a macrocycle |
| `PING` | P→S | Latency measurement + keepalive |
| `PONG` | S→P | Latency measurement response |
| `DEBUG_FLASH` | P→S | Synchronized debug LED flash |

## Message Format

All sync messages share one wire format: a colon separates the command name from its fields, and every field after that is pipe-delimited. Values are **positional** (no keys):

```
COMMAND:sequence_id|timestamp|value|value|...
```

| Field | Type | Description |
|-------|------|-------------|
| COMMAND | string | Command name (e.g., `BUZZ`, `PING`, `MC`) |
| sequence_id | uint32 | Monotonically increasing ID |
| timestamp | uint64 | Microseconds since boot (`0` when the command doesn't use it, e.g. PONG) |
| value... | positional | Optional payload values, pipe-delimited |

- Field delimiter: `|` (pipe)
- Message terminator: `0x04` (EOT) — appended by the BLE manager, not by `serialize()`
- 64-bit values larger than 32 bits are split into high/low parts (ARM Cortex-M4 has no 64-bit `printf`)

### Examples

```
START_SESSION:1|50000
BUZZ:42|1234567890|0|100|100|235
PING:5|1000000
PONG:5|0|1000500|1000600
MC_ACK:42|0
```

> `PING:5|1000000` carries T1 in the timestamp field. `PONG:5|0|1000500|1000600` carries T2 and T3 as positional values (timestamp field unused → `0`), and optionally two more anchor values when [connection-anchor timestamping](#connection-anchor-timestamping-experimental) is enabled. T1/T3 are stamped at SoftDevice handoff, not at message creation — see [Transmit Timestamping](#transmit-timestamping).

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
    S->>P: PONG:seq|0|T2|T3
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
| Alpha (α) | 0.3 | Smoothing factor (3/10) |
| MIN_SAMPLES | 3 | Minimum samples before using smoothed value |
| OUTLIER_MULT | 2 | Reject if > 2x current average |

```cpp
// EMA formula: new = α * measured + (1-α) * previous
smoothedLatency = (3 * oneWay + 7 * smoothedLatency) / 10;

// Outlier rejection
if (oneWay > 2 * smoothedLatency) {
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

This ensures synchronization converges within ~5 seconds after PHY upgrade.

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

## BUZZ Command

Single-motor activation command from PRIMARY to SECONDARY.

> **Note:** During an active therapy session, events are not sent one-by-one — PRIMARY batches 12 events into a single `MC` (MACROCYCLE) message (see the firmware `SYNCHRONIZATION_PROTOCOL.md` for the MACROCYCLE format). `BUZZ` remains the single-event form.

### Format

```
BUZZ:sequence_id|timestamp|finger|amplitude|duration_ms|frequency_hz
```

| Field | Range | Description |
|-------|-------|-------------|
| finger | 0-3 | Finger index (Index, Middle, Ring, Pinky) |
| amplitude | 0-100 | Intensity percentage |
| duration_ms | 10-1000 | Motor ON time in milliseconds |
| frequency_hz | 210-260 | Motor frequency in Hz (Custom vCR) |

### Example

```
BUZZ:42|1234567890|0|100|100|235
```

Activates finger 0 (Index) at 100% amplitude for 100ms at 235Hz.

### Frequency Randomization

For Custom vCR profile, motor frequency is randomized at the start of each pattern cycle:
- Range: 210-260 Hz in 5 Hz steps (210, 215, 220, ..., 260)
- Each finger gets an independent random frequency
- PRIMARY computes frequencies and sends to SECONDARY via BUZZ command

## Keepalive Protocol

Connection health monitoring is unified with clock sync — there is no separate heartbeat message. Every PING doubles as a keepalive (it proves PRIMARY is alive), and every PONG proves SECONDARY is alive.

### Parameters

| Parameter | Value |
|-----------|-------|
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
SyncCommand::createBuzz(sequenceId, finger, amplitude, durationMs, frequencyHz);
SyncCommand::createPingWithT1(sequenceId, t1);            // PING carrying T1
SyncCommand::createPongWithTimestamps(sequenceId, t2, t3);// PONG carrying T2, T3
SyncCommand::createPongWithAnchor(sequenceId, t2, t3, anchorUs); // experimental anchor form
SyncCommand::createStartSession(sequenceId);
SyncCommand::createPauseSession(sequenceId);
SyncCommand::createResumeSession(sequenceId);
SyncCommand::createStopSession(sequenceId);
```

### Serialization

```cpp
SyncCommand cmd = SyncCommand::createBuzz(42, 0, 100, 100, 235);
char buffer[128];
cmd.serialize(buffer, sizeof(buffer));
// Result: "BUZZ:42|1234567890|0|100|100|235"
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
