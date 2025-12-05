# System Concepts

Understanding the core concepts behind BlueBuzzah bilateral haptic therapy.

## What is vCR Therapy?

**Vibrotactile Coordinated Reset (vCR)** is a non-invasive neuromodulation therapy that uses precisely timed vibrations to desynchronize pathological neural oscillations.

### Clinical Background

- Based on Coordinated Reset (CR) neurostimulation research
- Targets conditions with abnormal neural synchronization
- Uses tactile stimulation instead of electrical/surgical approaches
- Bilateral stimulation (both hands) enhances therapeutic effect

### How It Works

1. **Random Pattern Generation**: Each therapy cycle activates fingers in a randomized order
2. **Precise Timing**: Sub-millisecond timing control for consistent stimulation
3. **Jitter Introduction**: Slight timing variations prevent neural adaptation
4. **Bilateral Synchronization**: Both hands receive coordinated stimulation

---

## PRIMARY-SECONDARY Architecture

BlueBuzzah uses two synchronized gloves with distinct roles:

```
┌─────────────────────────────────────────────────────────────┐
│                        PRIMARY                               │
│  • Controls therapy timing                                   │
│  • Generates patterns and seeds                              │
│  • Sends BUZZ commands to SECONDARY                          │
│  • Connects to smartphone app                                │
│  • Measures latency via PING/PONG                            │
└─────────────────────────────────────────────────────────────┘
                            │
                         BLE Link
                            │
┌─────────────────────────────────────────────────────────────┐
│                       SECONDARY                              │
│  • Follows PRIMARY commands                                  │
│  • Executes synchronized buzzes                              │
│  • Reports battery status to PRIMARY                         │
│  • Halts if PRIMARY disconnects (safety)                     │
└─────────────────────────────────────────────────────────────┘
```

### Why Two Roles?

**Command-Driven Architecture** eliminates clock drift:

- PRIMARY explicitly commands SECONDARY for every motor activation
- No reliance on synchronized clocks over 2-hour sessions
- SECONDARY halts immediately if PRIMARY connection lost (safety)

### Unified Codebase

Both gloves run **identical firmware**:

- Role determined by `settings.json` configuration
- Same binary flashed to both devices
- Role-aware code branches handle differences

```cpp
if (deviceConfig.role == DeviceRole::PRIMARY) {
    runPrimaryLoop();
} else {
    runSecondaryLoop();
}
```

---

## Bilateral Synchronization

The key challenge: Both hands must feel simultaneous stimulation.

### Synchronization Accuracy

| Target                     | Achieved     |
| -------------------------- | ------------ |
| Human perception threshold | 20-40ms      |
| vCR therapy requirement    | <50ms        |
| BlueBuzzah actual          | **7.5-20ms** |

### How Sync Works

1. **PING/PONG Latency Measurement**

   - PRIMARY sends PING with timestamp
   - SECONDARY responds immediately with PONG
   - Round-trip time (RTT) measured
   - One-way latency = RTT / 2

2. **Exponential Moving Average (EMA)**

   - Smooths latency measurements
   - Rejects outliers (>2x current average)
   - Adapts to changing conditions

3. **Hardware Timer Scheduling**
   - PRIMARY schedules local motor activation
   - Delay = measured latency to match SECONDARY timing
   - nRF52840 TIMER2 provides microsecond precision

### BUZZ Command Flow

```
PRIMARY                          SECONDARY
   │                                 │
   ├──────── BUZZ:0|100 ────────────►│
   │                                 │
   │  (waits measured latency)       │◄── Receives, executes
   │                                 │    immediately
   ├── Execute local buzz            │
   │                                 │
   ▼                                 ▼
 Motors activate within 10ms of each other
```

---

## Therapy Patterns

### Pattern Types

**Random Permutation (RNDP)**

- Each finger (0-3) activated exactly once per cycle
- Order randomized using Fisher-Yates shuffle
- Prevents predictable stimulation patterns

**Sequential**

- Fixed order: Index → Middle → Ring → Pinky
- Used for testing and comparison studies

### Mirroring Modes

