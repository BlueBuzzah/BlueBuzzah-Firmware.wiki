# Quick Start Guide

Get the BlueBuzzah firmware running on your hardware in minutes.

## Prerequisites

### Hardware

**v2 (BlueBuzzah)**:

- 2x Adafruit Feather nRF52840 Express boards
- 2x TCA9548A I2C multiplexer breakouts
- 8x DRV2605 haptic driver breakouts (4 per glove)
- 8x LRA motors (4 per glove)
- 2x LiPo batteries (3.7V, 500mAh+ recommended)
- Wiring and connectors

**v3**:

- 2x v3 boards (ESP32-S3-WROOM-1U-N8R8; TCA9548A and 5x DRV2605 on board)
- 10x LRA motors (5 per glove: index, middle, ring, pinky, thumb)
- 2x LiPo batteries (3.7V). Motors run from the battery, not USB, so a USB-only bench boot can't drive them

> [!NOTE]
> The v3 motor JST ports are silk-labeled in finger order: firmware finger N plugs into the port labeled N+1 (index = 1, thumb = 5).

### Software

- [PlatformIO](https://platformio.org/) (VSCode extension or CLI)
- Git
- Serial terminal (built into PlatformIO)

## 1. Clone the Repository

```bash
git clone https://github.com/BlueBuzzah/BlueBuzzah-Firmware.git
cd BlueBuzzah-Firmware
```

## 2. Build the Firmware

```bash
# v2: Feather nRF52840
pio run -e adafruit_feather_nrf52840

# v3 (ESP32-S3-WROOM-1U-N8R8)
pio run -e pentabuzzer_esp32s3

# Expected output: SUCCESS
```

Always pass `-e`: `platformio.ini` has no default environment, so a bare `pio run` builds every environment, including the native test ones.

## 3. Upload Firmware

Connect each device via USB and upload:

```bash
# Upload firmware (use the env for your board)
pio run -e adafruit_feather_nrf52840 -t upload
pio run -e pentabuzzer_esp32s3 -t upload

# Monitor serial output (115200 baud)
pio device monitor
```

Repeat for both devices.

> [!TIP]
> `python deploy.py` does steps 2–4 in one go: it detects connected boards (v2 or v3), builds and uploads the matching environment, and assigns PRIMARY/SECONDARY over serial. End users can use the BlueBuzzah Updater desktop app instead, which flashes release firmware, sets the role, and configures the session profile.

## 4. Configure Device Roles

A device with no stored role does not start. It blinks orange slowly and prints `DEVICE NOT CONFIGURED` on serial until it receives a role. In the serial monitor, send `SET_ROLE:PRIMARY` to the first glove:

```
SET_ROLE:PRIMARY
```

and `SET_ROLE:SECONDARY` to the second:

```
SET_ROLE:SECONDARY
```

The device replies `[CONFIG] Role set to PRIMARY - restarting...` and reboots. The role is stored in `/settings.bin` on the device's internal flash.

- `GET_ROLE` prints the current role; `FACTORY_RESET` deletes the stored settings and reboots into the unconfigured state.
- v2 only: holding the USER button (pin 7) during boot forces SECONDARY for that boot, regardless of the stored role.

## 5. Verify Boot Sequence

Power on both devices (order and timing don't matter; PRIMARY advertises and SECONDARY scans until they connect). Watch for LED indicators:

| Step | LED Pattern        | Meaning                                              |
| ---- | ------------------ | ---------------------------------------------------- |
| 1    | Blue fast blink    | Starting up                                          |
| 2    | Cyan fast blink    | Hardware initialized, BLE starting                   |
| 3    | Blue breathe       | IDLE: advertising (PRIMARY) or scanning (SECONDARY)  |
| 4    | Solid green        | READY: gloves connected                              |
| 5    | Green pulse        | RUNNING: a session auto-started after 30s with no phone |

> [!WARNING]
> There is no connection timeout. If the gloves stay on blue breathe, they haven't found each other; they keep trying indefinitely. A red slow blink means BLE initialization failed, or the glove has a boot hardware fault (`ERROR`, no motor driver or no motor task) and refuses sessions until rebooted. See [Boot Sequence](Boot-Sequence) for troubleshooting.

## 6. Test BLE Connection

Use a BLE terminal app (e.g., nRF Connect) to connect to "BlueBuzzah" (the PRIMARY). End every command with the EOT byte `0x04`; the firmware doesn't process a command until it receives EOT. The same commands can also be typed into the serial monitor, one per line.

```
Send: INFO
Recv: CMD:INFO
      ROLE:PRIMARY
      NAME:BlueBuzzah
      FW:<version>
      HW:v2
      MOTORS:4
      PROFILE:1:regular_vcr
      BATP:3.92
      BATLP:NORMAL
      SECONDARY:1
      BATS:3.88
      BATLS:NORMAL
      STATUS:IDLE
```

v3 reports `HW:v3` and `MOTORS:5`. `BATS` is `0.00` (and `SECONDARY` is `0`) when no SECONDARY is connected.

If the gloves were solid green for 30s before the phone connected, a session has already auto-started (`STATUS:RUNNING`). Send `SESSION_STOP` before steps 7 and 8; calibration and profile loading are refused during a session.

## 7. Test Motors (Calibration Mode)

Enter calibration mode to test individual motors:

```
Send: CALIBRATE_START
Recv: CMD:CALIBRATE_START
      MODE:CALIBRATION

Send: CALIBRATE_BUZZ:0:80:500
Recv: CMD:CALIBRATE_BUZZ
      FINGER:0
      INTENSITY:80
      DURATION:500
```

| Finger Index (v2) | Finger Index (v3) | Device    | Finger                            |
| ----------------- | ----------------- | --------- | --------------------------------- |
| 0-3               | 0-4               | PRIMARY   | Index, Middle, Ring, Pinky (Thumb) |
| 4-7               | 5-9               | SECONDARY | Index, Middle, Ring, Pinky (Thumb) |

Intensity is 0-100, duration 50-2000ms.

Exit calibration:

```
Send: CALIBRATE_STOP
Recv: CMD:CALIBRATE_STOP
      MODE:NORMAL
```

## 8. Start a Session

```
Send: PROFILE_LOAD:2
Recv: CMD:PROFILE_LOAD
      STATUS:REBOOTING
      PROFILE:noisy_vcr
```

The PRIMARY saves the profile and reboots, so the BLE connection drops. Reconnect, then:

```
Send: SESSION_START
Recv: CMD:SESSION_START
      SESSION_STATUS:RUNNING
      ELAPSED:0
      TOTAL:7200
      SESSION_ID:184467
```

`SESSION_START` is refused with `ERROR:Secondary not connected` until the SECONDARY is linked. Right after the gloves connect, it may return `ERROR:Sync not ready` while clock sync converges (well under a second normally). Retry.

**Available Profiles**:

| ID  | Profile     | Description                                  |
| --- | ----------- | -------------------------------------------- |
| 1   | Regular VCR | Non-mirrored, no jitter                      |
| 2   | Noisy VCR   | Mirrored with 23.5% jitter                   |
| 3   | Hybrid VCR  | Non-mirrored with 23.5% jitter               |
| 4   | Custom VCR  | Starts as Regular VCR; the only editable profile |
| 5   | Gentle      | Lower amplitude, sequential pattern          |
| 6   | Quick Test  | 5-minute session for testing                 |

## Common Build Commands

```bash
# Build (env: adafruit_feather_nrf52840 for v2, pentabuzzer_esp32s3 for v3)
pio run -e <env>

# Upload firmware
pio run -e <env> -t upload

# Build, upload, and assign roles interactively
python deploy.py

# Serial monitor
pio device monitor

# Clean build
pio run -e <env> -t clean

# Run unit tests (4-motor / 5-motor configuration)
pio test -e native
pio test -e native_penta
```

## Next Steps

- [System Concepts](System-Concepts) - Understand vCR stimulation and bilateral sync
- [Architecture](Architecture) - Deep dive into firmware design
- [BLE Protocol](BLE-Protocol) - Complete command reference
- [Boot Sequence](Boot-Sequence) - LED indicators and troubleshooting

## Troubleshooting

### Build Fails

- Ensure PlatformIO is installed: `pio --version`
- Check USB connection to device
- Try `pio run -e <env> -t clean` then rebuild

### Upload Fails

- Check USB port selection in PlatformIO
- v2: put the Feather in bootloader mode (double-press the reset button)

### Devices Won't Connect

- Keep devices within 1 meter during boot
- Check battery voltage (below 3.8V is low: the LED turns orange and `SESSION_START` is refused)
- Verify one glove is PRIMARY and the other SECONDARY: send `GET_ROLE` over serial, or check the boot log line `[ROLE] Device configured as:`
- v2: make sure the USER button isn't held at boot (it forces SECONDARY)

### Motors Don't Vibrate

- Enter calibration mode and test individually
- Send `MOTOR_DIAG` (buzz every channel) or `MOTOR_PRESENT` (open-load probe of every port) over serial
- Check I2C wiring to TCA9548A and DRV2605 boards
- Verify motors are connected to correct DRV2605 outputs (v3: port labeled N+1 for finger N)
- v3: run from a charged battery; motors can't run on USB power alone

See [Boot Sequence](Boot-Sequence) for detailed troubleshooting guide.
