# Synchronization Protocol

PRIMARY-SECONDARY bilateral synchronization protocol for coordinated therapy.

**Implementation**: `sync_protocol.h`, `sync_protocol.cpp`

## Overview

### Core Principles

1. **PRIMARY commands, SECONDARY obeys**: All motor activations initiated by PRIMARY
2. **Dynamic latency measurement**: PING/PONG with EMA smoothing
3. **Heartbeat monitoring**: Connection health via periodic heartbeats

### Sync Command Types

| Command | Direction | Purpose |
|---------|-----------|---------|
| `START_SESSION` | P→S | Begin therapy session |
| `PAUSE_SESSION` | P→S | Pause active session |
| `RESUME_SESSION` | P→S | Resume paused session |
| `STOP_SESSION` | P→S | End therapy session |
| `BUZZ` | P→S | Activate motor |
| `DEACTIVATE` | P→S | Deactivate motor |
| `HEARTBEAT` | P→S | Connection keepalive |
| `PING` | P→S | Latency measurement request |
| `PONG` | S→P | Latency measurement response |

## Message Format

All sync messages follow this format:

```
COMMAND_TYPE:sequence_id:timestamp[:data]\n
```

| Field | Type | Description |
|-------|------|-------------|
| COMMAND_TYPE | string | Command name (e.g., BUZZ, PING) |
| sequence_id | uint32 | Monotonically increasing ID |
| timestamp | uint64 | Microseconds since boot |
| data | key\|value pairs | Optional payload (pipe-delimited) |

### Examples

```
HEARTBEAT:1:1234567890\n
BUZZ:42:1234567890:0|100|100|235\n
PING:5:1234567890\n
PONG:5:1234599000\n
```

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

    P->>S: PING:seq:timestamp
    Note over S: Receives, responds immediately
    S->>P: PONG:seq:timestamp
    Note over P: Calculate RTT<br/>One-way = RTT / 2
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

### Quality Filtering

| Filter | Threshold | Purpose |
|--------|-----------|---------|
| RTT Quality | 60ms | Reject retransmission-affected samples |
| Offset Outlier | 5ms | Reject sudden jumps from EMA |

### EMA Smoothing

Clock offset uses slow EMA (α = 0.1) for stability:
- Requires 5 valid samples before sync considered reliable
- Outliers >5ms from smoothed value are rejected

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

Motor activation command from PRIMARY to SECONDARY.

### Format

```
BUZZ:sequence_id:timestamp:finger|amplitude|duration_ms|frequency_hz\n
```

| Field | Range | Description |
|-------|-------|-------------|
| finger | 0-3 | Finger index (Index, Middle, Ring, Pinky) |
| amplitude | 0-100 | Intensity percentage |
| duration_ms | 10-1000 | Motor ON time in milliseconds |
| frequency_hz | 210-260 | Motor frequency in Hz (Custom vCR) |

### Example

```
BUZZ:42:1234567890:0|100|100|235\n
```

Activates finger 0 (Index) at 100% amplitude for 100ms at 235Hz.

### Frequency Randomization

For Custom vCR profile, motor frequency is randomized at the start of each pattern cycle:
- Range: 210-260 Hz in 5 Hz steps (210, 215, 220, ..., 260)
- Each finger gets an independent random frequency
- PRIMARY computes frequencies and sends to SECONDARY via BUZZ command

## Heartbeat Protocol

Connection health monitoring during therapy.

### Parameters

| Parameter | Value |
|-----------|-------|
| Interval | 2 seconds (`HEARTBEAT_INTERVAL_MS`) |
| Timeout | 6 seconds (`HEARTBEAT_TIMEOUT_MS`) |

### Format

```
HEARTBEAT:sequence_id:timestamp\n
```

### Connection Loss Detection

SECONDARY monitors heartbeat reception:

```cpp
if (millis() - lastHeartbeatReceived > HEARTBEAT_TIMEOUT_MS) {
    // 3 missed heartbeats = connection lost
    stopAllMotors();
    transitionTo(CONNECTION_LOST);
}
```

## Session Control Commands

### START_SESSION

```
START_SESSION:seq:timestamp\n
```

PRIMARY sends when user starts therapy. SECONDARY begins accepting BUZZ commands.

### PAUSE_SESSION

```
PAUSE_SESSION:seq:timestamp\n
```

Temporarily halts therapy. Motors stop, timer freezes.

### RESUME_SESSION

```
RESUME_SESSION:seq:timestamp\n
```

Resumes paused session from where it stopped.

### STOP_SESSION

```
STOP_SESSION:seq:timestamp\n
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
| `HEARTBEAT_INTERVAL_MS` | 1000 | Unified PING/PONG heartbeat interval |
| `HEARTBEAT_TIMEOUT_MS` | 6000 | 6 missed = connection lost |
| `SYNC_TIMEOUT_MS` | 2000 | Sync command timeout |
| `SYNC_RTT_QUALITY_THRESHOLD_US` | 60000 | RTT filter threshold (60ms) |
| `SYNC_OUTLIER_THRESHOLD_US` | 5000 | Offset outlier threshold (5ms) |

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
SyncCommand::createHeartbeat(sequenceId);
SyncCommand::createBuzz(sequenceId, finger, amplitude, durationMs, frequencyHz);
SyncCommand::createPing(sequenceId);
SyncCommand::createPong(sequenceId);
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
// Result: "BUZZ:42:1234567890:0|100|100|235"
```

### Deserialization

```cpp
SyncCommand received;
if (received.deserialize("HEARTBEAT:1:1234567890")) {
    SyncCommandType type = received.getType();
    uint32_t seq = received.getSequenceId();
    uint64_t ts = received.getTimestamp();
}
```

## Related Documentation

- [System Concepts](System-Concepts) - Overview of bilateral sync
- [Architecture](Architecture) - SyncProtocol module design
- [BLE Protocol](BLE-Protocol) - Phone command interface
- [Boot Sequence](Boot-Sequence) - Connection establishment
