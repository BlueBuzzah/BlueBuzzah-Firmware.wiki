# BlueBuzzah Firmware Wiki

Technical documentation for the BlueBuzzah bilateral haptic gloves, which implement vibrotactile Coordinated Reset (vCR) stimulation. One firmware codebase supports two hardware generations: v2 (Adafruit Feather nRF52840, 4 motors) and v3 (ESP32-S3-WROOM-1U-N8R8, 5 motors).

## Quick Navigation

### Getting Started

- [Quick Start](Quick-Start) - Hardware setup, build, and first boot
- [System Concepts](System-Concepts) - Understanding vCR stimulation and bilateral synchronization

### Architecture

- [Architecture](Architecture) - Clean Architecture, layers, modules, and design patterns

### Communication Protocols

- [BLE Protocol](BLE-Protocol) - 22 BLE commands via Nordic UART Service — formal protocol source of truth
- [Synchronization Protocol](Synchronization-Protocol) - PING/PONG latency compensation and bilateral sync
- Latency Metrics - Runtime measurement and diagnostics _(coming soon)_

### Hardware

- [Boot Sequence](Boot-Sequence) - Startup, 30-second phone window, and LED indicators
- Calibration - Motor testing and intensity tuning _(coming soon)_

### Reference

- API Reference - Types, structs, and class documentation _(coming soon)_

### Development

- Testing - Hardware integration testing _(coming soon)_
- Troubleshooting - Common issues and solutions _(coming soon)_

## System Overview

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
flowchart LR
    subgraph Phone["Smartphone App"]
        P1["Config &<br/>Monitoring"]
    end
    subgraph Primary["PRIMARY Glove"]
        P2["Orchestrates<br/>Session Timing"]
    end
    subgraph Secondary["SECONDARY Glove"]
        P3["Follows PRIMARY<br/>Commands"]
    end
    Phone <--"BLE"--> Primary <--"BLE"--> Secondary
```

Both gloves run **identical firmware**. Role is set over USB serial (`SET_ROLE`, normally by the Updater) and persisted in `/settings.bin` on internal flash (InternalFS on v2, LittleFS on v3).

## Key Specifications

### Hardware Generations

| Specification           | v2                                                 | v3                                                      |
| ----------------------- | -------------------------------------------------- | ------------------------------------------------------- |
| **Board**               | Adafruit Feather nRF52840 Express                  | ESP32-S3-WROOM-1U-N8R8                                  |
| **PlatformIO env**      | `adafruit_feather_nrf52840`                        | `pentabuzzer_esp32s3`                                   |
| **Framework / BLE stack** | Arduino, Adafruit nRF52 BSP (Bluefruit)          | Arduino ESP32 (pioarduino), NimBLE-Arduino              |
| **Haptic Drivers**      | 4x DRV2605 via TCA9548A I2C mux                    | 5x DRV2605 via TCA9548A I2C mux                         |
| **Motors**              | 4 LRA (index, middle, ring, pinky)                 | 5 LRA (adds thumb on finger index 4)                    |
| **Battery Sense**       | VBAT ADC (voltage divider)                         | DRV2605 VBAT register (no ADC divider)                  |
| **User Button**         | Yes (hold at boot to force SECONDARY)              | No                                                      |
| **Sync Timebase**       | 1MHz TIMER4 + HFXO crystal                         | `esp_timer` (1µs resolution)                            |
| **Flashing (Updater)**  | Nordic DFU over USB serial                         | espflash over USB serial                                |
| **`INFO` / advert ID**  | `HW:v2`, manufacturer data version byte `0x02`     | `HW:v3`, manufacturer data version byte `0x03`          |

Board differences live in `include/board_config.h`, selected by the `BOARD_BLUEBUZZAH_NRF52` / `BOARD_PENTABUZZER_ESP32S3` build macro. On v3 the motor JST ports are silk-labeled 1-5 in finger order: firmware finger N drives the port labeled N + 1.

### Common to Both

| Specification           | Value                                                  |
| ----------------------- | ------------------------------------------------------ |
| **BLE Service**         | Nordic UART Service (NUS)                              |
| **Sync Accuracy**       | Target <300µs average skew, pending hardware validation (see [System Concepts](System-Concepts#synchronization-accuracy)) |
| **Connection Interval** | 7.5-10ms glove link, 30-50ms phone link (verified at connect) |

## Core Concepts

### PRIMARY-SECONDARY Architecture

- **PRIMARY**: Controls session timing, connects to smartphone and SECONDARY
- **SECONDARY**: Follows PRIMARY commands for synchronized bilateral stimulation
- Only PRIMARY advertises (as "BlueBuzzah"); SECONDARY scans for that name and connects to it

### vCR Patterns

- **Random Permutation (RNDP)**: Each finger activated once per cycle in random order
- **Mirrored**: Same finger sequence on both hands (noisy vCR)
- **Non-mirrored**: Independent sequences per hand (regular vCR)
- **Jitter**: Timing variation, as in the study's noisy vCR arm

### Synchronization

- Command-driven architecture - PRIMARY sends batched MACROCYCLE messages
- PING/PONG latency measurement with EMA smoothing
- Microsecond hardware timebase for scheduling (target <300µs bilateral skew)

## Boot Sequence Summary

| Phase                        | Duration                 | LED Indicator                                   |
| ---------------------------- | ------------------------ | ----------------------------------------------- |
| LED / profile init           | Brief                    | Blue, fast blink                                |
| Role not set                 | Until `SET_ROLE`         | Orange, slow blink                              |
| Hardware init                | Brief                    | Cyan, fast blink (v3: red double blink for 5s if any of index to pinky shows `OPEN` or `NODRIVER`, or the thumb `NODRIVER`, a warning; boot continues) |
| Waiting for the other glove  | Indefinite (no timeout)  | Blue, slow breathe                              |
| Gloves connected             | Instant                  | Solid green, plus a short index-finger buzz     |
| PRIMARY waiting for phone    | Up to 30s                | Solid green; a session auto-starts if no phone connects (green slow pulse) |
| BLE init failed              | Indefinite               | Red, slow blink                                 |
| Boot hardware fault (`ERROR`) | Until reboot            | Red, slow blink; sessions refused               |

## BLE Command Categories

| Category    | Commands                                                                             | Description                   |
| ----------- | ------------------------------------------------------------------------------------ | ----------------------------- |
| Device Info | `INFO`, `BATTERY`, `PING`                                                            | Device status and diagnostics |
| Profiles    | `PROFILE_LIST`, `PROFILE_LOAD`, `PROFILE_GET`, `PROFILE_CUSTOM`, `PARAM_SET`         | Session configuration (only Custom is editable) |
| Session     | `SESSION_START`, `SESSION_PAUSE`, `SESSION_RESUME`, `SESSION_STOP`, `SESSION_STATUS` | Session control               |
| Calibration | `CALIBRATE_START`, `CALIBRATE_BUZZ`, `CALIBRATE_STOP`                                | Motor testing                 |
| System      | `HELP`, `RESTART`, `THERAPY_LED_OFF`, `DEBUG`                                        | System operations             |
| Debug       | `TEST`, `STOP`                                                                       | Hardware test (no response; not for app use) |

See [BLE Protocol](BLE-Protocol) for complete command reference.

## Quick Links

- **Source Code**: `BlueBuzzah-Firmware/` repository
- **Hardware Docs**: `include/board_config.h` for per-board pins and capabilities, `include/config.h` for shared constants
- **Profiles**: 6 built-in profiles (Regular, Noisy, Hybrid, Custom vCR + Gentle, Quick Test)
