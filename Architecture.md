# Architecture

BlueBuzzah firmware architecture using Clean Architecture principles. One codebase builds for two boards:

| Board | PlatformIO env | MCU | Motors | BLE stack |
| ----- | -------------- | --- | ------ | --------- |
| v2: Adafruit Feather nRF52840 Express | `adafruit_feather_nrf52840` | nRF52840 | 4 | Bluefruit (SoftDevice) |
| v3 (ESP32-S3-WROOM-1U-N8R8) | `pentabuzzer_esp32s3` | ESP32-S3 | 5 (adds thumb) | NimBLE |

**Platform**: Arduino C++20 with PlatformIO
**Board selection**: build macro (`BOARD_BLUEBUZZAH_NRF52` / `BOARD_PENTABUZZER_ESP32S3`) set per env in `platformio.ini`; per-board pins and `MAX_ACTUATORS` live in `include/board_config.h`

## Overview

### Architecture Goals

1. **Testability**: Easy to test business logic without hardware
2. **Maintainability**: Clear module boundaries and responsibilities
3. **Extensibility**: Simple to add new features or change implementations
4. **Portability**: Hardware abstraction enables platform changes
5. **Reliability**: Explicit state management and error handling

### High-Level Structure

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
    subgraph Presentation["Presentation Layer"]
        direction LR
        PR1["BLE Command Handler"] ~~~ PR2["Response Formatter"] ~~~ PR3["LED UI"]
    end
    subgraph Application["Application Layer"]
        direction LR
        AP1["State Machine"] ~~~ AP2["Profile Manager"]
    end
    subgraph Domain["Domain Layer"]
        direction LR
        DO1["Pattern Engine"] ~~~ DO2["Pattern Generator"] ~~~ DO3["Sync Protocol"]
    end
    subgraph Infrastructure["Infrastructure Layer"]
        direction LR
        IN1["BLE Manager"] ~~~ IN2["Haptic Driver"] ~~~ IN3["Storage"] ~~~ IN4["Battery Monitor"]
    end
    subgraph Hardware["Hardware Layer"]
        direction LR
        HW1["nRF52840 / ESP32-S3"] ~~~ HW2["DRV2605"] ~~~ HW3["TCA9548A"] ~~~ HW4["LRA Motors"]
    end
    Presentation --> Application --> Domain --> Infrastructure --> Hardware
