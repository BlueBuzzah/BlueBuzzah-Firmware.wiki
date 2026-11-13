# Synchronization Protocol

PRIMARY-SECONDARY bilateral synchronization protocol for coordinated stimulation.

**Implementation**: `sync_protocol.h`, `sync_protocol.cpp`; message handling in `main.cpp` (`onBLEMessage`)

## Overview

### Core Principles

1. **PRIMARY commands, SECONDARY obeys**: All motor activations initiated by PRIMARY
2. **Dynamic latency measurement**: PING/PONG with EMA smoothing
3. **Keepalive monitoring**: Connection health via the unified PING/PONG exchange (no separate heartbeat message)

### Sync Command Types

| Command | Direction | Purpose |
|---------|-----------|---------|
| `START_SESSION` | P→S | Begin the session |
| `PAUSE_SESSION` | P→S | Pause active session |
| `RESUME_SESSION` | P→S | Resume paused session |
| `STOP_SESSION` | P→S | End the session |
| `MC` (MACROCYCLE) | P→S | Batched pattern events (up to `MACROCYCLE_MAX_EVENTS` = 3 × motors: 12 on v2, 15 on v3) — the pattern path |
| `MC_ACK` (MACROCYCLE_ACK) | S→P | Acknowledge a macrocycle: scheduled, rejected or refused, plus the delivery margin |
| `PING` | P→S | Latency measurement + keepalive |
| `PONG` | S→P | Latency measurement response |
| `DEBUG_FLASH` | P→S | Synchronized debug LED flash |
| `BUZZ` | — | Reserved / unused (see note) |
| `DEACTIVATE` | — | Reserved / unused (see note) |

> **Reserved types:** `BUZZ` and `DEACTIVATE` exist in the `SyncCommandType` enum and the command string table (`DEACTIVATE` also has a factory), but neither is sent on the wire. Single-motor activation was superseded by `MC` batching, and motor turn-off is handled locally by the SECONDARY's paired activate/deactivate `ActivationQueue` — no over-the-air `DEACTIVATE` is emitted. They carry no payload parameters; if ever serialized they would be `BUZZ:seq|<micros>` / `DEACTIVATE:seq|<micros>` (the `<micros>` timestamp is the construction time the constructor stamps, not `0`).

### Other Internal Messages

These glove↔glove messages are plain strings, not `SyncCommand` frames (`main.cpp::onBLEMessage`). All are listed in `INTERNAL_MESSAGES[]` (`include/internal_messages.h`) so the PRIMARY's menu never treats them as phone commands.

