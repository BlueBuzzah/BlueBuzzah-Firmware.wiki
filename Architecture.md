# Architecture

BlueBuzzah v2 firmware architecture using Clean Architecture principles on Adafruit Feather nRF52840 Express.

**Platform**: Arduino C++ with PlatformIO
**Build System**: PlatformIO with Adafruit nRF52 BSP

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
        AP1["Session Manager"] ~~~ AP2["Profile Manager"] ~~~ AP3["Command Processor"]
    end
    subgraph Domain["Domain Layer"]
        direction LR
        DO1["Therapy Engine"] ~~~ DO2["Pattern Generator"] ~~~ DO3["Sync Protocol"]
    end
    subgraph Infrastructure["Infrastructure Layer"]
        direction LR
        IN1["BLE Service"] ~~~ IN2["Haptic Driver"] ~~~ IN3["Storage"] ~~~ IN4["Battery Monitor"]
    end
    subgraph Hardware["Hardware Layer"]
        direction LR
        HW1["nRF52840"] ~~~ HW2["DRV2605"] ~~~ HW3["TCA9548A"] ~~~ HW4["LRA Motors"]
    end
    Presentation --> Application --> Domain --> Infrastructure --> Hardware
```

## Module Organization

### File Structure

```
BlueBuzzah-Firmware/
├── platformio.ini              # Build configuration
├── include/
│   ├── config.h               # Pin definitions, constants
│   ├── types.h                # Enums, structs
│   ├── hardware.h             # HapticController, BatteryMonitor
│   ├── ble_manager.h          # BLE communication
│   ├── sync_protocol.h        # PING/PONG, clock sync
│   ├── hires_clock.h          # 1MHz hardware timebase (TIMER4 + HFXO)
│   ├── radio_anchor.h         # Radio-event anchor timestamping (experimental)
│   ├── therapy_engine.h       # Pattern generation, execution
│   ├── state_machine.h        # Therapy state machine
│   ├── menu_controller.h      # BLE command parsing
│   ├── profile_manager.h      # Built-in profiles, storage
│   └── latency_metrics.h      # Runtime latency measurement
├── src/
│   ├── main.cpp               # Entry point: setup() + loop()
│   └── [module implementations]
├── test/                       # Unit tests (Unity framework)
└── data/
    └── settings.json          # Device configuration
```

### Module Responsibilities

| Module            | Responsibility                | Layer          |
| ----------------- | ----------------------------- | -------------- |
| `main.cpp`        | Entry point, boot sequence    | Entry          |
| `menu_controller` | BLE command processing        | Presentation   |
| `session_manager` | Session lifecycle             | Application    |
| `profile_manager` | Therapy parameter management  | Application    |
| `therapy_engine`  | Pattern generation, execution | Domain         |
| `sync_protocol`   | PRIMARY-SECONDARY messaging   | Domain         |
| `hires_clock`     | 1MHz hardware timebase (TIMER4 + HFXO) | Infrastructure |
| `radio_anchor`    | Radio-event anchor timestamping (experimental) | Infrastructure |
| `state_machine`   | Therapy state transitions     | Domain         |
| `ble_manager`     | BLE radio, connections        | Infrastructure |
| `hardware`        | Motor control, battery, I2C   | Infrastructure |

## Role-Based Architecture

Both gloves run **identical firmware** with role-aware behavior.

### Unified Codebase

Role determined by `settings.json`:

```json
// PRIMARY device
{"deviceRole": "Primary"}