```

## Module Organization

### File Structure

```
BlueBuzzah-Firmware/
├── platformio.ini              # Build envs (one per board + native test envs)
├── partitions_penta.csv        # v3 flash partition table
├── deploy.py                   # Interactive dual-glove deployment
├── include/
│   ├── board_config.h         # Per-board pins, MAX_ACTUATORS, battery hardware
│   ├── platform.h             # Critical sections, barriers, reset, RTOS headers
│   ├── config.h               # Shared constants, BLE/sync tuning, PARAM_* bounds
│   ├── types.h                # Enums, structs, macrocycle format
│   ├── drive_math.h           # Battery percent curve, amplitude-to-RTP, LRA period math
│   ├── motor_check.h          # Boot motor check tokens and per-finger warning rule
│   ├── motor_check_info.h     # INFO MOTP/MOTS emission
│   ├── internal_messages.h    # Glove-to-glove prefixes the menu must ignore
│   ├── hardware.h             # HapticController, BatteryMonitor, LEDController
│   ├── vbat_estimator.h       # Battery voltage from DRV2605 VBAT register (v3)
│   ├── power_controller.h     # Power switch + shutdown (v3; no-op on v2)
│   ├── fs_backend.h           # Filesystem shim
│   ├── ble_manager.h          # BLEManager API (backend chosen per board)
│   ├── sync_protocol.h        # PING/PONG, clock sync, MACROCYCLE serialization
│   ├── hires_clock.h          # 1MHz timebase (TIMER4 + HFXO on v2, esp_timer on v3)
│   ├── radio_anchor.h         # Radio-event anchor timestamping (experimental, v2 only)
│   ├── activation_queue.h     # Scheduled motor events for the FreeRTOS motor task
│   ├── motor_event_buffer.h   # Lock-free staging buffer (BLE callback -> loop)
│   ├── deferred_queue.h       # ISR-safe work queue
│   ├── therapy_engine.h       # Pattern generation, macrocycle scheduling
│   ├── state_machine.h        # Session state machine
│   ├── menu_controller.h      # Phone/serial command parsing
│   ├── profile_manager.h      # Built-in profiles, settings storage
│   └── latency_metrics.h      # Runtime latency measurement
├── src/
│   ├── main.cpp               # Entry point: setup() + loop()
│   ├── ble_manager_nrf52.cpp  # Bluefruit backend (v2)
│   ├── ble_manager_esp32.cpp  # NimBLE backend (v3)
│   ├── fs_backend_{nrf52,esp32,mock}.cpp       # InternalFS / LittleFS / in-memory
│   ├── power_controller_{nrf52,esp32}.cpp      # No-op / v3 power path
│   └── [other module implementations]
├── scripts/                    # package_penta.py (v3 release package), coverage and sync-skew helpers
└── test/                       # Unit tests (Unity framework)
```

### Module Responsibilities

| Module            | Responsibility                | Layer          |
| ----------------- | ----------------------------- | -------------- |
| `main.cpp`        | Entry point, boot sequence    | Entry          |
| `menu_controller` | Phone (BLE) and serial command processing | Presentation   |
| `state_machine`   | Session state transitions     | Application    |
| `profile_manager` | Profile parameter management, settings persistence | Application    |
| `therapy_engine`  | Pattern generation, execution | Domain         |
| `sync_protocol`   | PRIMARY-SECONDARY messaging   | Domain         |
| `activation_queue` | Motor event scheduling (FreeRTOS motor task) | Infrastructure |
| `motor_event_buffer`, `deferred_queue` | Hand-off from BLE callbacks to loop (no I2C in callbacks) | Infrastructure |
| `hires_clock`     | 1MHz timebase (TIMER4 + HFXO on v2, `esp_timer` on v3) | Infrastructure |
| `radio_anchor`    | Radio-event anchor timestamping (experimental; inert stubs on v3) | Infrastructure |
| `latency_metrics` | Runtime latency and sync quality reporting | Infrastructure |
| `ble_manager_nrf52` / `ble_manager_esp32` | BLE radio, connections (same `BLEManager` API) | Infrastructure |
| `hardware`        | Motor control, battery, LED, I2C mux | Infrastructure |
| `vbat_estimator`  | Battery voltage from DRV2605 VBAT register (v3 has no battery ADC) | Infrastructure |
| `fs_backend_*`    | Filesystem: InternalFS (v2), LittleFS (v3), mock (native) | Infrastructure |
| `power_controller_*` | Power switch + shutdown (v3); no-op (v2) | Infrastructure |

## Role-Based Architecture

Both gloves run **identical firmware** with role-aware behavior.

### Unified Codebase

Role is stored in the binary settings file `/settings.bin` (packed `SettingsData` in `profile_manager.h`) and set over USB serial with `SET_ROLE:PRIMARY` or `SET_ROLE:SECONDARY`:

```cpp
// SettingsData field
uint8_t role;  // 0=PRIMARY, 1=SECONDARY
```

A device with no stored role blocks at boot (orange slow blink) until it receives `SET_ROLE`, then reboots. On v2, holding the USER button (D7) at boot forces SECONDARY.

### Role Polymorphism

One `loop()` runs on both roles; role-specific work is gated inline:

```cpp
if (deviceRole == DeviceRole::SECONDARY && ble.isPrimaryConnected()) {
    // check PRIMARY keepalive
}
if (deviceRole == DeviceRole::PRIMARY && ble.isSecondaryConnected() && therapy.isRunning()) {
    // check SECONDARY keepalive
}
```

### PRIMARY Responsibilities

| Function               | Description        |
| ---------------------- | ------------------ |
| Advertise BLE          | "BlueBuzzah" name  |
| Accept connections     | Phone + SECONDARY  |
| Orchestrate the session    | Send MACROCYCLE messages |
| Send PING keepalive    | 70ms until synced, then 1Hz idle / 4Hz in-session |
| Relay to SECONDARY     | Session commands, LED/debug setting syncs, calibration buzzes, battery queries (pattern parameters ride in each MACROCYCLE) |
| Process phone commands | Via MenuController |

### SECONDARY Responsibilities

| Function                    | Description            |
| --------------------------- | ---------------------- |
| Scan for PRIMARY            | Connect during boot    |
| Receive SYNC commands       | START, PAUSE, RESUME, STOP, MACROCYCLE, PING |
| Execute synchronized buzzes | At scheduled absolute time |
| Monitor keepalive timeout   | 6 seconds              |
| Safety stop                 | If PRIMARY is lost: stop the session and motors, rescan |

See [System Concepts](System-Concepts) for more on PRIMARY-SECONDARY architecture.

## State Machine

The system has 11 distinct states:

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

    state "Connection" as conn {
        IDLE --> READY: CONNECTED
        READY --> CONNECTION_LOST: DISCONNECTED
        CONNECTION_LOST --> READY: CONNECTED
        CONNECTION_LOST --> IDLE: RECONNECT_FAILED (30s)
    }

    state "Active Session" as session {
        RUNNING --> PAUSED: PAUSE_SESSION
        PAUSED --> RUNNING: RESUME_SESSION
        RUNNING --> STOPPING: STOP_SESSION
        PAUSED --> STOPPING: STOP_SESSION
        RUNNING --> LOW_BATTERY: BATTERY_WARNING
        LOW_BATTERY --> RUNNING: BATTERY_OK
        LOW_BATTERY --> PAUSED: PAUSE_SESSION
        LOW_BATTERY --> STOPPING: STOP_SESSION
    }

    state "Rules defined, never triggered" as unused {
        CONNECTING
    }

    READY --> RUNNING: START_SESSION
    IDLE --> RUNNING: START_SESSION
    IDLE --> ERROR: ERROR_OCCURRED (boot fault)
    STOPPING --> IDLE: STOPPED
    RUNNING --> CONNECTION_LOST: DISCONNECTED
    PAUSED --> CONNECTION_LOST: DISCONNECTED

    READY --> PHONE_DISCONNECTED: PHONE_LOST
    RUNNING --> PHONE_DISCONNECTED: PHONE_LOST
    PHONE_DISCONNECTED --> READY: PHONE_RECONNECTED (previous state)
    PHONE_DISCONNECTED --> RUNNING: PHONE_RECONNECTED (previous state)
    PHONE_DISCONNECTED --> STOPPING: STOP_SESSION
    PHONE_DISCONNECTED --> CONNECTION_LOST: DISCONNECTED

    LOW_BATTERY --> CONNECTION_LOST: DISCONNECTED
    LOW_BATTERY --> PHONE_DISCONNECTED: PHONE_LOST
    PHONE_DISCONNECTED --> LOW_BATTERY: PHONE_RECONNECTED (previous state)
    LOW_BATTERY --> CRITICAL_BATTERY: BATTERY_CRITICAL (any state)
    CRITICAL_BATTERY --> IDLE: BATTERY_OK (charged)
    ERROR --> IDLE: RESET (never fired)
```

