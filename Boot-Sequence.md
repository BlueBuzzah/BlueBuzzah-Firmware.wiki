# Boot Sequence

Startup flow from power-on to a connected glove pair, with LED feedback at every stage.

## Overview

The boot sequence brings up hardware and BLE, then connects PRIMARY and SECONDARY. There is **no connection deadline**: PRIMARY advertises and SECONDARY scans until they find each other. When SECONDARY connects, PRIMARY opens a **30-second window** for the phone; if no phone connects in that window, a session auto-starts with the current profile.

### Boot Sequence Goals

1. **Establish bilateral synchronization** between PRIMARY and SECONDARY
2. **Optional phone connection** for app control
3. **Visual feedback** via LED at every stage
4. **Safety-first approach** - no motors run until a session starts; losing the glove link stops the session and all motors
5. **Automatic start** of the current profile if the gloves pair but no phone connects within 30 seconds

### Success Criteria

| Scenario          | PRIMARY | SECONDARY | Phone | Result                 |
| ----------------- | ------- | --------- | ----- | ---------------------- |
| Full Success      | ✓       | ✓         | ✓     | App control available  |
| Partial Success   | ✓       | ✓         | ✗     | A session auto-starts after 30s (current profile) |
| No SECONDARY      | ✓       | ✗         | ?     | PRIMARY stays IDLE (blue breathe), keeps advertising; no auto-start |
| No PRIMARY        | ✗       | ✓         | ✗     | SECONDARY stays IDLE (blue breathe), keeps scanning |

## PRIMARY Boot Sequence

### State Diagram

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
    [*] --> Startup: Power On
    note right of Startup
        LED: Blue Fast Blink
    end note

    Startup --> Unconfigured: No stored role
    note right of Unconfigured
        LED: Orange Slow Blink (waits for SET_ROLE, then reboots)
    end note

    Startup --> HardwareReady: Role loaded, hardware init done
    note right of HardwareReady
        LED: Cyan Fast Blink
    end note

    HardwareReady --> IDLE: BLE init complete (advertising)
    note right of IDLE
        LED: Blue Breathe
    end note

    HardwareReady --> BLEFailed: BLE init failed
    note right of BLEFailed
        LED: Red Slow Blink
    end note

    IDLE --> ERROR: Boot hardware fault
    note right of ERROR
        LED: Red Slow Blink (until reboot)
    end note

    IDLE --> READY: SECONDARY connects
    note right of READY
        LED: Solid Green (30s phone window starts)
    end note

    READY --> RUNNING: 30s, no phone (auto-start)
    READY --> RUNNING: Phone sends SESSION_START
    note right of RUNNING
        LED: Green Pulse
    end note

    READY --> CONNECTION_LOST: SECONDARY disconnects
    note right of CONNECTION_LOST
        LED: Purple Fast Blink
    end note
    CONNECTION_LOST --> READY: SECONDARY reconnects
    CONNECTION_LOST --> IDLE: 30s without peer
