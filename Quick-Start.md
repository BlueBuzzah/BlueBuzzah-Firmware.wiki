# Quick Start Guide

Get the BlueBuzzah firmware running on your hardware in minutes.

## Prerequisites

### Hardware

- 2x Adafruit Feather nRF52840 Express boards
- 2x TCA9548A I2C multiplexer breakouts
- 8x DRV2605 haptic driver breakouts (4 per glove)
- 8x LRA motors (4 per glove)
- 2x LiPo batteries (3.7V, 500mAh+ recommended)
- Wiring and connectors

### Software

- [PlatformIO](https://platformio.org/) (VSCode extension or CLI)
- Git
- Serial terminal (built into PlatformIO)

## 1. Clone the Repository

```bash
git clone https://github.com/your-org/BlueBuzzah-Firmware.git
cd BlueBuzzah-Firmware
```

## 2. Build the Firmware

```bash
# Build for nRF52840
pio run

# Expected output: SUCCESS
```

## 3. Configure Device Roles

Each glove needs a role configuration file. Create `data/settings.json`:

**PRIMARY Device**:

```json
{
  "deviceRole": "Primary"
}
```

**SECONDARY Device**:

```json
{
  "deviceRole": "Secondary"
}
```

Upload the filesystem:

```bash
pio run -t uploadfs
```

## 4. Upload Firmware

Connect each device via USB and upload:

```bash
# Upload firmware
pio run -t upload

# Monitor serial output
pio device monitor
```

Repeat for both devices with their respective `settings.json` files.

## 5. Verify Boot Sequence

Power on both devices simultaneously. Watch for LED indicators:

| Step | LED Pattern      | Meaning           |
| ---- | ---------------- | ----------------- |
| 1    | Rapid blue flash | BLE initializing  |
| 2    | 5x green flash   | Devices connected |
| 3    | Solid green      | Ready for therapy |

> [!WARNING]
> **Timeout**: If LED shows slow red flash after 30 seconds, devices failed to connect. See [Boot Sequence](Boot-Sequence) for troubleshooting.

## 6. Test BLE Connection

Use a BLE terminal app (e.g., nRF Connect) to connect to "BlueBuzzah":

```
Send: INFO
Recv: ROLE:PRIMARY
      NAME:BlueBuzzah
      FW:2.0.0
      BATP:3.72
      BATS:3.68
      STATUS:IDLE
```

## 7. Test Motors (Calibration Mode)

Enter calibration mode to test individual motors:

```
Send: CALIBRATE_START
Recv: MODE:CALIBRATION

Send: CALIBRATE_BUZZ:0:80:500
Recv: FINGER:0
      INTENSITY:80
      DURATION:500
```

| Finger Index | Device    | Finger                     |
| ------------ | --------- | -------------------------- |
| 0-3          | PRIMARY   | Index, Middle, Ring, Pinky |
| 4-7          | SECONDARY | Index, Middle, Ring, Pinky |

Exit calibration:

```
Send: CALIBRATE_STOP
Recv: MODE:NORMAL
```

## 8. Start a Therapy Session

```
Send: PROFILE_LOAD:2
Recv: STATUS:REBOOTING
      PROFILE:Noisy VCR

Send: SESSION_START
Recv: SESSION_STATUS:RUNNING
```

**Available Profiles**:

| ID  | Profile     | Description                                  |
| --- | ----------- | -------------------------------------------- |
| 1   | Regular VCR | Non-mirrored, no jitter                      |
| 2   | Noisy VCR   | Mirrored with 23.5% jitter                   |
| 3   | Hybrid VCR  | Non-mirrored with 23.5% jitter               |
| 4   | Custom VCR  | Variable amplitude & frequency randomization |
| 5   | Gentle      | Lower amplitude, sequential pattern (v2)     |
| 6   | Quick Test  | 5-minute session for testing (v2)            |

## Common Build Commands

```bash
# Build
pio run

# Upload firmware
pio run -t upload

# Upload filesystem (settings.json)
pio run -t uploadfs

# Serial monitor
pio device monitor

# Clean build
pio run -t clean

# Run unit tests
pio test -e native
```

## Next Steps

- [System Concepts](System-Concepts) - Understand vCR therapy and bilateral sync
- [Architecture](Architecture) - Deep dive into firmware design
- [BLE Protocol](BLE-Protocol) - Complete command reference
- [Boot Sequence](Boot-Sequence) - LED indicators and troubleshooting

## Troubleshooting

### Build Fails

- Ensure PlatformIO is installed: `pio --version`
- Check USB connection to device
- Try `pio run -t clean` then rebuild

### Upload Fails

- Check USB port selection in PlatformIO
- Verify device is in bootloader mode (double-press reset button)

### Devices Won't Connect

- Power on both devices within 2 seconds of each other
- Keep devices within 1 meter during boot
- Check battery voltage (> 3.4V required)
- Verify `settings.json` has correct roles

### Motors Don't Vibrate

- Enter calibration mode and test individually
- Check I2C wiring to TCA9548A and DRV2605 boards
- Verify motors are connected to correct DRV2605 outputs

See [Boot Sequence](Boot-Sequence) for detailed troubleshooting guide.
