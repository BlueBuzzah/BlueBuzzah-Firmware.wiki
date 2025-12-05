# Synchronization Protocol

PRIMARY-SECONDARY bilateral synchronization protocol for sub-10ms coordinated therapy.

**Version:** 2.0.0 (Command-Driven Architecture)

## Overview

### Core Principles

1. **PRIMARY commands, SECONDARY obeys**: Explicit commands before every action
2. **Scheduled execution**: Commands include timing information
3. **Safety timeout**: SECONDARY halts if PRIMARY disconnects (10s timeout)

### Synchronization Accuracy

| Metric                    | Value         |
| ------------------------- | ------------- |
| BLE latency (nominal)     | 7.5ms         |
| BLE latency (compensated) | +21ms offset  |
| Execution jitter          | ±10-20ms      |
| **Total bilateral sync**  | **±7.5-20ms** |

Human perception threshold is 20-40ms. vCR therapy requires <50ms. BlueBuzzah achieves 7.5-20ms.

---

## Connection Establishment

### Phase 1: BLE Connection

**PRIMARY Sequence:**

1. Initialize Bluefruit stack
2. Start advertising as "BlueBuzzah"
3. Wait for SECONDARY connection (30s timeout)
4. Optionally wait for phone connection

**SECONDARY Sequence:**

1. Initialize Bluefruit as Central
2. Scan for "BlueBuzzah"
3. Connect to PRIMARY
4. Send READY message

### Message Flow

```mermaid
sequenceDiagram
    participant P as PRIMARY
    participant S as SECONDARY

    Note over P: Power on
    P->>P: Advertise "BlueBuzzah"

    Note over S: Power on
    S->>S: Scan for "BlueBuzzah"

    S->>P: Connect
    Note over P,S: BLE Connection Established

    S->>P: READY
    P->>S: FIRST_SYNC:12345
    Note over S: Calculate time offset
    S->>P: ACK
    P->>S: VCR_START

    Note over P,S: Therapy Session Begins
```

---

## Time Synchronization

### Initial Sync (FIRST_SYNC)

**Purpose:** Establish common time reference

**PRIMARY sends:**

```
FIRST_SYNC:12345\n
```

Where `12345` is the PRIMARY's `millis()` timestamp.

**SECONDARY receives:**

1. Extract PRIMARY timestamp
2. Get local timestamp
3. Apply +21ms BLE compensation
4. Calculate and store time offset
5. Send `ACK\n`

### Why +21ms Compensation?

- Measured BLE transmission latency: 7.5-35ms
- Average observed latency: 21ms
- Applied as fixed offset for deterministic sync

---

## Command-Driven Execution

### BUZZ Protocol

The core synchronization mechanism.

**Message Format:**

```
BUZZ:sequence_id:timestamp:finger|amplitude
```

**Example:**

```
BUZZ:42:5000000:0|100
```

- `42` = sequence ID
- `5000000` = timestamp (microseconds)
- `0` = finger index
- `100` = amplitude percentage

### Execution Flow

```
PRIMARY                          SECONDARY
   │                                 │
   ├──────── BUZZ:0|100 ────────────►│
   │                                 │
   │  (schedules local execution     │◄── Receives, executes
   │   delayed by measured latency)  │    immediately
   │                                 │
   ├── Execute local buzz            │
   │                                 │
   ▼                                 ▼
 Both motors activate within ~10ms
```

### SECONDARY Safety Timeout

If no BUZZ received within 10 seconds:

1. Log error: "BUZZ timeout! PRIMARY disconnected"
2. Stop all motors immediately
3. Set LED to red
4. Halt (requires restart)

---

## PING/PONG Latency Measurement

Runtime latency measurement for dynamic compensation.

### Protocol

**PRIMARY → SECONDARY:**

```
PING:sequence_id:timestamp_us
```

**SECONDARY → PRIMARY (immediate):**

```
PONG:sequence_id:timestamp_us
```

### Measurement Algorithm

```cpp
// PRIMARY measures round-trip time
uint32_t rtt = current_time - ping_time;
uint32_t oneWayLatency = rtt / 2;

// EMA smoothing (α = 0.3)
smoothedLatency = (3 * oneWayLatency + 7 * smoothedLatency) / 10;

// Outlier rejection (>2x current average)
if (oneWayLatency > 2 * smoothedLatency) {
    return;  // Reject outlier
}
```

### Usage During Therapy

- PING/PONG probing occurs at macrocycle boundaries
- PRIMARY schedules local motor activation delayed by `smoothedLatency`
- Hardware TIMER2 provides microsecond precision

---

## Parameter Synchronization

### PARAM_UPDATE Protocol

When therapy parameters change, PRIMARY broadcasts to SECONDARY.

**Format:**

```
PARAM_UPDATE:KEY1:VALUE1:KEY2:VALUE2:...\n
```

**Example:**

```
PARAM_UPDATE:TIME_ON:150:TIME_OFF:80:JITTER:10\n
```

### Trigger Scenarios

| Trigger        | Parameters Sent         |
| -------------- | ----------------------- |
| PROFILE_LOAD   | All parameters          |
| PROFILE_CUSTOM | Changed parameters only |
| PARAM_SET      | Single parameter        |

### SECONDARY Response

```
ACK_PARAM_UPDATE\n
```

**Note:** Fire-and-forget design. No verification that both gloves have identical profiles. Identical validation logic on both sides ensures consistency.

---

## Heartbeat Protocol

Connection health monitoring during therapy.

### Parameters

| Parameter | Value                |
| --------- | -------------------- |
| Interval  | 2 seconds            |
| Timeout   | 6 seconds (3 missed) |

### Message Format