```

### Detailed Steps

**1. Startup**

- LED: Blue fast blink (250ms on/off)
- Serial starts at 115200; waits up to 3s for a USB serial host
- Load role from `/settings.bin`. No stored role: orange slow blink, print the `DEVICE NOT CONFIGURED` banner and then `[READY]`, wait for `SET_ROLE:PRIMARY|SECONDARY` over serial, then reboot
- v2: USER button (pin 7) held at boot forces SECONDARY

**2. Hardware Initialization**

- Initialize motors (DRV2605s behind the TCA9548A) and battery monitor
- LED when done: Cyan fast blink (held while BLE initializes). If a part failed: red slow blink, until the BLE stage sets the next color (check serial for `[WARNING] Some hardware initialization failed`)
- Boot hardware fault: no finger's motor driver initialized (`[ERROR] Haptic controller initialization failed`), or the motor task couldn't be created (`[ERROR] Motor task creation failed`). The v3 motor check never causes one (see [v3 Differences](#v3-differences)). Boot continues, but once the state machine starts the glove enters `ERROR`: red slow blink until reboot, and sessions are refused. A battery monitor failure isn't a fault

**3. BLE Initialization**

- LED: Blue breathe (IDLE). Red slow blink if BLE init failed
- Begin advertising as "BlueBuzzah"; accept connections from SECONDARY and phone
- Serial prints `[READY]` as the last line of setup, on both boards and in both roles. The Updater waits for it before sending commands

**4. SECONDARY Connects**

- SECONDARY identifies itself with `IDENTIFY:SECONDARY`
- LED: Solid green (READY); short buzz on the index finger (every connect; a disconnect gives a double buzz)
- 30-second phone window starts (unless a session already auto-started this boot)

**5. Phone Window (30s)**

- Phone connects: window cancelled; the app starts sessions
- No phone after 30s: a session auto-starts with the current profile. If clock sync isn't valid yet, it retries every second and starts anyway after 10 tries. A retry that finds the SECONDARY gone doesn't start
- LED during a session: green pulse (off when `THERAPY_LED_OFF` is enabled)
- SECONDARY disconnects during the window: window cancelled; a reconnect opens a new one

### Timeline Example

```
Time  | State                | LED                    | Connections
------|----------------------|------------------------|------------------
0.0s  | Startup              | Blue Fast Blink        | None
3.5s  | Hardware Ready       | Cyan Fast Blink        | None
4.5s  | IDLE (advertising)   | Blue Breathe           | None
7.0s  | READY                | Solid Green            | SECONDARY
15.0s | READY                | Solid Green            | SECONDARY + Phone
```

## SECONDARY Boot Sequence

### State Diagram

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
    [*] --> Startup: Power On
    note right of Startup
        LED: Blue Fast Blink
    end note

    Startup --> HardwareReady: Role loaded, hardware init done
    note right of HardwareReady
        LED: Cyan Fast Blink
    end note

    HardwareReady --> IDLE: BLE init complete (scanning)
    note right of IDLE
        LED: Blue Breathe
    end note

    IDLE --> READY: Connected to PRIMARY
    note right of READY
        LED: Solid Green
    end note

    READY --> RUNNING: PRIMARY starts session
    note right of RUNNING
        LED: Green Pulse
    end note

    READY --> CONNECTION_LOST: PRIMARY lost
    note right of CONNECTION_LOST
        LED: Purple Fast Blink
    end note
    CONNECTION_LOST --> READY: Reconnected
    CONNECTION_LOST --> IDLE: 30s without peer
```

### Detailed Steps

**1. Startup and Hardware Initialization**

- Same as PRIMARY (blue fast blink, then cyan fast blink; orange slow blink if no role is stored)

**2. Scanning**

- LED: Blue breathe (IDLE)
- Initialize BLE as Central
- Scan continuously for PRIMARY ("BlueBuzzah")

**3. Connected**

- Send `IDENTIFY:SECONDARY` to PRIMARY, then `GLOVE_ERROR` if this glove has a boot hardware fault (repeated with every battery check; the PRIMARY then refuses starts with `Secondary glove error`), then on v3 `MOTOR_STATUS:<tokens>` with its boot motor check (also repeated with every battery check; the PRIMARY reports it to the app as `INFO` `MOTS`)
- LED: Solid green (READY)
- Monitor PRIMARY's PINGs; 6s without one counts as connection lost
- Await commands from PRIMARY; LED pulses green while a session runs

## v3 Differences