| Mode             | Setting         | Behavior                  | Use Case             |
| ---------------- | --------------- | ------------------------- | -------------------- |
| **Mirrored**     | `mirror: true`  | Same finger on both hands | Noisy vCR protocol   |
| **Non-mirrored** | `mirror: false` | Independent sequences     | Regular vCR protocol |

**Example Mirrored Cycle**:

```
PRIMARY:    [2, 0, 3, 1]  (Ring, Index, Pinky, Middle)
SECONDARY:  [2, 0, 3, 1]  (Same sequence)
```

**Example Non-Mirrored Cycle**:

```
PRIMARY:    [2, 0, 3, 1]  (Ring, Index, Pinky, Middle)
SECONDARY:  [1, 3, 0, 2]  (Different random sequence)
```

### Timing Parameters

| Parameter | Default | Range    | Description          |
| --------- | ------- | -------- | -------------------- |
| TIME_ON   | 100ms   | 50-500ms | Vibration duration   |
| TIME_OFF  | 67ms    | 20-200ms | Inter-burst interval |
| JITTER    | 23.5%   | 0-50%    | Timing variation     |
| SESSION   | 120min  | 1-180min | Session duration     |

### Macrocycle Structure

```
┌───────────────────── Macrocycle (~1.8s) ─────────────────────┐
│                                                               │
│  [Buzz 1]  [Buzz 2]  [Buzz 3]  [  Relax  ]  [  Relax  ]     │
│   167ms     167ms     167ms      668ms        668ms          │
│                                                               │
└───────────────────────────────────────────────────────────────┘

Buzz = TIME_ON + TIME_OFF = 100ms + 67ms = 167ms
Relax = 4 × (TIME_ON + TIME_OFF) = 668ms
```

---

## Therapy Profiles

### Built-in Profiles

| ID  | Profile     | Jitter   | Mirror | Description               |
| --- | ----------- | -------- | ------ | ------------------------- |
| 1   | Regular vCR | 0%       | No     | Sequential timing         |
| 2   | Noisy vCR   | 23.5%    | Yes    | Default research protocol |
| 3   | Hybrid vCR  | Variable | Mixed  | Frequency randomization   |

### Custom Parameters

Parameters can be adjusted via BLE commands:

```
PROFILE_CUSTOM:ON:0.150:OFF:0.080:JITTER:10
```

See [BLE Protocol](BLE-Protocol) for complete parameter reference.

---

## Session Lifecycle

```
┌─────────┐     START      ┌─────────┐
│  IDLE   │───────────────►│ RUNNING │
└─────────┘                └────┬────┘
     ▲                          │
     │                     PAUSE│
     │ STOP                     ▼
     │                    ┌─────────┐
     └────────────────────│ PAUSED  │
                          └─────────┘
                               │
                          RESUME
                               │
                               ▼
                          ┌─────────┐
                          │ RUNNING │
                          └─────────┘
```

### Session States

| State    | Description         | Motors | Timer    |
| -------- | ------------------- | ------ | -------- |
| IDLE     | No active session   | Off    | Stopped  |
| RUNNING  | Active therapy      | Active | Running  |
| PAUSED   | Session paused      | Off    | Frozen   |
| STOPPING | Cleanup in progress | Off    | Stopping |

---

## Safety Features

### Connection Monitoring

- **Heartbeat Protocol**: PRIMARY sends heartbeat every 2 seconds
- **Timeout**: SECONDARY halts after 6 seconds without heartbeat (3 missed)
- **Motor Shutoff**: Immediate motor stop on connection loss

### Battery Protection

- **Low Battery (3.3-3.6V)**: Warning, therapy continues
- **Critical Battery (<3.3V)**: Therapy blocked, shutdown

### Error Recovery

- Clear LED indicators for all error states
- Graceful degradation when possible
- Manual restart required for critical failures

---

## Related Pages

- [Architecture](Architecture) - Technical implementation details
- [Synchronization Protocol](Synchronization-Protocol) - Deep dive into PING/PONG and BUZZ
- [Boot Sequence](Boot-Sequence) - Connection establishment process
- [BLE Protocol](BLE-Protocol) - Complete command reference

---

_Understanding these concepts will help you work effectively with the BlueBuzzah firmware._