Notes (`src/state_machine.cpp`, `src/main.cpp`):

- A session that ends (STOP or duration reached) fires `STOP_SESSION` then `STOPPED`, landing in IDLE. `loop()` then promotes IDLE to READY with `CONNECTED` while the peer glove is still sending keepalives.
- CONNECTION_LOST returns to READY when the link comes back (`CONNECTED`), or drops to IDLE after `CONNECTION_LOST_TIMEOUT_MS` (30s) without peer traffic. Scanning/advertising for the peer continues either way.
- `PHONE_DISCONNECTED` is PRIMARY-only and informational; `PHONE_RECONNECTED` restores the previous state. A session that ends meanwhile (`STOP_SESSION`/`STOPPED`) or a glove-link loss (`DISCONNECTED`) leaves it, so a reconnecting phone never sees a finished session as `RUNNING`.
- CONNECTING has transition rules but nothing enters it. ERROR is entered once, at boot (`setup()` fires `ERROR_OCCURRED` after BLE init), when the glove has a hardware fault: no finger's motor driver initialized, or the motor task couldn't be created (the v3 boot motor check only warns, and a battery monitor failure doesn't count either). Nothing fires `RESET`/`FORCED_SHUTDOWN`, so ERROR holds until reboot: red slow blink, sessions refused (`Primary glove error`). A SECONDARY in ERROR sends `GLOVE_ERROR` after `IDENTIFY:SECONDARY` and acknowledges macrocycles but plays none; the PRIMARY then refuses starts (`Secondary glove error`) and ends a running session with `LAST_REASON:ERROR`.
- The battery states follow this glove's own battery level: `reconcileBatteryState()` runs every loop pass. RUNNING becomes LOW_BATTERY after two readings below 3.8 V (`BATTERY_WARNING`) and returns at 3.9 V (`BATTERY_OK`); LOW_BATTERY otherwise behaves like RUNNING, and a session resumed on a low battery goes RUNNING, then LOW_BATTERY. Two critical readings (< 3.3 V) fire `BATTERY_CRITICAL` from any state except ERROR or during a bench `TEST` (a critical SECONDARY acknowledges macrocycles but plays none), and `BATTERY_OK` returns CRITICAL_BATTERY to IDLE once the glove charges to 3.8 V. Across the pair, `SESSION_START` is refused with `Battery too low` and auto-start skipped while either glove is low (both are also skipped while either glove is in ERROR), and the PRIMARY stops a running session (`LAST_REASON:BATTERY`) when either glove is critical; it knows the SECONDARY's level from the SECONDARY's `BATRESPONSE` pushes.

### State Descriptions

| State              | Value | Description                  |
| ------------------ | ----- | ---------------------------- |
| IDLE               | 0     | No active session            |
| CONNECTING         | 1     | Establishing BLE (not currently entered) |
| READY              | 2     | Connected, ready for a session |
| RUNNING            | 3     | Active session       |
| PAUSED             | 4     | Session paused               |
| STOPPING           | 5     | Session ending               |
| ERROR              | 6     | Boot hardware fault; held until reboot |
| LOW_BATTERY        | 7     | Session running on a low battery |
| CRITICAL_BATTERY   | 8     | Battery critical; stopped until charged |
| CONNECTION_LOST    | 9     | PRIMARY-SECONDARY link lost  |
| PHONE_DISCONNECTED | 10    | Phone BLE lost (PRIMARY)     |

## Design Patterns

### Strategy Pattern (Pattern Generators)

```cpp
// TherapyEngine::generateNextPattern() picks a generator by PatternType
switch (_patternType) {
    case PatternType::RNDP:       _currentPattern = generateRandomPermutation(...); break;
    case PatternType::SEQUENTIAL: _currentPattern = generateSequentialPattern(...); break;
    case PatternType::MIRRORED:   _currentPattern = generateMirroredPattern(...);   break;
}
```

### Observer Pattern (State Changes)

```cpp
void onStateChange(const StateTransition& transition) {
    applyLed();  // LED from the new state and this glove's battery level
    // ... then motor stops for ERROR and CRITICAL_BATTERY; CONNECTION_LOST
    // leaves the stop to loop(), since it can run on the BLE callback
}

stateMachine.onStateChange(onStateChange);
```

### Dependency Injection

```cpp
menu.begin(&therapy, &battery, &haptic, &stateMachine, &profiles, &ble);  // Dependencies injected
therapy.setSendMacrocycleCallback(onSendMacrocycle);                       // Engine wired via callbacks
```

### Profile Loading

```cpp
profiles.loadProfileByName("noisy_vcr");
```

## Hardware Abstraction

### Haptic Controller Architecture

```
[HapticController]
    └── I2C Bus (Wire @ 400kHz)
        └── TCA9548A Multiplexer (0x70)
            ├── Channel 0: DRV2605 (Thumb)   @ 0x5A   (v3 only)
            ├── Channel 1: DRV2605 (Pinky)   @ 0x5A
            ├── Channel 2: DRV2605 (Ring)    @ 0x5A
            ├── Channel 3: DRV2605 (Middle)  @ 0x5A
            └── Channel 4: DRV2605 (Index)   @ 0x5A
```

The diagram shows v3. `MAX_ACTUATORS` is 4 on v2, 5 on v3. On v3, GPIO1 is the shared enable for all DRV2605s and the mux reset: toggling it resets every driver register. v3 motor ports are silk-labeled in finger order (firmware finger N drives the port labeled N + 1).

#### Finger-to-channel mapping

The firmware drives finger N on mux channel 3 − N on v2 and 4 − N on v3 (`FINGER_CHANNEL()` in `board_config.h`). Every channel select (`selectChannel()`, `selectChannelPersistent()`) goes through it, so the rest of the firmware, the BLE protocol and the apps only ever see finger numbers (0 = index).

| Finger | v2 mux channel | v3 mux channel |
|--------|----------------|----------------|
| 0 Index | 3 | 4 |
| 1 Middle | 2 | 3 |
| 2 Ring | 1 | 2 |
| 3 Pinky | 0 | 1 |
| 4 Thumb | n/a | 0 |

Why on v2: the PCB routes mux channel 0 to the pinky pads and channel 3 to the index pads, and v2 gloves were built that way on both hands. The original CircuitPython firmware never named fingers. It drove channels 0–3 as interchangeable motors in random order, so the order didn't matter. The current firmware gives each finger an identity. `CALIBRATE_BUZZ` (the apps' Test Motors) buzzes a named finger, and a profile with fewer fingers uses fingers 0 to N − 1. With channel = finger on v2, Test Motors' Index button buzzed the pinky, and a 3-finger profile dropped the index instead of the pinky. Mapping in firmware fixes existing v2 gloves without rewiring them. Both hands are wired alike, so the mapping is the same on PRIMARY and SECONDARY, and the bilateral finger pairing is unchanged.