- No USER button: the role always comes from `/settings.bin`
- The power controller starts first and drives the shared DRV2605 enable / TCA9548A reset / LED rail line (GPIO1) high
- Hardware init runs a motor check (a presence probe): each port is driven for about 0.15s, and a connected motor shows as a dip in the supply reading. It records a result per finger (`OK`, `OPEN`, `NODRIVER` or `UNKNOWN`, reported as `INFO` `MOTP`/`MOTS`, see [BLE Protocol](BLE-Protocol#info)). It's a warning, never a fault, because the supply dip is an indirect sign of a motor. It warns when any of index to pinky reads `OPEN` or `NODRIVER`, or the thumb reads `NODRIVER`: `[WARN] Motor check: <n>/5 motors responded - check JST connections` on serial (`<n>` counts `OK` fingers) and a red double blink for 5s, then boot continues normally. An empty thumb port on a 4-tactor glove is normal and doesn't warn, and `UNKNOWN` never warns. Session patterns always play index to pinky; the thumb joins only when the PRIMARY's check found it. If the supply dipped during the probe (USB-only power), its results are discarded with `[WARN] Motor check skipped: supply dipped during probe (USB-only power?)`, every finger reads `UNKNOWN`, nothing else warns, and the thumb sits out that boot
- With USB power present, serial prints `[POWER] USB power detected - motors still require a charged battery`
- Power switch (GPIO3) off: motors stop, a brief orange flash, then deep sleep. About 2 seconds after the slide, the hardware cuts the 3.3 V supply and the board is fully off. Switching on again powers it up through this sequence
- The 1MHz timebase is `esp_timer` (always running); there is no radio-anchor timestamping

## LED Indicator Reference

| State              | Color  | Pattern      | Frequency            | Meaning                                    |
| ------------------ | ------ | ------------ | -------------------- | ------------------------------------------ |
| Startup            | Blue   | Fast Blink   | 2 Hz (250ms on/off)  | Firmware starting                          |
| Unconfigured       | Orange | Slow Blink   | 0.5 Hz (1s on/off)   | No role stored; send `SET_ROLE` over serial |
| Hardware Ready     | Cyan   | Fast Blink   | 2 Hz                 | Hardware initialized, BLE starting         |
| Motor Check Warning | Red   | Double Blink | 1.25s cycle, for 5s  | v3: any of index to pinky `OPEN` or `NODRIVER`, or the thumb `NODRIVER`; boot continues normally |
| IDLE               | Blue   | Breathe      | 2s cycle             | Advertising/scanning, no glove link        |
| READY              | Green  | Solid        | -                    | Gloves connected                           |
| RUNNING            | Green  | Pulse        | 1.5s cycle           | Session running (off if `THERAPY_LED_OFF`) |
| CONNECTION_LOST    | Purple | Fast Blink   | 2 Hz                 | Glove link lost; IDLE after 30s            |
| Low battery        | Orange | Breathe / Solid / Pulse | as IDLE / READY / RUNNING | Battery below 3.8V: those three states turn orange |
| Critical battery   | Red    | Urgent Blink | ~3.3 Hz (150ms on/off) | Battery critical; charge the glove       |
| BLE Failed         | Red    | Slow Blink   | 0.5 Hz               | BLE init failed                            |
| ERROR              | Red    | Slow Blink   | 0.5 Hz               | Boot hardware fault; reboot after fixing it |

### LED Timing Diagram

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
  'cScale1': '#28a745',
  'cScale2': '#dc3545',
  'cScaleLabel0': '#fafafa',
  'cScaleLabel1': '#fafafa',
  'cScaleLabel2': '#fafafa'
}}}%%
gantt
    title PRIMARY Boot (Success with Phone)
    dateFormat X
    axisFormat %Ss

    section LED State
    Blue Fast Blink           :crit, blue1, 0, 4s
    Cyan Fast Blink           :crit, cyan1, after blue1, 1s
    Blue Breathe              :crit, blue2, after cyan1, 10s
    Solid Green               :active, green1, after blue2, 25s

    section Events
    SECONDARY connects        :milestone, m1, after blue2, 0s
    Phone connects            :milestone, m2, after blue2, 20s
```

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
  'cScale1': '#28a745',
  'cScaleLabel0': '#fafafa',
  'cScaleLabel1': '#fafafa'
}}}%%
gantt
    title PRIMARY Boot (Success without Phone)
    dateFormat X
    axisFormat %Ss

    section LED State
    Blue Fast Blink           :crit, blue1, 0, 4s
    Cyan Fast Blink           :crit, cyan1, after blue1, 1s
    Blue Breathe              :crit, blue2, after cyan1, 10s
    Solid Green               :active, green1, after blue2, 30s
    Green Pulse (session)     :active, green2, after green1, 5s

    section Events
    SECONDARY connects        :milestone, m1, after blue2, 0s
    Auto-start (no phone)     :milestone, m2, after green1, 0s
```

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
  'cScale1': '#dc3545',
  'cScaleLabel0': '#fafafa',
  'cScaleLabel1': '#fafafa'
}}}%%
gantt
    title No Peer Found (keeps searching)
    dateFormat X
    axisFormat %Ss

    section LED State
    Blue Fast Blink           :crit, blue1, 0, 4s
    Cyan Fast Blink           :crit, cyan1, after blue1, 1s
    Blue Breathe              :crit, blue2, after cyan1, 55s
