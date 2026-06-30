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

## PRIMARY-SECONDARY Architecture

BlueBuzzah uses two synchronized gloves with distinct roles:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'primaryColor': '#0d3a4d',
  'primaryTextColor': '#fafafa',
  'primaryBorderColor': '#35B6F2',
  'lineColor': '#35B6F2',
  'secondaryColor': '#05212D',
  'tertiaryColor': '#0a0a0a',
  'background': '#0a0a0a',
  'mainBkg': '#0d3a4d',
  'nodeBorder': '#35B6F2',
  'clusterBkg': '#05212D',
  'clusterBorder': '#35B6F2',
  'titleColor': '#fafafa',
  'edgeLabelBackground': '#0a0a0a'
}}}%%
flowchart TB
    subgraph PRIMARY["PRIMARY"]
        P1["Controls therapy timing"]
        P2["Generates patterns and seeds"]
        P3["Sends MACROCYCLE commands to SECONDARY"]
        P4["Connects to smartphone app"]
        P5["Measures latency via PING/PONG"]
    end
    subgraph SECONDARY["SECONDARY"]
        S1["Follows PRIMARY commands"]
        S2["Executes synchronized buzzes"]
        S3["Reports battery status to PRIMARY"]
        S4["Halts if PRIMARY disconnects (safety)"]
    end
    PRIMARY <--"BLE Link"--> SECONDARY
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

## Bilateral Synchronization

The key challenge: Both hands must feel simultaneous stimulation.

### Synchronization Accuracy

| Target                     | Achieved                              |
| -------------------------- | ------------------------------------- |
| Human perception threshold | 20-40ms                               |
| vCR therapy requirement    | <50ms                                 |
| BlueBuzzah (design target) | **<50µs** (re-validation in progress) |

> **Re-baselining**: Earlier "<5ms" / "<1ms" figures were measured against the FreeRTOS tick clock (~976µs quantization, since DWT was never enabled). The system now runs on a 1MHz hardware timebase (TIMER4 + HFXO); accuracy is being re-validated against that timebase — see `SYNC_VALIDATION.md`.

> **PHY-Aware Convergence**: After BLE PHY upgrade (1M → 2M), synchronization converges within ~5 seconds thanks to automatic RTT statistics reset.

### How Sync Works

1. **PTP-Style Four-Timestamp Model**

   - T1: PRIMARY sends PING
   - T2: SECONDARY receives PING
   - T3: SECONDARY sends PONG
   - T4: PRIMARY receives PONG
   - Clock offset calculated from all four timestamps

2. **Quality Filtering & EMA Smoothing**

   - RTT samples >60ms rejected (retransmission artifacts)
   - Offset outliers >5ms from EMA rejected
   - Slow EMA (α = 0.1) ensures stability
   - Requires 5 samples before sync is reliable
   - **Maintenance gates** (post-convergence): lucky-packet selection (RTT near a tracked minimum) plus an innovation gate that hard re-anchors on a persistent step change

3. **Hardware Timebase**
   - All sync timestamps come from a 1MHz free-running counter (nRF52840 TIMER4 + HFXO crystal), giving true 1µs resolution
   - PRIMARY schedules local motor activation; delay = measured latency to match SECONDARY timing
   - PING/PONG runs at 1Hz when idle and 4Hz during therapy for tighter drift tracking

See [Synchronization Protocol](Synchronization-Protocol) for detailed PTP algorithm and quality filtering.

### MACROCYCLE Command Flow