Why on v3: the PCB routes mux channel 0 to the port labeled 5 and channel 4 to the port labeled 1. Reversing the channels puts the port labels in finger order, so finger N plugs into the port labeled N + 1.

### DRV2605 Configuration

```cpp
// HapticController::configureDRV2605 (src/hardware.cpp), condensed
drv.useLRA();                                   // LRA actuator
uint8_t control3 = drv.readRegister8(0x1D);
drv.writeRegister8(0x1D, control3 | 0x21);      // Open-loop mode
drv.writeRegister8(0x17, 118);                  // Peak voltage 2.50V (OD_CLAMP)
drv.writeRegister8(0x20, 40);                   // 250Hz (OL_LRA_PERIOD)
drv.setMode(DRV2605_MODE_REALTIME);             // RTP mode
drv.setRealtimeValue(0);                        // Motor off
```

## Data Flow

### Session Start Flow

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
    participant U as User/App
    participant MC as MenuController
    participant TE as Pattern Engine
    participant AQ as ActivationQueue (motor task)
    participant H as Haptic Controller

    U->>MC: SESSION_START
    MC->>MC: transition(START_SESSION), or ERROR:Cannot start in current state
    MC->>TE: startSession(duration, pattern, timeOn, timeOff, ...)
    MC->>MC: send START_SESSION to SECONDARY
    MC->>U: SESSION_STATUS:RUNNING

    loop Until session duration reached
        TE->>TE: generateMacrocycle() (3 patterns)
        TE->>TE: Send MACROCYCLE to SECONDARY
        TE->>AQ: Schedule each event at baseTime + delta
        loop Each scheduled event
            AQ->>H: activate(finger, amplitude)
            AQ->>H: deactivate(finger) after TIME_ON
        end
        TE->>TE: Relax wait
    end

    TE->>TE: stop()
    Note over MC,TE: loop() clears the queues and sends STOP_SESSION to a linked SECONDARY, then fires STOP_SESSION + STOPPED (FSM to IDLE)