| Message | Direction | Purpose |
|---------|-----------|---------|
| `IDENTIFY:SECONDARY` | S→P | Handshake on connect (see [BLE Protocol](BLE-Protocol#connection-model)) |
| `GLOVE_ERROR` | S→P | Sent right after `IDENTIFY:SECONDARY`, and again with every battery check, only when the SECONDARY has a boot hardware fault (it is in `ERROR` until reboot). The PRIMARY ignores it from any link but the SECONDARY's. The PRIMARY clears the flag on every SECONDARY connect; while it is set, the PRIMARY refuses starts (`Secondary glove error`) and ends a running session (not a bench `TEST`) with `LAST_REASON:ERROR` |
| `MOTOR_STATUS:<tokens>` | S→P | v3 only. The SECONDARY's boot motor check, one token per finger in finger order (e.g. `MOTOR_STATUS:OK,OK,OPEN,OPEN,OPEN`; tokens as in [`INFO` `MOTP`](BLE-Protocol#info)). Sent right after `IDENTIFY:SECONDARY` (after `GLOVE_ERROR` when that is sent), again with every battery check, and after a serial `MOTOR_PRESENT` while linked. The PRIMARY accepts it only from the SECONDARY's link and drops a malformed list or one with the wrong token count. It clears its copy on every SECONDARY connect and disconnect, and reports it to the app as `INFO` `MOTS`. A warning only: it never refuses or ends a session, and doesn't change session patterns (the thumb is decided once, at the PRIMARY's boot) |
| `GET_BATTERY` | P→S | Request SECONDARY battery voltage for `INFO`/`BATTERY` |
| `BATRESPONSE:<volts>` | S→P | Reply to `GET_BATTERY`: the SECONDARY's last reading taken between pulses, `%.2f` (`0.00` before its first) |
| `BATRESPONSE:<volts>\|<level>` | S→P | Pushed after every SECONDARY battery check taken between pulses (every 60&nbsp;s, and right after it connects) with its own battery level: `0` normal, `1` low, `2` critical. The PRIMARY refuses starts on a low SECONDARY and ends the session on a critical one |
| `LED_OFF_SYNC:<0\|1>` | P→S | Mirror `THERAPY_LED_OFF` |
| `DEBUG_SYNC:<0\|1>` | P→S | Mirror `DEBUG` |
| `CALIB_BUZZ:<finger>:<intensity>:<duration>` | P→S | Relayed `CALIBRATE_BUZZ` for a SECONDARY finger |
| `CALIB_STOP` | P→S | Cancel a relayed calibration buzz |

## Message Format

All sync messages share one wire format: a colon separates the command name from its fields, and every field after that is pipe-delimited. Values are **positional** (no keys):

```
COMMAND:sequence_id|timestamp|value|value|...
```

| Field | Type | Description |
|-------|------|-------------|
| COMMAND | string | Command name (e.g., `START_SESSION`, `PING`, `MC`) |
| sequence_id | uint32 | Sequence number. PING draws from the global `g_sequenceGenerator` and PONG echoes it; `MC` has its own counter, starting at 0 at boot; session commands sent on a phone command carry `0` |
| timestamp | uint64 | Construction time in microseconds since boot (`getMicros()`), always emitted; carries T1 for PING; ignored by the receiver (but still non-zero) for commands that don't use it, e.g. PONG / MC_ACK. The SECONDARY ignores it on PING too: PRIMARY keeps T1 locally |
| value... | positional | Optional payload values, pipe-delimited |

- Field delimiter: `|` (pipe)
- Message terminator: `0x04` (EOT) — appended by the BLE manager, not by `serialize()`
- 64-bit values larger than 32 bits are split into high/low parts (the nRF52 Arduino toolchain has no 64-bit `printf`; both boards use the same format)

### Examples

```
START_SESSION:1|50000
PING:5|1000000
PONG:5|1000550|1000500|1000600
MC:7|0|5050000|0|12345|100|12|0,0,100,10|167,1,100,10|...
MC_ACK:7|5050120|0|287
```

> `serialize()` **always** emits the `seq|timestamp` pair. The timestamp is the message's **construction time** (`getMicros()`, microseconds since boot, set by the `SyncCommand` constructor) — it is **not** `0` at runtime. `createPingWithT1` overrides it with T1; for messages that don't use it (`PONG`, `MC_ACK`, session control) the receiver ignores the field, but it still carries a construction-time value. It is always the plain decimal microsecond value, at any uptime.
>
> `PING:5|1000000` carries T1 in the timestamp field. In `PONG:5|1000550|1000500|1000600` the first field is the PONG's construction time (ignored by the PTP math); T2 and T3 follow as positional data values, plus two more anchor values when [connection-anchor timestamping](#connection-anchor-timestamping-experimental) is enabled. T1/T3 are stamped at BLE-stack handoff, not at message creation — see [Transmit Timestamping](#transmit-timestamping). The `MC` macrocycle format is separate and has no `timestamp` field (see [MACROCYCLE Command](#macrocycle-command)).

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

PRIMARY measures round-trip time, excluding the SECONDARY's processing time, and calculates one-way latency:

```cpp
uint32_t rtt = (T4 - T1) - (T3 - T2);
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

- PING/PONG probing occurs periodically during a session
- From it, PRIMARY derives the minimum lead a macrocycle must still have when it goes out, or it is skipped: 2 × smoothed one-way latency + 6 × its smoothed deviation + 15 ms overhead, clamped to 70–150 ms (`calculateAdaptiveLeadTime`; 70 ms before the first sample)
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

T1 (PING sent) and T3 (PONG sent) are stamped at **BLE-stack handoff** (SoftDevice on v2, NimBLE on v3) — the moment the stack accepts the packet — rather than at message creation. Both PING and PONG are enqueued as deferred-stamp TX entries; as the TX queue drains, the BLE manager serializes them with the handoff time and reports it through the `onTxStamped` callback. This removes variable main-loop queuing delay from every PTP sample, which would otherwise appear as asymmetric propagation bias.

**Stale-PONG rejection:** PRIMARY validates that a PONG's sequence number matches the in-flight PING (`pingSeq`). A late PONG from a previous PING still counts as keepalive but is discarded before the PTP math, and leaves the in-flight PING's T1 in place, so it cannot poison an offset sample.

### Quality Filtering (initial convergence)

During initial sync, samples pass RTT and MAD-based outlier filters:

| Filter | Threshold | Purpose |
|--------|-----------|---------|
| RTT Quality | 60ms | Reject retransmission-affected samples |
| Offset Outlier | max(3 × MAD, 5ms) from the window median | Drop outliers from the last 10 samples before taking the median |

### Maintenance-Mode Quality Gates (post-convergence)

After sync has converged, each maintenance sample passes three gates in order before updating the EMA, so a single bad exchange cannot corrupt the offset mid-session:

| Gate | Rule | Purpose |
|------|------|---------|
| RTT hard ceiling | RTT ≤ 60ms | Discard retransmission-polluted exchanges |
| Lucky-packet | RTT ≤ minRTT + 10ms | Select low-jitter packets where the PTP symmetry assumption holds; the tracked `minRTT` decays up 200µs/sample to adapt if the link degrades |
| Innovation gate | jump ≤ 5ms, else reject | Reject transient jumps; after 5 consecutive rejections, the next jumping sample **hard re-anchors** the offset to its value (treated as a genuine clock step) |

### EMA Smoothing

Clock offset uses slow EMA (α = 0.1) for stability, and the EMA follows crystal drift between the gloves:
- Requires 5 valid samples before sync considered reliable
- Offset jumps >5ms from the smoothed value are rejected until they persist (see the maintenance gates above)

## Connection-Anchor Timestamping (Experimental)

> **Status:** Off by default (`SYNC_ANCHOR_TIMESTAMPING_ENABLED = 0`). **v2 (nRF52) only**: the radio notifications are a SoftDevice feature, and on v3 `radio_anchor` is a stub that never finds an anchor, so the SECONDARY sends plain PONGs and sync stays on PTP. PRIMARY parses every PONG form regardless of the flag, so a flag mismatch between gloves only means PTP is used.

Instead of inferring offset from round-trip timing, each glove hardware-timestamps the *same* BLE connection event and compares the two readings directly, sidestepping path-asymmetry error.

- A radio-notification ISR (SWI1, priority 2) fires ~800µs before each connection event and records the local `getMicros()` value into a 16-slot ring (`radio_anchor` module).
- SECONDARY attaches its most recent rx anchor to the PONG using a **6-data-field** wire format (`createPongWithAnchor`): `T2High|T2Low|T3High|T3Low|AnchorHigh|AnchorLow`. PRIMARY detects it via the presence of data field 4; the plain 2- and 4-field PONGs fall back to PTP.
- PRIMARY pairs that anchor with its own anchor of the same event and computes `anchorOffset = secondaryAnchor − primaryAnchor − SYNC_ANCHOR_BIAS_US`.
- PRIMARY's first anchor after the PING handoff is sometimes the wrong event: a PING handed to the radio inside the ~800µs notification lead is paired with the next event, so the offset comes out a whole number of connection intervals off. Each anchor offset is therefore **snapped**, in whole intervals, to a coarse reference: the median of the last 7 PTP offsets, each corrected by `+ interval − RTT/2` (the PONG takes one interval, the PING less). A snapped offset within 750µs (`SYNC_ANCHOR_SNAP_TOLERANCE_US`) of the reference is used. Otherwise, or when there is no anchor, the reference itself is the sample. Exchanges that arrive before the reference exists are skipped during initial sync.

`SYNC_ANCHOR_BIAS_US` (50µs) is the central-vs-peripheral timing constant measured on v2 with a logic analyzer. With a phone connected, PRIMARY's anchor ring also holds phone-link and advertising events. Those aren't a whole number of glove-link intervals off, so the snap tolerance rejects them and the reference is used for that sample.

The radio notifications must be configured before PRIMARY starts advertising, so `BLEManager::begin()` starts them ahead of the role setup. The boot log reports `[SYNC] Radio-anchor timestamping active`, or `radio-anchor init failed - PTP-only sync`.

## PHY Change Detection

When BLE PHY upgrades (1M → 2M), RTT characteristics change significantly:

| PHY Mode | Typical RTT |
|----------|-------------|
| 1M | ~20ms |
| 2M | ~10-15ms |

On v2 the firmware detects PHY changes via the SoftDevice's `BLE_GAP_EVT_PHY_UPDATE` and:
1. Resets RTT latency statistics
2. Conditionally resets clock sync if few samples collected

Only PHY changes on the glove link count; a phone PHY change is ignored. If sync is reset, PINGs run at the 70ms acquire cadence until it is valid again, so it reconverges in ~350ms.

v3 has no PHY-change hook: NimBLE negotiates 2M at connect, before sync traffic starts.

## MACROCYCLE Command

The pattern path. PRIMARY batches a whole macrocycle of events into a single `MC` message instead of sending motors one at a time. SECONDARY applies the clock offset once to `baseTime`, schedules every event on its `ActivationQueue`, and replies `MC_ACK`.

### Wire Format (V5)

```
MC:seq|baseHigh|baseLow|offHigh|offLow|dur|count|d,f,a[,fo]|d,f,a[,fo]|...
```

| Field | Description |
|-------|-------------|
| seq | Sequence number, echoed in `MC_ACK` |
| baseHigh / baseLow | High/low 32 bits of `baseTime` (µs, PRIMARY clock) — split to preserve full µs precision without 64-bit `printf` |
| offHigh / offLow | High/low 32 bits of the signed `clockOffset` (µs) |
| dur | Common motor ON duration for every event in this macrocycle (ms) |
| count | Number of events that follow: 3 patterns × fingers in use (`FINGERS`, capped at index to pinky, plus the thumb on v3 when the PRIMARY's boot motor check found it), so 12 on v2 and 15 on a v3 glove with a thumb motor by default. At most `MACROCYCLE_MAX_EVENTS` (3 × motors) |
| d | Delta from `baseTime` to this event's activation (ms) |
| f | SECONDARY motor index, 0 to motors − 1 (0=Index, 1=Middle, 2=Ring, 3=Pinky, 4=Thumb on v3). In non-mirrored patterns the PRIMARY plays a different finger for the same event; that index is not sent |
| a | Amplitude percentage (0-100) |
| fo | Frequency offset (**optional**, omitted when 0): `fo = (freqHz − 200) / 5`, decoded as `freqHz = 200 + fo × 5` (`MACROCYCLE_FREQ_BASE` = 200, `MACROCYCLE_FREQ_STEP` = 5). `10` (250 Hz) on every event. An omitted `fo` decodes as 200 Hz |

### Example

```
MC:1|0|5050000|0|12345|100|12|0,0,100,10|167,1,100,10|334,2,100,10|...
```

Macrocycle seq 1, `baseTime` = 5050000µs, offset +12345µs, 100ms ON per event, 12 events (a v2 glove). Each event fires at `baseTime` plus its `d`; `baseTime` sits a small guard before the first slot so jittered deltas stay positive, so the first delta need not be 0. Here the first event fires `baseTime + 0ms` on finger 0 at 100%; the third fires `baseTime + 334ms` on finger 2 at 100%. Each has `fo=10` → 250Hz.

### Rejected and Skipped Macrocycles

- SECONDARY discards the whole frame when `count` is 0 or exceeds `MACROCYCLE_MAX_EVENTS` (12 on v2, 15 on v3), when fewer events follow than `count` says, or when anything follows the last event. A discarded frame plays nothing and is acknowledged with status `1` (rejected) when its `seq` is still readable, so PRIMARY skips it too.
- A frame that parses but whose `baseTime + offset` lands more than 5 seconds from the SECONDARY's clock plays nothing. It is acknowledged with status `1` (rejected), and PRIMARY skips that macrocycle too (see [MACROCYCLE_ACK](#macrocycle_ack)).
- A SECONDARY in `CRITICAL_BATTERY` or `ERROR` acknowledges each frame with status `2` (refused) but plays nothing, until the PRIMARY ends the session.
- Individual events with amplitude 0 or a finger index ≥ the SECONDARY's motor count are skipped; the rest of the frame plays.
- Individual events already more than 5 ms past their time when the frame arrives (`MACROCYCLE_LATE_EVENT_TOLERANCE_US`) are dropped, never played late; the rest of the frame plays. The SECONDARY prints one `[MACROCYCLE] Dropped N late events` line and still sends `MC_ACK` with status `0`, or status `1` when no event is left to play. Either glove's motor task also drops an activation that is that late when its turn comes, for example after a `loop()` stall, and the glove prints `[MOTOR_TASK] Dropped N late activations`. PRIMARY never plays a late macrocycle either: it skips whole grid periods instead.
- While PRIMARY has no usable clock offset (sync not valid and no confirmed warm-start offset), it sends no macrocycle and plays none itself, printing `[MACROCYCLE] No clock sync - skipping seq=N on both gloves`. This is what a session started through the 10-second fallback (`SYNC_START_FALLBACK_MS`) does until sync converges.
- If PRIMARY can't queue a macrocycle for the SECONDARY (serialization fails or the BLE TX queue refuses it), or the SECONDARY rejects it (or refuses it, outside a bench `TEST`), PRIMARY skips that macrocycle locally too, so one hand never plays alone.
- On both gloves, a new macrocycle replaces any activations still queued from the previous one. Pending turn-offs still run, so a motor that is on always stops. A frame whose events are all dropped replaces nothing.

### MACROCYCLE_ACK

```
MC_ACK:seq|<micros>|<status>|<marginMs>
```

| Field | Description |
|-------|-------------|
| seq | The `MC` frame's sequence number |
| micros | The ACK's construction time (`getMicros()`); PRIMARY ignores it |
| status | What the SECONDARY did with the frame (see below) |
| marginMs | Signed milliseconds from the moment the SECONDARY stages the complete `MC` frame to the frame's first valid event. Negative when that event was already late and dropped. `0` when status isn't `0` |

| Status | Meaning |
|--------|---------|
| `0` | Scheduled: at least one event will play |
| `1` | Rejected, nothing plays: the frame's `baseTime + offset` is more than 5 seconds from the SECONDARY's clock, every event was dropped as late or invalid, or the frame failed to parse |
| `2` | Refused: the SECONDARY is in `CRITICAL_BATTERY` or `ERROR`. Nothing plays |

A frame that fails to parse gets status `1` if its `seq` field is still readable, and no `MC_ACK` otherwise.

PRIMARY handling:

- An `MC_ACK` that doesn't come from the SECONDARY connection is ignored.
- Every other `MC_ACK` refreshes its SECONDARY keepalive timer.
- Status `1` for the macrocycle it sent last: PRIMARY clears its own queued activations for it in the main loop and prints `[MACROCYCLE] SECONDARY rejected seq=N - skipping it on both gloves`, so one hand never plays alone. Pending turn-offs still run. PRIMARY queues its own events about 300 ms ahead and the ACK returns within a few connection intervals, so the skip normally lands before the first event. If the ACK arrives after the first event's time, PRIMARY drops the rest of the macrocycle and prints `[WARN] SECONDARY rejected seq=N after it started - dropping the rest of it`. If the next macrocycle has already gone out, nothing is cleared and it prints `[WARN] SECONDARY rejected seq=N too late to skip - it played on this glove only`. The cause is a wrong clock offset or a corrupt frame: PRIMARY never sends a macrocycle without a usable offset.
- 5 macrocycles in a row (`MACROCYCLE_REJECT_LIMIT`) that got status `1` or were never sent for lack of clock sync: PRIMARY prints `[ERROR] 5 macrocycles in a row skipped - stopping therapy` and ends the session with reason `ERROR`, since neither glove is playing. A bench `TEST` just stops. Any status `0` resets the count.
- Status `2`: handled like status `1`, with `refused` in the log line, but it never counts toward the limit: PRIMARY already ends the session on a critical or faulted SECONDARY. During a bench `TEST` there is no action and the PRIMARY keeps playing.
- Status `0` with a margin under 20 ms (`MACROCYCLE_ACK_LOW_MARGIN_MS`) prints `[WARN] MC_ACK seq=N margin=Mms`. Normal margins sit near 300 ms.
- In debug mode PRIMARY prints every ACK: `[MACROCYCLE] ACK seq=N status=S margin=Mms`.

PRIMARY does no other ACK matching and no retransmission.

## Keepalive Protocol

Connection health monitoring is unified with clock sync — there is no separate heartbeat message. Every PING doubles as a keepalive (it proves PRIMARY is alive), and every PONG proves SECONDARY is alive.

### Parameters

| Parameter | Value |
|-----------|-------|
| Interval (acquiring) | 70ms until clock sync is valid (`SYNC_ACQUIRE_INTERVAL_MS`) |
| Interval (idle) | 1 second (`KEEPALIVE_INTERVAL_MS`) |
| Interval (session) | 250ms / 4Hz (`SYNC_ACTIVE_INTERVAL_MS`) |
| Timeout | 6 seconds (`KEEPALIVE_TIMEOUT_MS`) without PRIMARY traffic |

### Connection Loss Detection

SECONDARY monitors traffic from PRIMARY; any PING or `MC` resets the timer:

```cpp
// main.cpp loop(), SECONDARY while the PRIMARY link is up
uint32_t lastKA = lastKeepaliveReceived;
if (lastKA > 0 && (millis() - lastKA > KEEPALIVE_TIMEOUT_MS))
{
    handleKeepaliveTimeout();  // stop the session + motors, DISCONNECTED -> CONNECTION_LOST, rescan
}
```

PRIMARY runs the mirror check only while a session is active (including paused): 6 seconds (`PRIMARY_KEEPALIVE_TIMEOUT_MS`, `main.cpp`) without a PONG or `MC_ACK` makes it send `STOP_SESSION`, stop its session engine, and shut down its own motors (`safeMotorShutdown()`); the main loop then sees the session end and moves its state machine through `STOPPING` to `IDLE`.

### Recovery

- **Link dropped** (BLE disconnect): both gloves stop the session and motors and enter `CONNECTION_LOST`. The SECONDARY scans continuously and reconnects, but the session does not resume; it must be started again. A glove with no reconnect within 30 seconds (`CONNECTION_LOST_TIMEOUT_MS`) drops to `IDLE`.
- **Keepalive gap on a live link** (6 seconds without a PING or `MC`, but the BLE link never dropped): the SECONDARY stops its motors, enters `CONNECTION_LOST`, and restarts scanning at a low duty cycle. When PRIMARY traffic resumes it stops scanning and returns to `READY`. If a macrocycle arrived within the last 8 seconds (`MACROCYCLE_ACTIVE_WINDOW_MS`, longer than one macrocycle period), it goes back to `RUNNING` and keeps playing the PRIMARY's macrocycles.
- `STOP_SESSION` clears that macrocycle record, so a stopped SECONDARY never returns to `RUNNING` this way.

## Warm Start

After a brief disconnect, PRIMARY reuses its last clock offset instead of collecting 5 fresh samples. The SECONDARY keeps no sync state of its own: it applies whatever offset each `MC` carries.

1. Once sync is valid, every sample that passes the maintenance gates updates PRIMARY's cached offset.
2. When the SECONDARY reconnects within 15 seconds of the last cached sample (`SYNC_WARM_START_VALIDITY_MS`), PRIMARY seeds the offset with the cached value and enters warm-start mode. An older cache means a cold start.
3. Each new sample within 5ms (`SYNC_WARM_START_TOLERANCE_US`) of the cached offset counts as a confirmation. After 3 (`SYNC_WARM_START_MIN_SAMPLES`, ~210ms at 70ms PINGs) sync is valid.
4. A single sample more than 5ms off aborts warm start and discards the cache; sync then needs the normal 5 samples. This is what happens when the SECONDARY rebooted, because its clock restarted from zero.

Before the first confirmation PRIMARY sends no macrocycles and skips them locally. From the first confirmation on, they carry the cached offset. `SESSION_START` still answers `ERROR:Sync not ready` until all 3 confirmations arrive.

## Session Control Commands

### START_SESSION

```
START_SESSION:seq|timestamp
```

PRIMARY sends when a session starts. SECONDARY moves its state machine (and LED) to `RUNNING`. It does not gate playback on this: SECONDARY plays every valid `MC` it receives, whatever its state.

### PAUSE_SESSION

```
PAUSE_SESSION:seq|timestamp
```

Temporarily halts the session. PRIMARY stops generating macrocycles. SECONDARY only changes state (`PAUSED`, yellow LED); it does not cancel events already queued from the last `MC`, so that macrocycle can finish playing. The session clock freezes: paused time doesn't count toward the session length.

### RESUME_SESSION

```
RESUME_SESSION:seq|timestamp
```

Resumes paused session from where it stopped.

### STOP_SESSION

```
STOP_SESSION:seq|timestamp
```

Ends the session. The PRIMARY sends it whenever its session ends while the SECONDARY is linked: phone stop, completion, `TEST` stop, a serial motor diagnostic, battery, fault or keepalive timeout. Both gloves drop every already-scheduled macrocycle event and stop their motors at once, and session state is cleared. A reboot or power-off sends nothing: the SECONDARY sees the link drop instead.

## Clock Synchronization

The `SimpleSyncProtocol` class (PRIMARY side) keeps the PTP offset. PRIMARY stamps it into every macrocycle and the SECONDARY applies it to `baseTime`:

```cpp
// PRIMARY, per macrocycle (main.cpp onSendMacrocycle)
mc.clockOffset = syncProtocol.getCorrectedOffset();  // median/EMA offset

// SECONDARY, on receipt
uint64_t localBaseTime = mc.baseTime + mc.clockOffset;
```

`getCorrectedOffset()` returns the filtered offset (median, then EMA), with no extrapolation between samples. It returns 0 until sync is valid or a warm start has its first confirmation. The older `calculateOffset()` / `applyCompensation()` helpers are not used on the pattern path.

### Offset Usage

- Positive offset: SECONDARY clock is ahead
- Negative offset: SECONDARY clock is behind
- Applied by SECONDARY to each `MC` `baseTime` when scheduling motor activation

## Timing Constants

From `config.h`:

| Constant | Value | Description |
|----------|-------|-------------|
| `SYNC_ACQUIRE_INTERVAL_MS` | 70 | PING cadence until clock sync is valid (cold or warm start) |
| `KEEPALIVE_INTERVAL_MS` | 1000 | PING cadence when idle (1Hz, unified keepalive + clock sync) |
| `SYNC_ACTIVE_INTERVAL_MS` | 250 | PING cadence during a session (4Hz) |
| `KEEPALIVE_TIMEOUT_MS` | 6000 | 6 s without PRIMARY traffic = connection lost |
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
SyncCommand::createMacrocycleAck(sequenceId, status, marginMs); // status: MacrocycleAckStatus; marginMs signed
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