Therapy is delivered as batched **macrocycles**, not single `BUZZ` commands. PRIMARY computes a whole macrocycle (up to 12 events), schedules them at an absolute future `baseTime`, sends one `MC` message carrying the clock offset, and both gloves fire the same events at the same absolute times. (`BUZZ` is a reserved/unused command type — see the [Synchronization Protocol](Synchronization-Protocol#macrocycle-command).)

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

    Note over P: Build macrocycle (12 events) at baseTime = now + lead time
    P->>S: MC:seq|baseTime|clockOffset|...|events
    S->>P: MC_ACK:seq
    Note over S: Apply offset, schedule all events on ActivationQueue
    Note over P,S: Both gloves fire each event at its absolute scheduled time (<2ms apart)
```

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

| Parameter | Default | Range      | Description          |
| --------- | ------- | ---------- | -------------------- |
| TIME_ON   | 100ms   | 10-1000ms  | Vibration duration   |
| TIME_OFF  | 67ms    | 10-1000ms  | Inter-burst interval |
| JITTER    | 23.5%   | 0-100%     | Timing variation     |
| SESSION   | 120min  | 1-240min   | Session duration     |

### Macrocycle Structure

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'primaryColor': '#0d3a4d',
  'primaryTextColor': '#fafafa',
  'primaryBorderColor': '#35B6F2',
  'lineColor': '#35B6F2',
  'secondaryColor': '#05212D',
  'tertiaryColor': '#0a0a0a',
  'background': '#0a0a0a',
  'cScale0': '#35B6F2',
  'cScale1': '#05212D',
  'cScaleLabel0': '#fafafa',
  'cScaleLabel1': '#fafafa'
}}}%%
gantt
    title Macrocycle Structure (~1.8s total)
    dateFormat X
    axisFormat %Lms

    section Pattern
    Buzz 1 (167ms)    :active, b1, 0, 167
    Buzz 2 (167ms)    :active, b2, 167, 334
    Buzz 3 (167ms)    :active, b3, 334, 501
    Relax (668ms)     :done, r1, 501, 1169
    Relax (668ms)     :done, r2, 1169, 1837
```

**Timing calculation:**
- `Buzz = TIME_ON + TIME_OFF = 100ms + 67ms = 167ms`
- `Relax = 4 × (TIME_ON + TIME_OFF) = 668ms`

## Therapy Profiles

### Built-in Profiles

| ID  | Profile     | Jitter | Mirror | Description                                    |
| --- | ----------- | ------ | ------ | ---------------------------------------------- |
| 1   | Regular vCR | 0%     | No     | Non-mirrored, no jitter                        |
| 2   | Noisy vCR   | 23.5%  | Yes    | Mirrored, default research protocol            |
| 3   | Hybrid vCR  | 23.5%  | No     | Non-mirrored with jitter                       |
| 4   | Custom vCR  | 23.5%  | No     | Variable amplitude & frequency randomization   |
| 5   | Gentle      | 15%    | Yes    | Lower amplitude, sequential (v2)               |
| 6   | Quick Test  | 23.5%  | Yes    | 5-minute session for testing (v2)              |

### Custom vCR Frequency Randomization

The Custom vCR profile includes motor frequency randomization:

- **Frequency Range**: 210-260 Hz in 5 Hz steps
- **Timing**: Randomized at the start of each pattern cycle
- **Per-Finger**: Each finger receives an independent random frequency
- **Bilateral Sync**: PRIMARY computes per-finger frequencies and encodes them as the `fo` field of each `MC` (macrocycle) event

### Custom Parameters

Parameters can be adjusted via BLE commands:

```
PROFILE_CUSTOM:ON:0.150:OFF:0.080:JITTER:10
```

See [BLE Protocol](BLE-Protocol) for complete parameter reference.

## Session Lifecycle

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'primaryColor': '#0d3a4d',
  'primaryTextColor': '#fafafa',
  'primaryBorderColor': '#35B6F2',
  'lineColor': '#35B6F2',
  'secondaryColor': '#05212D',
  'tertiaryColor': '#0a0a0a',
  'background': '#0a0a0a',
  'labelTextColor': '#fafafa',
  'stateBkg': '#0d3a4d',
  'stateBorder': '#35B6F2',
  'stateLabelColor': '#fafafa',
  'compositeBackground': '#05212D',
  'compositeBorder': '#35B6F2',
  'compositeTitleBackground': '#0d3a4d',
  'transitionColor': '#35B6F2',
  'transitionLabelColor': '#a3a3a3',
  'noteBkgColor': '#05212D',
  'noteBorderColor': '#35B6F2',
  'noteTextColor': '#fafafa'
}}}%%
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUNNING: START
    RUNNING --> PAUSED: PAUSE
    PAUSED --> RUNNING: RESUME
    PAUSED --> IDLE: STOP
    RUNNING --> IDLE: STOP
```

### Session States

| State    | Description         | Motors | Timer    |
| -------- | ------------------- | ------ | -------- |
| IDLE     | No active session   | Off    | Stopped  |
| RUNNING  | Active therapy      | Active | Running  |
| PAUSED   | Session paused      | Off    | Frozen   |
| STOPPING | Cleanup in progress | Off    | Stopping |

## Safety Features

### Connection Monitoring

- **Keepalive (unified PING/PONG)**: PRIMARY sends a PING every 1 second when idle, 4Hz during therapy
- **Timeout**: SECONDARY halts after 6 seconds without a PING (6 missed)
- **Motor Shutoff**: Immediate motor stop on connection loss

### Battery Protection

- **Low Battery (<3.4V)**: Warning, therapy continues
- **Critical Battery (<3.3V)**: Therapy blocked, shutdown

### Error Recovery

- Clear LED indicators for all error states
- Graceful degradation when possible
- Manual restart required for critical failures

## Related Documentation

- [Architecture](Architecture) - Technical implementation details
- [Synchronization Protocol](Synchronization-Protocol) - Deep dive into PING/PONG and MACROCYCLE
- [Boot Sequence](Boot-Sequence) - Connection establishment process
- [BLE Protocol](BLE-Protocol) - Complete command reference

_Understanding these concepts will help you work effectively with the BlueBuzzah firmware._