```
SYNC:HEARTBEAT:ts|<timestamp_microseconds>
```

### SECONDARY Monitoring

```cpp
if (millis() - lastHeartbeatReceived > 6000) {
    // PRIMARY connection lost
    stateMachine.transitionTo(CONNECTION_LOST);
    hardware.stopAllMotors();
}
```

---

## Error Recovery

### Connection Loss Detection

```mermaid
sequenceDiagram
    participant P as PRIMARY
    participant S as SECONDARY

    Note over P,S: Normal Operation
    P->>S: HEARTBEAT
    S->>P: ACK

    Note over P: PRIMARY goes silent

    S->>S: Wait 2s... no heartbeat
    S->>S: Wait 4s... no heartbeat
    S->>S: Wait 6s... TIMEOUT!

    Note over S: EMERGENCY STOP motors
    Note over S: State → CONNECTION_LOST
```

### Recovery Behavior

1. Motors stopped immediately for safety
2. LED shows red flashing
3. Attempt reconnection (3 tries, 2s apart)
4. If all fail: require manual restart

---

## Message Catalog

### Handshake Messages

| Message           | Direction | Purpose                 |
| ----------------- | --------- | ----------------------- |
| `READY\n`         | S→P       | Signal connection ready |
| `FIRST_SYNC:ts\n` | P→S       | Initial time sync       |
| `ACK\n`           | S→P       | Acknowledge sync        |
| `VCR_START\n`     | P→S       | Begin therapy           |

### Therapy Messages

| Message                | Direction | Purpose                  |
| ---------------------- | --------- | ------------------------ |
| `BUZZ:seq:ts:f\|a`     | P→S       | Command motor activation |
| `SYNC:HEARTBEAT:ts\|N` | P→S       | Connection keepalive     |
| `PING:seq:ts`          | P→S       | Latency measurement      |
| `PONG:seq:ts`          | S→P       | Latency response         |

### Parameter Messages

| Message                  | Direction | Purpose                |
| ------------------------ | --------- | ---------------------- |
| `PARAM_UPDATE:K:V:...\n` | P→S       | Broadcast parameters   |
| `ACK_PARAM_UPDATE\n`     | S→P       | Acknowledge update     |
| `SEED:N\n`               | P→S       | Random seed for jitter |
| `SEED_ACK\n`             | S→P       | Acknowledge seed       |

### Battery Query

| Message            | Direction | Purpose        |
| ------------------ | --------- | -------------- |
| `GET_BATTERY\n`    | P→S       | Query voltage  |
| `BAT_RESPONSE:V\n` | S→P       | Report voltage |

---

## Timing Analysis

### Critical Path (Single Buzz)

| Event                | Time    | Cumulative   |
| -------------------- | ------- | ------------ |
| Generate pattern     | 0-5ms   | 0-5ms        |
| Send BUZZ            | 5-10ms  | 5-15ms       |
| BLE transmission     | 7.5ms   | 12.5-22.5ms  |
| Receive command      | 0-2ms   | 12.5-24.5ms  |
| Execute on SECONDARY | 0-5ms   | 12.5-29.5ms  |
| Execute on PRIMARY   | Delayed | ~12.5-29.5ms |

**Result:** Both gloves buzz within 10-30ms of each other.

### Macrocycle Timing

```
Macrocycle (~1.8s):
├── Buzz 1: 167ms (100ms ON + 67ms OFF)
├── Buzz 2: 167ms
├── Buzz 3: 167ms
├── Relax 1: 668ms
└── Relax 2: 668ms
```

### Session Statistics

| Metric                     | Value      |
| -------------------------- | ---------- |
| 2-hour session macrocycles | ~3,920     |
| Total buzzes per glove     | ~11,760    |
| BUZZ messages sent         | ~11,760    |
| Average message rate       | 1.6/second |
| Total bandwidth            | ~235KB     |

---

## Latency Budget

**Target:** <50ms bilateral synchronization

| Component                | Latency         | Budget  |
| ------------------------ | --------------- | ------- |
| Pattern generation       | 0-5ms           | 10%     |
| UART write               | 0-2ms           | 4%      |
| BLE transmission         | 7.5ms (nominal) | 15%     |
| BLE transmission (worst) | 35ms            | 70%     |
| UART read                | 0-2ms           | 4%      |
| Processing overhead      | 0-5ms           | 10%     |
| **Total (nominal)**      | **~15-20ms**    | **40%** |
| **Total (worst-case)**   | **~45ms**       | **90%** |

**Conclusion:** Well within spec, even at worst-case BLE latency.

---

## Multi-Connection Support

PRIMARY supports simultaneous connections:

- **phoneConnHandle\_**: Smartphone communication
- **secondaryConnHandle\_**: SECONDARY glove communication

### Message Routing

```cpp
void sendToPhone(const char* msg) {
    bleuart_.write(phoneConnHandle_, msg, strlen(msg));
}

void sendToSecondary(const char* msg) {
    bleuart_.write(secondaryConnHandle_, msg, strlen(msg));
}
```

### Phone Message Interleaving

Phone may receive internal PRIMARY↔SECONDARY messages. Filter by prefix:

- `SYNC:*`, `BUZZ:*`, `PARAM_UPDATE:*` → Ignore
- Messages with `\x04` terminator → Process

---

## Related Pages

- [System Concepts](System-Concepts) - Overview of bilateral sync
- [Architecture](Architecture) - SyncProtocol module design
- [BLE Protocol](BLE-Protocol) - Phone command interface
- [Boot Sequence](Boot-Sequence) - Connection establishment

---

_Source: `docs/SYNCHRONIZATION_PROTOCOL.md`_
