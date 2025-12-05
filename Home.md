# BlueBuzzah Firmware Wiki

Technical documentation for the BlueBuzzah v2 bilateral haptic therapy gloves implementing vibrotactile Coordinated Reset (vCR) therapy.

## Quick Navigation

### Getting Started

- [Quick Start](Quick-Start) - Hardware setup, build, and first boot
- [System Concepts](System-Concepts) - Understanding vCR therapy and bilateral synchronization

### Architecture

- [Architecture](Architecture) - Clean Architecture, layers, modules, and design patterns

### Communication Protocols

- [BLE Protocol](BLE-Protocol) - 18 BLE commands via Nordic UART Service
- [Synchronization Protocol](Synchronization-Protocol) - PING/PONG latency compensation and bilateral sync
- Latency Metrics - Runtime measurement and diagnostics _(coming soon)_

### Hardware

- [Boot Sequence](Boot-Sequence) - 30-second connection window and LED indicators
- Calibration - Motor testing and intensity tuning _(coming soon)_

### Reference

- API Reference - Types, structs, and class documentation _(coming soon)_

### Development

- Testing - Hardware integration testing _(coming soon)_
- Troubleshooting - Common issues and solutions _(coming soon)_

---

## System Overview

```
┌────────────┐         ┌─────────────────┐         ┌─────────────────┐
│ Smartphone │◄──BLE──►│ PRIMARY Glove   │◄──BLE──►│ SECONDARY Glove │
│    App     │         │ (Left Hand)     │         │ (Right Hand)    │
└────────────┘         └─────────────────┘         └─────────────────┘
      │                        │                          │
      │                        │                          │
   Config &              Orchestrates              Follows PRIMARY
   Monitoring            Therapy Timing            Commands
```

Both gloves run **identical firmware**. Role is configured via `settings.json` stored in LittleFS flash.

---

## Key Specifications

| Specification           | Value                                                  |
| ----------------------- | ------------------------------------------------------ |
| **Platform**            | Adafruit Feather nRF52840 Express                      |
| **Build System**        | PlatformIO with Adafruit nRF52 BSP                     |
| **BLE Service**         | Nordic UART Service (NUS)                              |
| **Haptic Drivers**      | 4x DRV2605 per glove via TCA9548A I2C mux              |
| **Motors**              | 4 LRA actuators per glove (index, middle, ring, pinky) |
| **Sync Accuracy**       | Sub-10ms bilateral synchronization                     |
| **Connection Interval** | 7.5ms BLE                                              |
| **Firmware Version**    | 2.0.0                                                  |

---

## Core Concepts

### PRIMARY-SECONDARY Architecture

- **PRIMARY**: Controls therapy timing, connects to smartphone and SECONDARY
- **SECONDARY**: Follows PRIMARY commands for synchronized bilateral stimulation
- Both devices advertise as "BlueBuzzah" - role determined by configuration

### vCR Therapy Patterns

- **Random Permutation (RNDP)**: Each finger activated once per cycle in random order
- **Mirrored**: Same finger sequence on both hands (noisy vCR)
- **Non-mirrored**: Independent sequences per hand (regular vCR)
- **Jitter**: Timing variation for neural desynchronization

### Synchronization

- Command-driven architecture - PRIMARY sends explicit BUZZ commands
- PING/PONG latency measurement with EMA smoothing
- Hardware timer scheduling for sub-10ms bilateral accuracy

---

## Boot Sequence Summary

| Phase               | Duration      | LED Indicator    |
| ------------------- | ------------- | ---------------- |
| BLE Initialization  | 1-2s          | Rapid blue flash |
| Connection Wait     | 0-30s         | Rapid blue flash |
| SECONDARY Connected | Instant       | 5x green flash   |
| Waiting for Phone   | Until timeout | Slow blue flash  |
| Ready               | Indefinite    | Solid green      |
| Boot Failed         | Indefinite    | Slow red flash   |

---

## BLE Command Categories

| Category    | Commands                                                                             | Description                   |
| ----------- | ------------------------------------------------------------------------------------ | ----------------------------- |
| Device Info | `INFO`, `BATTERY`, `PING`                                                            | Device status and diagnostics |
| Profiles    | `PROFILE_LIST`, `PROFILE_LOAD`, `PROFILE_GET`, `PROFILE_CUSTOM`                      | Therapy configuration         |
| Session     | `SESSION_START`, `SESSION_PAUSE`, `SESSION_RESUME`, `SESSION_STOP`, `SESSION_STATUS` | Therapy control               |
| Calibration | `CALIBRATE_START`, `CALIBRATE_BUZZ`, `CALIBRATE_STOP`                                | Motor testing                 |
| System      | `HELP`, `RESTART`, `PARAM_SET`                                                       | System operations             |

See [BLE Protocol](BLE-Protocol) for complete command reference.

---

## Quick Links

- **Source Code**: `BlueBuzzah-Firmware/` repository
- **Hardware Docs**: `include/config.h` for pin definitions
- **Profiles**: Built-in Regular vCR, Noisy vCR, Hybrid vCR

---

_Last Updated: December 2025_