```

### Bilateral Synchronization Flow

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
    participant PE as PRIMARY Engine
    participant PS as PRIMARY Sync
    participant SS as SECONDARY Sync
    participant SE as SECONDARY Engine

    PE->>PS: Build macrocycle (up to 3 × MAX_ACTUATORS events: 12 on v2, 15 on v3)
    PS->>SS: MACROCYCLE(baseTime, clockOffset, events[finger, amplitude, freqOffset])
    SS->>PS: MACROCYCLE_ACK
    SS->>SE: Schedule all events on ActivationQueue

    loop Each scheduled event
        PE->>PE: Execute event at absolute time (PRIMARY)
        SE->>SE: Execute event at absolute time (SECONDARY)
    end
```

See [Synchronization Protocol](Synchronization-Protocol) for detailed sync mechanics.

## Memory Management

### nRF52840 Memory Budget

| Region          | Size    | Usage                     |
| --------------- | ------- | ------------------------- |
| Flash           | 1 MB    | Code, constants, LittleFS |
| SRAM            | 256 KB  | Runtime data              |
| SoftDevice      | 24 KB   | BLE stack RAM (app RAM starts at `0x20006000`) |
| Application     | ~36 KB  | Static `.data` + `.bss`, including Bluefruit buffers |
| **Available**   | ~194 KB | Heap headroom             |