```

## Connection Requirements

### BLE Advertisement Parameters (PRIMARY)

| Parameter | Value        |
| --------- | ------------ |
| Interval  | SECONDARY slot free: 20ms for 30s, then 152.5ms (v2); 20–152.5ms range (v3). SECONDARY connected: 500ms |
| Duration  | Continuous; restarts on disconnect |
| Name      | "BlueBuzzah" |

### BLE Scanning Parameters (SECONDARY)

| Parameter | Value        |
| --------- | ------------ |
| Interval  | 100ms (200ms if a link is still up) |
| Window    | 100ms, continuous (37.5ms if a link is still up; 38ms on v3) |
| Duration  | Continuous until connected; restarts on disconnect |
| Target    | NUS UUID + BlueBuzzah manufacturer data in the advert, or the name "BlueBuzzah" |

### Connection Established

After BLE connection:

1. **1MHz hardware timebase already running** - `hiresClockBegin()` brings up TIMER4 + HFXO during BLE initialization, right after the SoftDevice is enabled and before any connection or sync traffic (radio-anchor timestamping is also initialized here when the experimental flag is on). v3 uses the always-running `esp_timer` and has no radio anchors
2. **Identification** - SECONDARY sends `IDENTIFY:SECONDARY`. PRIMARY treats a connection that doesn't identify within 1s as a phone, and reclassifies it if `IDENTIFY:SECONDARY` arrives later while the SECONDARY slot is empty
3. PRIMARY begins sending PINGs (every 70ms until clock sync is valid, then 1 second idle / 4Hz during a session via unified PING/PONG keepalive)
4. SECONDARY monitors PING reception for connection health (6s timeout)
5. **Connection interval verified** - queried and logged after connection; warning if negotiated interval exceeds 12ms. The glove link requests 7.5–10ms; the phone link is deliberately requested at 30–50ms, so the warning is expected there
6. PING/PONG latency measurement starts immediately for clock synchronization
7. EMA-smoothed offset used for bilateral synchronization

See [Synchronization Protocol](Synchronization-Protocol) for details.

## Timing Analysis

### Typical Boot (Success)

| Event                                   | Duration   | Cumulative |
| --------------------------------------- | ---------- | ---------- |
| Arduino Boot                            | 0.3s       | 0.3s       |
| Serial wait (ends early with a USB host) | up to 3.0s | 3.3s       |
| Role load + fixed settle delay          | 0.5s       | 3.8s       |
| BLE Stack Init                          | 1.0s       | 4.8s       |
| Start Advertising/Scanning              | 0.1s       | 4.9s       |
| Device Discovery                        | 1.5s       | 6.4s       |
| Connection Establishment                | 0.5s       | 6.9s       |
| Service Discovery + IDENTIFY            | 0.3s       | 7.2s       |
| Clock sync (5 PINGs at 70ms)            | ~0.35s     | 7.6s       |
| **Total**                               |            | **~7.6s**  |

Hardware initialization is not broken out above; on v3 it includes the motor presence probe (about 0.5s per connected motor).

### No Peer Found

| Event                                   | Duration   | Cumulative |
| --------------------------------------- | ---------- | ---------- |
| Arduino Boot                            | 0.3s       | 0.3s       |
| Serial wait (ends early with a USB host) | up to 3.0s | 3.3s       |
| Role load + fixed settle delay          | 0.5s       | 3.8s       |
| BLE Stack Init                          | 2.0s       | 5.8s       |
| Advertising/Scanning (no peer)          | indefinite | -          |

There is no timeout: the glove stays in IDLE (blue breathe) and keeps searching until the peer appears.

## Troubleshooting

### Devices Stuck on Blue Breathing LED

**Possible Causes:**

1. Devices out of range (> 1-2 meters)
2. BLE interference
3. One device not powered on
4. Both devices have the same role

**Solutions:**

1. Place devices within 0.5 meters
2. Power cycle both devices
3. Check battery voltage (> 3.8V)
4. Send `GET_ROLE` over serial to each glove: one must be PRIMARY, the other SECONDARY

### Orange Slow Blink

The device has no stored role and is waiting on serial. Send `SET_ROLE:PRIMARY` or `SET_ROLE:SECONDARY` (115200 baud), or set the role with the BlueBuzzah Updater. The device reboots after saving.

### Red Slow Blink After Startup

**Possible Causes:**

1. BLE initialization failed
2. BLE hardware failure
3. Boot hardware fault (`ERROR`, held until reboot): no motor driver started or the motor task failed. The glove still pairs, but the phone's `SESSION_START` is refused with `Primary glove error` (or `Secondary glove error` when it's the SECONDARY) and a session doesn't auto-start

**Solutions:**

1. Check serial for `[FAILURE] BLE initialization failed`
2. Reflash firmware: `pio run -e <env> -t upload`
3. Check serial for initialization errors (`[ERROR] Haptic controller initialization failed`, `[ERROR] Motor task creation failed`)
4. v3: power cycle from a charged battery (the motor drivers need battery power)

### Purple Blinking LED

**Possible Causes:**

1. Glove link dropped (out of range, interference)
2. Other glove powered off or rebooted
3. No PING from PRIMARY for 6s (SECONDARY)

**Solutions:**

1. Bring the gloves closer; they reconnect on their own and return to solid green
2. Check both serial logs for `[DISCONNECT]` lines and the HCI reason

### Boot Succeeds But Sessions Fail

**Possible Causes:**

1. Haptic hardware not initialized
2. I2C communication failure
3. Initial sync failed

**Solutions:**

1. Test motors in calibration mode
2. Check I2C addresses (0x70 mux, 0x5A DRV2605)
3. Check serial for SYNC errors
4. v3: run from a charged battery (motors don't run on USB power) and check JST connections if the red double blink appeared at boot (`[WARN] Motor check:` on serial; `INFO` `MOTP`/`MOTS` show which fingers didn't respond)

### Intermittent Boot Failures

**Possible Causes:**

1. BLE interference varies
2. Battery voltage borderline
3. Timing race condition

**Solutions:**

1. Monitor battery voltage (should be > 3.5V)
2. Enable debug logging
3. Check serial `[DISCONNECT] HCI Reason:` lines for supervision timeouts

## Best Practices

### For Reliable Boot

1. Power on devices in **any order**; they pair whenever both are up. To control the session from the app, connect the phone within **30 seconds** of the gloves going solid green, or a session auto-starts
2. Keep devices **close** (< 1 meter) during boot
3. Ensure **good battery** (> 3.5V)
4. **Avoid BLE interference** (Wi-Fi routers, other Bluetooth)
5. **Monitor LED feedback** for diagnostic information

### For Development

1. Use **serial monitor** for detailed logs
2. Test **one component at a time**
3. Use **calibration mode** to verify hardware
4. Check the **stored role** (`GET_ROLE`) before assuming hardware failure

## Error Recovery

Connection problems recover without a power cycle:

- **No peer at boot**: PRIMARY keeps advertising and SECONDARY keeps scanning. There is no timeout
- **Glove link lost**: both gloves stop the session and show CONNECTION_LOST (purple). Advertising and scanning restart; on reconnect they return to READY. After 30s without the peer they show IDLE (blue breathe) but keep searching. Auto-start fires at most once per boot; after it has, a reconnect doesn't reopen the phone window
- **Missing IDENTIFY**: an unidentified connection is treated as a phone after 1s and reclassified if `IDENTIFY:SECONDARY` arrives later

Initialization failures are not retried. Fix the cause, then power cycle:

- BLE initialization failure (red slow blink)
- Hardware initialization failure (motors or battery monitor). No motor driver or no motor task holds the glove in `ERROR` (red slow blink) until it reboots

## Related Documentation

- [System Concepts](System-Concepts) - PRIMARY-SECONDARY architecture
- [Synchronization Protocol](Synchronization-Protocol) - Time sync details
- [Architecture](Architecture) - Boot code location
- [Quick Start](Quick-Start) - First-time setup