// SECONDARY device
{"deviceRole": "Secondary"}
```

### Role Polymorphism

```cpp
if (deviceConfig.role == DeviceRole::PRIMARY) {
    runPrimaryLoop();
} else {
    runSecondaryLoop();
}
```

### PRIMARY Responsibilities

| Function               | Description        |
| ---------------------- | ------------------ |
| Advertise BLE          | "BlueBuzzah" name  |
| Accept connections     | Phone + SECONDARY  |
| Orchestrate therapy    | Send MACROCYCLE messages |
| Send PING keepalive    | 1Hz idle / 4Hz therapy |
| Broadcast parameters   | On profile changes |
| Process phone commands | Via MenuController |

### SECONDARY Responsibilities

| Function                    | Description            |
| --------------------------- | ---------------------- |
| Scan for PRIMARY            | Connect during boot    |
| Receive SYNC commands       | START, MACROCYCLE, PING |
| Execute synchronized buzzes | After command received |
| Monitor keepalive timeout   | 6 seconds              |
| Safety halt                 | If PRIMARY disconnects |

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
        IDLE --> CONNECTING: POWER_ON
        CONNECTING --> READY: CONNECTED
        CONNECTING --> ERROR: ERROR_OCCURRED
        ERROR --> IDLE: RESET
    }

    state "Active Session" as session {
        RUNNING --> PAUSED: PAUSE_SESSION
        PAUSED --> RUNNING: RESUME_SESSION
        RUNNING --> STOPPING: STOP_SESSION
        PAUSED --> STOPPING: STOP_SESSION
        STOPPING --> READY: STOPPED
    }

    state "Battery Management" as battery {
        LOW_BATTERY --> CRITICAL_BATTERY: BATTERY_CRITICAL
        CRITICAL_BATTERY --> IDLE: FORCED_SHUTDOWN
    }

    READY --> RUNNING: START_SESSION
    RUNNING --> LOW_BATTERY: BATTERY_WARNING
    LOW_BATTERY --> RUNNING: BATTERY_OK

    READY --> CONNECTION_LOST: DISCONNECTED
    RUNNING --> CONNECTION_LOST: DISCONNECTED
    CONNECTION_LOST --> READY: RECONNECTED
    CONNECTION_LOST --> IDLE: RECONNECT_FAILED
```

### State Descriptions

| State              | Value | Description                  |
| ------------------ | ----- | ---------------------------- |
| IDLE               | 0     | No active session            |
| CONNECTING         | 1     | Establishing BLE             |
| READY              | 2     | Connected, ready for therapy |
| RUNNING            | 3     | Active therapy session       |
| PAUSED             | 4     | Session paused               |
| STOPPING           | 5     | Session ending               |
| ERROR              | 6     | Error condition              |
| LOW_BATTERY        | 7     | Battery < 20%                |
| CRITICAL_BATTERY   | 8     | Battery < 5%                 |
| CONNECTION_LOST    | 9     | BLE lost                     |
| PHONE_DISCONNECTED | 10    | Phone BLE lost (PRIMARY)     |

## Design Patterns

### Strategy Pattern (Pattern Generators)

```cpp
class PatternGenerator {
public:
    virtual Pattern generate(const PatternConfig& config) = 0;
};

class RandomPermutationGenerator : public PatternGenerator {
    Pattern generate(const PatternConfig& config) override;
};
```

### Observer Pattern (State Changes)

```cpp
void onStateChange(TherapyState from, TherapyState to) {
    ledController.setTherapyState(to);
}

stateMachine.setCallback(onStateChange);
```

### Dependency Injection

```cpp
TherapyEngine engine(hardware, stateMachine);  // Dependencies injected
```

### Factory Pattern (Profiles)

```cpp
TherapyConfig profile = ProfileFactory::createProfile("noisy_vcr");
```

## Hardware Abstraction

### Haptic Controller Architecture

```
[HardwareController]
    └── I2C Bus (Wire @ 400kHz)
        └── TCA9548A Multiplexer (0x70)
            ├── Port 0: DRV2605 (Index)   @ 0x5A
            ├── Port 1: DRV2605 (Middle)  @ 0x5A
            ├── Port 2: DRV2605 (Ring)    @ 0x5A
            └── Port 3: DRV2605 (Pinky)   @ 0x5A
```

### DRV2605 Configuration