### Best Practices

```cpp
// GOOD: Static allocation
static uint8_t patternBuffer[32];

// AVOID: Dynamic allocation
uint8_t* buffer = new uint8_t[32];  // Heap fragmentation

// GOOD: Flash strings
Serial.println(F("BlueBuzzah initialized"));

// AVOID: Arduino String class
String msg = "SYNC:" + String(timestamp);  // Heap fragmentation

// PREFER: Fixed buffers
char msg[64];
snprintf(msg, sizeof(msg), "SYNC:%lu", timestamp);
```

## Error Handling

### Hierarchical Error Responses

**Level 1: Boot Errors** (LED indicator)

- No stored role: blocks with orange slow blink until `SET_ROLE` arrives over serial
- Hardware (I2C/haptic) or BLE initialization failure: red slow blink, boot continues (after a hardware failure the BLE stage replaces it with the next color)
- v3 motor check finds a problem finger (any of index to pinky `OPEN` or `NODRIVER`, or the thumb `NODRIVER`): `[WARN] Motor check:` on serial and a red double blink for 5s, then boot continues normally. A warning, never a fault. An empty thumb port on a 4-tactor glove is normal, and `UNKNOWN`, including a check discarded after a supply dip, never warns
- Boot hardware fault (no motor driver or no motor task): the glove enters ERROR after BLE init, red slow blink until reboot, sessions refused

**Level 2: Recoverable Errors** (Stop or log, then continue)

- Keepalive timeout: stop the session and motors, then reconnect (see below)
- BLE link drop: stop the session on both gloves
- SECONDARY battery query timeout: log, report SECONDARY battery as 0

**Level 3: User Errors** (BLE Error Response)

- Invalid command
- Invalid parameter
- Command during session

### Timeout Matrix

| Operation     | Timeout | Failure Action    |
| ------------- | ------- | ----------------- |
| Boot window (PRIMARY) | 30s | If SECONDARY connected and no phone, auto-start a session |
| BLE scan (SECONDARY) | None | Scans until PRIMARY found |
| IDENTIFY after connect | 1s | Classify connection as phone |
| Keepalive (SECONDARY) | 6s | Stop the session, CONNECTION_LOST, restart scan |
| Keepalive (PRIMARY, during a session) | 6s | Send STOP_SESSION, stop the session and motors |
| BLE supervision | 6s | Link drop, stop the session on both gloves |
| CONNECTION_LOST | 30s | Return to IDLE (reconnect continues) |
| SESSION_START before sync converged | 10s after SECONDARY connects | Start anyway (until then `Sync not ready`); both gloves stay silent until sync is valid, and 5 skipped macrocycles in a row end the session |
| SECONDARY battery query | 1s | Report 0 |

