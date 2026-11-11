# System Concepts

Understanding the core concepts behind BlueBuzzah bilateral haptic stimulation.

## What is vCR stimulation?

**Vibrotactile Coordinated Reset (vCR)** is a pattern of precisely timed fingertip vibrations described in published research. BlueBuzzah reproduces the pattern; it makes no claim about what the pattern does.

### Research background

- Inspired by published Coordinated Reset (CR) research
- Uses fingertip vibration, nothing electrical or invasive
- Both hands are stimulated, as in the published studies

### How It Works

1. **Random Pattern Generation**: Each cycle activates fingers in a randomized order
2. **Precise Timing**: Sub-millisecond timing control for consistent stimulation
3. **Jitter Introduction**: Slight timing variations, as the study's noisy vCR arm used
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
        P1["Controls session timing"]
        P2["Generates patterns for both gloves"]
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

**Command-Driven Architecture** keeps clock drift from accumulating:

- PRIMARY explicitly commands SECONDARY for every motor activation
- Every `MC` message carries a fresh clock offset, so clock agreement only has to hold for one macrocycle (a few seconds); PING/PONG keeps the offset current, following crystal drift, for the whole session
- SECONDARY halts immediately if PRIMARY connection lost (safety)

### Unified Codebase

Both gloves run **identical firmware**:

- Role stored in `/settings.bin`, set over USB serial with `SET_ROLE` (on v2, holding the USER button at boot forces SECONDARY)
- Same binary flashed to both devices (one build per board)
- Role-aware code branches handle differences

```cpp
if (deviceRole == DeviceRole::PRIMARY) {
    therapy.setSendMacrocycleCallback(onSendMacrocycle);
    // ... PRIMARY-only session and sync callbacks
}
```

## Bilateral Synchronization

The key challenge: Both hands must feel simultaneous stimulation.

### Synchronization Accuracy

| Target                     | Achieved                              |
| -------------------------- | ------------------------------------- |
| Human perception threshold | 20-40ms                               |
| Published vCR protocols    | <50ms                                 |
| BlueBuzzah (default build) | **<300µs** average, <1ms P95 (target; hardware validation pending) |
| BlueBuzzah (connection-anchor timestamping, v2 only, experimental and off by default) | **<50µs** average, <200µs P95 (target) |

> **Validation**: The system runs on a 1MHz hardware timebase (TIMER4 + HFXO on v2, `esp_timer` on v3); accuracy against that timebase is pending hardware validation — see `docs/SYNC_VALIDATION.md` in the firmware repo.

> **PHY-Aware Convergence** (v2): After a BLE PHY upgrade (1M → 2M), RTT statistics reset automatically. A converged clock offset is kept; if sync hadn't converged yet it restarts and reconverges in ~350ms at 70ms PINGs. v3 requests 2M PHY at connect, before sync traffic starts.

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
   - All sync timestamps come from a 1MHz free-running counter, giving true 1µs resolution: nRF52840 TIMER4 + HFXO crystal on v2, `esp_timer_get_time()` on v3
   - PRIMARY schedules every event at an absolute `baseTime` on a fixed macrocycle grid, starting 300ms from now (`SYNC_MAX_LEAD_TIME_US + MACROCYCLE_PREPARE_MARGIN_US`). Every macrocycle goes out at its prepare point, that far before its first onset. `baseTime` sits just before the first slot so jittered event times stay positive. A macrocycle with less than the adaptive lead (70-150ms from measured RTT) left when it goes out is skipped, never compressed. SECONDARY converts `baseTime` to its own clock with the offset carried in the `MC` message
   - PING/PONG runs every 70ms until sync is valid (~350ms after the gloves connect), then 1Hz when idle and 4Hz during a session for tighter drift tracking

See [Synchronization Protocol](Synchronization-Protocol) for detailed PTP algorithm and quality filtering.

### MACROCYCLE Command Flow