```cpp
void configureDRV2605(Adafruit_DRV2605& driver) {
    driver.useLRA();                              // LRA actuator
    driver.writeRegister8(0x1D, control3 | 0x21); // Open-loop mode
    driver.writeRegister8(0x17, voltage);         // Peak voltage
    driver.writeRegister8(0x20, period);          // Frequency
    driver.setMode(DRV2605_MODE_REALTIME);        // RTP mode
}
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
    participant P as Protocol Handler
    participant SM as Session Manager
    participant TE as Therapy Engine
    participant H as Haptic Controller

    U->>P: START_SESSION
    P->>SM: startSession()
    SM->>TE: startSession(config)

    loop Until Session Complete
        TE->>TE: Generate pattern
        loop For each finger
            TE->>H: buzzFinger(finger, amplitude)
            TE->>TE: Wait TIME_ON
            TE->>H: stopFinger(finger)
            TE->>TE: Wait TIME_OFF
        end
    end

    TE->>SM: Session complete
    SM->>P: SessionInfo
    P->>U: SUCCESS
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

    PE->>PS: Build macrocycle (up to 12 events)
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
| Bluefruit stack | ~15 KB  | BLE overhead              |
| Application     | ~24 KB  | All classes               |
| **Available**   | ~232 KB | Headroom                  |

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

**Level 1: Fatal Errors** (Halt with LED indicator)

- Boot sequence failure
- I2C initialization failure
- Keepalive timeout

**Level 2: Recoverable Errors** (Log + Continue)

- SYNC command timeout
- Battery query timeout

**Level 3: User Errors** (BLE Error Response)

- Invalid command
- Invalid parameter
- Command during session

### Timeout Matrix

| Operation     | Timeout | Failure Action    |
| ------------- | ------- | ----------------- |
| Boot sequence | 30s     | Red LED, halt     |
| BLE scan      | 30s     | Red LED, halt     |
| Keepalive     | 6s      | Reconnect attempt |
| SYNC command  | 10s     | Log warning       |

## Hardware Reference

### Pin Assignments

| Function    | Pin | Notes           |
| ----------- | --- | --------------- |
| I2C SDA     | 26  | Data line       |
| I2C SCL     | 27  | Clock line      |
| Battery ADC | A6  | Voltage divider |
| NeoPixel    | D8  | Onboard RGB LED |

### I2C Address Map

| Device            | Address |
| ----------------- | ------- |
| TCA9548A Mux      | 0x70    |
| DRV2605 (via mux) | 0x5A    |

### Battery Thresholds

| Voltage  | Status   | Action          |
| -------- | -------- | --------------- |
| >3.4V    | Good     | Full operation  |
| <3.4V    | Low      | Warning state   |
| <3.3V    | Critical | Therapy blocked |

### Timing Constants

| Constant           | Value | Description                     |
| ------------------ | ----- | ------------------------------- |
| Boot timeout       | 30s   | Max boot time                   |
| Sync/keepalive (idle)    | 1s    | Unified PING/PONG (clock sync + keepalive) |
| Sync/keepalive (therapy) | 250ms (4Hz) | Higher-cadence sync during therapy |
| Keepalive timeout  | 6s    | 6 missed = lost                 |
| Timebase resolution | 1µs  | 1MHz hardware counter (TIMER4 + HFXO) |
| BLE interval       | 7.5ms | Requested connection interval   |
| BLE interval warn  | >12ms | Warning if negotiated too high  |
| Default TIME_ON    | 100ms | Burst duration                  |
| Default TIME_OFF   | 67ms  | Inter-burst interval            |

## Build Commands

```bash
# Build firmware
pio run

# Upload to device
pio run -t upload

# Upload LittleFS filesystem
pio run -t uploadfs

# Serial monitor
pio device monitor

# Run unit tests
pio test -e native

# Clean build
pio run -t clean
```

## Related Documentation

- [System Concepts](System-Concepts) - High-level overview
- [BLE Protocol](BLE-Protocol) - Command reference
- [Synchronization Protocol](Synchronization-Protocol) - Bilateral sync
- [Boot Sequence](Boot-Sequence) - Connection establishment