## Hardware Reference

### Pin Assignments

| Function    | v2 (Feather nRF52840) | v3 (ESP32-S3-WROOM-1U-N8R8) | Notes           |
| ----------- | --------------------- | ------------------ | --------------- |
| I2C SDA     | 22 (`PIN_WIRE_SDA`)   | GPIO5              | Data line       |
| I2C SCL     | 23 (`PIN_WIRE_SCL`)   | GPIO6              | Clock line      |
| Battery     | A6 (ADC, divider)     | none               | v3 reads DRV2605 VBAT register (0x21) |
| NeoPixel    | D8                    | GPIO4              | RGB status LED  |
| USER button | D7                    | none               | Held at boot forces SECONDARY |
| Driver enable | none                | GPIO1              | Shared DRV2605 EN + mux reset |
| Power switch | none                 | GPIO3              | Slide switch; off cuts the 3.3 V supply ~2 s later |
| USB power detect | none             | GPIO2              |                 |

### I2C Address Map

| Device            | Address |
| ----------------- | ------- |
| TCA9548A Mux      | 0x70    |
| DRV2605 (via mux) | 0x5A    |

### Battery Thresholds

| Voltage  | Status   | Action          |
| -------- | -------- | --------------- |
| ≥3.8V    | Good     | Full operation  |
| <3.8V    | Low      | Two readings in a row: can't finish a 2-hour session (`BATTERY_LOW_VOLTAGE`, per board): orange LED, RUNNING → LOW_BATTERY, `SESSION_START` refused if either glove is low; clears at 3.9V |
| <3.3V    | Critical | Two readings in a row: CRITICAL_BATTERY (red urgent blink), session stopped if either glove is critical; clears at 3.8V |

### Timing Constants

| Constant           | Value | Description                     |
| ------------------ | ----- | ------------------------------- |
| Boot window        | 30s   | PRIMARY waits for phone before auto-start (`STARTUP_WINDOW_MS`) |
| Sync acquire       | 70ms  | PING cadence until clock sync is valid (`SYNC_ACQUIRE_INTERVAL_MS`) |
| Sync/keepalive (idle)    | 1s    | Unified PING/PONG (clock sync + keepalive) |
| Sync/keepalive (session) | 250ms (4Hz) | Higher-cadence sync during a session |
| Keepalive timeout  | 6s    | 6 missed = lost                 |
| Connection lost    | 30s   | CONNECTION_LOST → IDLE without peer traffic (`CONNECTION_LOST_TIMEOUT_MS`) |
| Timebase resolution | 1µs  | 1MHz counter (TIMER4 + HFXO on v2, `esp_timer` on v3) |
| BLE interval       | 7.5–10ms | Requested glove-link interval (phone link: 30–50ms) |
| BLE interval warn  | >12ms | Warning if negotiated too high  |
| Default TIME_ON    | 100ms | Burst duration                  |
| Default TIME_OFF   | 67ms  | Inter-burst interval            |

## Build Commands

```bash
# Build firmware (v2 / v3)
pio run -e adafruit_feather_nrf52840
pio run -e pentabuzzer_esp32s3

# Upload to device
pio run -e <env> -t upload

# Serial monitor
pio device monitor

# Run unit tests (4-actuator / 5-actuator)
pio test -e native
pio test -e native_penta

# Clean build
pio run -e <env> -t clean
```

## Related Documentation

- [System Concepts](System-Concepts) - High-level overview
- [BLE Protocol](BLE-Protocol) - Command reference
- [Synchronization Protocol](Synchronization-Protocol) - Bilateral sync
- [Boot Sequence](Boot-Sequence) - Connection establishment