Stimulation is delivered as batched **macrocycles**, not single `BUZZ` commands. PRIMARY computes a whole macrocycle (3 patterns × fingers: 12 events at 4 fingers, 15 at 5), schedules them at an absolute future `baseTime`, sends one `MC` message carrying the clock offset, and both gloves fire the same events at the same absolute times. (`BUZZ` is a reserved/unused command type — see the [Synchronization Protocol](Synchronization-Protocol#macrocycle-command).)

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

    Note over P: Build macrocycle (12 events at 4 fingers, 15 at 5) at the next grid baseTime
    P->>S: MC:seq|baseTime|clockOffset|...|events
    S->>P: MC_ACK:seq
    Note over S: Apply offset, schedule all events on ActivationQueue
    Note over P,S: Both gloves fire each event at its absolute scheduled time (target <300µs apart)
```

## Patterns

### Pattern Types

**Random Permutation (RNDP)**

- Each finger (0-3 on v2; 0-4 on v3, where 4 is the thumb) activated exactly once per cycle
- Order randomized using Fisher-Yates shuffle
- Prevents predictable stimulation patterns

**Sequential**

- Fixed order: Index → Middle → Ring → Pinky (→ Thumb on v3)
- With `MIRROR:0` the SECONDARY runs the reverse order; with `MIRROR:1` both hands run the same order
- Used by the Gentle profile (mirrored)

**Mirrored**: a random permutation that is always mirrored, whatever the `MIRROR` setting. No built-in profile uses it.

**Jitter** moves each burst's onset, not the gaps between bursts. Bursts sit on a fixed grid of slots, and each onset is shifted at random within ±(TIME_ON + TIME_OFF) × JITTER / 2 of its own slot (±19.6ms at 100/67ms and 23.5%). Shifts don't add up from one burst to the next, and only the first burst of a session stays exactly on its slot. The shift is capped at (TIME_OFF − 6ms) / 2, so adjacent bursts stay at least 5ms apart after event times round to whole milliseconds.

### Mirroring Modes

| Mode             | Setting         | Behavior                  | Use Case             |
| ---------------- | --------------- | ------------------------- | -------------------- |
| **Mirrored**     | `MIRROR:1`      | Same finger on both hands | Noisy vCR protocol   |
| **Non-mirrored** | `MIRROR:0`      | Independent sequences     | Regular vCR protocol |

**Example Mirrored Cycle** (v2, 4 fingers):

```
PRIMARY:    [2, 0, 3, 1]  (Ring, Index, Pinky, Middle)
SECONDARY:  [2, 0, 3, 1]  (Same sequence)
```

**Example Non-Mirrored Cycle** (v2, 4 fingers):

```
PRIMARY:    [2, 0, 3, 1]  (Ring, Index, Pinky, Middle)
SECONDARY:  [1, 3, 0, 2]  (Different random sequence)
```

### Timing Parameters

| Parameter | Default | Range      | Description          |
| --------- | ------- | ---------- | -------------------- |
| TIME_ON   | 100ms   | 50-200ms   | Vibration duration   |
| TIME_OFF  | 67ms    | 30-200ms   | Inter-burst interval |
| JITTER    | 0% (Regular, Custom), 15% (Gentle), 23.5% (Noisy, Hybrid, Quick Test) | 0-50% | Random shift of each burst onset |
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
    title Macrocycle Structure (4 fingers, 3.34s)
    dateFormat x
    axisFormat %S.%Ls

    section Patterns
    Pattern 1 (4 × 167ms)   :active, p1, 0, 668
    Pattern 2 (4 × 167ms)   :active, p2, 668, 1336
    Pattern 3 (4 × 167ms)   :active, p3, 1336, 2004
    section Relax
    Relax (2 × 668ms)       :done, r1, 2004, 3340
```

**Timing calculation** (nominal; jitter shifts each burst around its slot):
- `Burst slot = TIME_ON + TIME_OFF = 100ms + 67ms = 167ms`
- `Pattern = N × 167ms`, with N = fingers in use: the smaller of the profile's `FINGERS` and the motors detected at boot (668ms at 4 fingers, 835ms at 5). The 3 patterns run back-to-back.
- `Relax = 2 × N × (TIME_ON + TIME_OFF)` = 1336ms at 4 fingers, 1670ms at 5.
- Macrocycle period is fixed at `5 × N × (TIME_ON + TIME_OFF)`: 3.34s at 4 fingers, 4.175s at 5. BLE lead time doesn't change it.

## Profiles

### Built-in Profiles

| ID  | Profile     | Jitter | Mirror | Description                                    |
| --- | ----------- | ------ | ------ | ---------------------------------------------- |
| 1   | Regular vCR | 0%     | No     | Non-mirrored, no jitter                        |
| 2   | Noisy vCR   | 23.5%  | Yes    | Mirrored with jitter                           |
| 3   | Hybrid vCR  | 23.5%  | No     | Non-mirrored with jitter                       |
| 4   | Custom vCR  | 0%     | No     | Amplitude 100%; defaults match Regular vCR; the only editable profile |
| 5   | Gentle      | 15%    | Yes    | Lower amplitude (30-70%), sequential           |
| 6   | Quick Test  | 23.5%  | Yes    | 5-minute session for testing                   |

### Frequency Randomization

No built-in profile randomizes motor frequency: every profile runs at 250 Hz. The firmware can still randomize it per finger, per pattern (210-255 Hz in 5 Hz steps, like the original firmware's `randrange(210, 260, 5)`), with each burst's frequency carried in the macrocycle so both gloves match.

### Custom Parameters

Only the Custom profile can be edited. Load it first (`PROFILE_LOAD:4`), then adjust parameters over BLE (times in ms, jitter in %):

```
PROFILE_CUSTOM:ON:150:OFF:80:JITTER:10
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
    IDLE --> READY: gloves connected
    READY --> RUNNING: START
    IDLE --> RUNNING: START
    RUNNING --> PAUSED: PAUSE
    PAUSED --> RUNNING: RESUME
    RUNNING --> STOPPING: STOP / duration reached
    PAUSED --> STOPPING: STOP
    STOPPING --> IDLE
    RUNNING --> CONNECTION_LOST: glove link lost
    CONNECTION_LOST --> READY: reconnected
    CONNECTION_LOST --> IDLE: no peer for 30s
```

### Session States

| State    | Description         | Motors | Timer    | LED |
| -------- | ------------------- | ------ | -------- | --- |
| IDLE     | No active session   | Off    | Stopped  | Blue, slow breathe |
| READY    | Gloves connected, no session | Off | Stopped | Green, solid |
| RUNNING  | Active session      | Active | Running  | Green, slow pulse (off with `THERAPY_LED_OFF`) |
| PAUSED   | Session paused      | Off once the current macrocycle's queued bursts finish | Holds (paused time doesn't count toward the session) | Yellow, solid |
| STOPPING | Transitional; completes to IDLE immediately | Off | Stopped | Yellow, fast blink |

The full state machine has 11 states, including `CONNECTION_LOST` (purple blink for 30s, then `IDLE`) and `PHONE_DISCONNECTED`. `LOW_BATTERY` and `CRITICAL_BATTERY` are covered under [Battery Protection](#battery-protection); `ERROR` is covered under [Error Recovery](#error-recovery); `CONNECTING` is defined but never entered. See [BLE Protocol](BLE-Protocol#session-states).

## Safety Features

### Connection Monitoring

- **Keepalive (unified PING/PONG)**: PRIMARY sends a PING every 70ms until clock sync is valid, then every 1 second when idle, 4Hz during a session
- **Timeout**: SECONDARY halts after 6 seconds without a PING; during a session, PRIMARY stops the session after 6 seconds without a PONG
- **Motor Shutoff**: Immediate motor stop on connection loss

### Battery Protection

Same thresholds on both boards (v2 reads a VBAT ADC divider, v3 the DRV2605 VBAT register while motors are idle). Each glove checks its battery every 60 s between pulses, and on its first idle loop after boot; the SECONDARY also checks right after it connects and pushes each reading's battery level to the PRIMARY. A reading below a threshold is re-checked 5 s later, so a glove booted low is confirmed before the 30 s auto-start. A 0 V no-reading never counts. Each glove's LED shows its own battery:

- **Low Battery (<3.8V, two readings in a row)**: Too low to finish a 2-hour session. The LED turns orange (IDLE breathe, READY solid, RUNNING slow pulse, even with `THERAPY_LED_OFF`), a running session continues as `LOW_BATTERY`, and `SESSION_START` is refused with `Battery too low` (and auto-start skipped) while either glove is low. Clears at 3.9V
- **Critical Battery (<3.3V)**: After two readings in a row the glove enters `CRITICAL_BATTERY` (red urgent blink, motors off; a critical SECONDARY plays no macrocycles), and the PRIMARY stops a running session (`LAST_REASON:BATTERY`) when either glove is critical; a bench `TEST` is never stopped. Back to `IDLE` once the glove charges to 3.8V

Low battery never stops a session.

### Error Recovery

- LED indicators for boot init failures (red slow blink) and loss of the peer glove (purple)
- Graceful degradation when possible: boot continues after a hardware init failure, and a session starts with degraded timing if sync never converges
- A failed BLE init needs a restart
- A boot hardware fault (no motor driver, no motor task, or on v3 fewer than 4 motors) puts the glove in `ERROR`: red slow blink until reboot, motors off. Sessions and auto-start are refused while either glove is in `ERROR` (`Primary glove error` / `Secondary glove error`); a faulty SECONDARY reports it with `GLOVE_ERROR` when it connects

## Related Documentation

- [Architecture](Architecture) - Technical implementation details
- [Synchronization Protocol](Synchronization-Protocol) - Deep dive into PING/PONG and MACROCYCLE
- [Boot Sequence](Boot-Sequence) - Connection establishment process
- [BLE Protocol](BLE-Protocol) - Complete command reference

_Understanding these concepts will help you work effectively with the BlueBuzzah firmware._
