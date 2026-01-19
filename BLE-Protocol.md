# BLE Protocol

Complete BLE command reference for BlueBuzzah v2.0.0.

**Implementation**: `MenuController` (`src/menu_controller.cpp`)

## Connection

### Nordic UART Service (NUS)

| UUID Type        | UUID                                   |
| ---------------- | -------------------------------------- |
| Service          | `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` |
| TX (App → Glove) | `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` |
| RX (Glove → App) | `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` |

### Connection Model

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
    Smartphone --"BLE UART"--> PRIMARY --"BLE UART"--> SECONDARY
```

> [!NOTE]
> Connect **only to PRIMARY** (device named "BlueBuzzah"). PRIMARY automatically communicates with SECONDARY.

## Message Format

### Commands

```
COMMAND_NAME:ARG1:ARG2:...\x04
```

- Arguments separated by `:` (colon)
- Commands end with `\x04` (EOT character)

### Responses

```
KEY1:VALUE1\nKEY2:VALUE2\n\x04
```

- KEY:VALUE pairs separated by `\n` (newline)
- All responses end with `\x04` (EOT character)
- Errors: First line is `ERROR:description`

### Example

```
Send: BATTERY\x04
Recv: BATP:3.72\nBATS:3.68\n\x04
```

## Command Summary

| Category             | Commands                                                                   | Count  |
| -------------------- | -------------------------------------------------------------------------- | ------ |
| Device Information   | INFO, BATTERY, PING                                                        | 3      |
| Therapy Profiles     | PROFILE_LIST, PROFILE_LOAD, PROFILE_GET, PROFILE_CUSTOM                    | 4      |
| Session Control      | SESSION_START, SESSION_PAUSE, SESSION_RESUME, SESSION_STOP, SESSION_STATUS | 5      |
| Parameter Adjustment | PARAM_SET                                                                  | 1      |
| Calibration          | CALIBRATE_START, CALIBRATE_BUZZ, CALIBRATE_STOP                            | 3      |
| System               | HELP, RESTART                                                              | 2      |
| **Total**            |                                                                            | **18** |

## Device Information Commands

### INFO

Get comprehensive device information.

**Request:** `INFO\x04`

**Response:**

```
ROLE:PRIMARY\nNAME:BlueBuzzah\nFW:2.0.0\nBATP:3.72\nBATS:3.68\nSTATUS:IDLE\n\x04
```

| Field  | Description                          |
| ------ | ------------------------------------ |
| ROLE   | PRIMARY or SECONDARY                 |
| NAME   | BLE device name                      |
| FW     | Firmware version                     |
| BATP   | PRIMARY battery voltage              |
| BATS   | SECONDARY battery voltage (or "N/A") |
| STATUS | IDLE, RUNNING, or PAUSED             |

### BATTERY

Get battery voltage for both gloves.

**Request:** `BATTERY\x04`

**Response:**

```
BATP:3.72\nBATS:3.68\n\x04
```

**Battery Thresholds:**

| Status   | Voltage  | LED                   |
| -------- | -------- | --------------------- |
| Good     | >3.4V    | Green                 |
| Low      | <3.4V    | Orange                |
| Critical | <3.3V    | Red (therapy blocked) |

### PING

Connection test for latency measurement.

**Request:** `PING\x04`

**Response:**

```
PONG:\n\x04
```

## Therapy Profile Commands

### PROFILE_LIST

List available therapy profiles.

**Request:** `PROFILE_LIST\x04`

**Response:**

```
PROFILE:1:Regular VCR\nPROFILE:2:Noisy VCR\nPROFILE:3:Hybrid VCR\n\x04
```

### PROFILE_LOAD

Load therapy profile by ID.

**Request:** `PROFILE_LOAD:2\x04`

**Profiles:**

| ID  | Profile     | Description                                      |
| --- | ----------- | ------------------------------------------------ |
| 1   | Regular VCR | Non-mirrored, no jitter                          |
| 2   | Noisy VCR   | Mirrored with 23.5% jitter                       |
| 3   | Hybrid VCR  | Non-mirrored with 23.5% jitter                   |
| 4   | Custom VCR  | Variable amplitude & frequency randomization     |
| 5   | Gentle      | Lower amplitude, sequential pattern (v2)         |
| 6   | Quick Test  | 5-minute session for testing (v2)                |

**Response (Success):**

```
STATUS:REBOOTING\nPROFILE:Noisy VCR\n\x04
```

**Response (Error):**

```
ERROR:Invalid profile ID\n\x04
```

> [!WARNING]
> Cannot load profiles during active session. Send `SESSION_STOP` first.

### PROFILE_GET

Get current profile settings.

**Request:** `PROFILE_GET\x04`

**Response:**

```
TYPE:LRA\nFREQ:250\nON:0.100\nOFF:0.067\nSESSION:120\nAMPMIN:50\nAMPMAX:100\nPATTERN:RNDP\nMIRROR:1\nJITTER:23.5\n\x04
```

### PROFILE_CUSTOM

Set custom therapy parameters.

**Request:** `PROFILE_CUSTOM:ON:0.150:OFF:0.080:FREQ:210:JITTER:10\x04`

**Response:**

```
STATUS:CUSTOM_LOADED\n\x04
```

Only include parameters you want to change. Omitted parameters use current values.

## Session Control Commands

### SESSION_START

Start therapy session.

**Request:** `SESSION_START\x04`

**Response (Success):**

```
SESSION_STATUS:RUNNING\n\x04
```

**Prerequisites:**

- SECONDARY must be connected
- Both batteries >3.3V
- No session already running

### SESSION_PAUSE

Pause active session.

**Request:** `SESSION_PAUSE\x04`

**Response:**

```
SESSION_STATUS:PAUSED\n\x04
```

**Effect:** Motors stop immediately, timer frozen, LED flashes yellow.

### SESSION_RESUME

Resume paused session.

**Request:** `SESSION_RESUME\x04`

**Response:**

```
SESSION_STATUS:RUNNING\n\x04
```

### SESSION_STOP

Stop active session.

**Request:** `SESSION_STOP\x04`

**Response:**

```
SESSION_STATUS:IDLE\n\x04
```

**Effect:** Therapy stops, motors off, session cleared, allows profile changes.

### SESSION_STATUS

Get current session status and progress.

**Request:** `SESSION_STATUS\x04`

**Response (RUNNING):**

```
SESSION_STATUS:RUNNING\nELAPSED:300\nTOTAL:7200\nPROGRESS:4\n\x04
```

| Field          | Description                           |
| -------------- | ------------------------------------- |
| SESSION_STATUS | IDLE, RUNNING, or PAUSED              |
| ELAPSED        | Seconds elapsed (excludes pause time) |
| TOTAL          | Total session duration in seconds     |
| PROGRESS       | Percentage (0-100)                    |

> [!TIP]
> Poll every 1-5 seconds for UI progress updates.

## Parameter Commands

### PARAM_SET

Set individual therapy parameter.

**Request:** `PARAM_SET:ON:0.150\x04`

**Response:**

```
PARAM:ON\nVALUE:0.150\n\x04
```

Use `PROFILE_CUSTOM` for multiple parameters, `PARAM_SET` for single changes.

## Calibration Commands

### CALIBRATE_START

Enter calibration mode.

**Request:** `CALIBRATE_START\x04`

**Response:**

```
MODE:CALIBRATION\n\x04
```

### CALIBRATE_BUZZ

Test individual finger motor.

**Request:** `CALIBRATE_BUZZ:0:80:500\x04`

**Parameters:**

| Parameter | Range   | Description                  |
| --------- | ------- | ---------------------------- |
| Finger    | 0-7     | 0-3: PRIMARY, 4-7: SECONDARY |
| Intensity | 0-100   | Percentage                   |
| Duration  | 50-2000 | Milliseconds                 |

**Finger Mapping:**

| Index | Device    | Finger |
| ----- | --------- | ------ |
| 0     | PRIMARY   | Index  |
| 1     | PRIMARY   | Middle |
| 2     | PRIMARY   | Ring   |
| 3     | PRIMARY   | Pinky  |
| 4     | SECONDARY | Index  |
| 5     | SECONDARY | Middle |
| 6     | SECONDARY | Ring   |
| 7     | SECONDARY | Pinky  |

**Response:**

```
FINGER:0\nINTENSITY:80\nDURATION:500\n\x04
```

PRIMARY automatically relays commands for fingers 4-7 to SECONDARY.

### CALIBRATE_STOP

Exit calibration mode.

**Request:** `CALIBRATE_STOP\x04`

**Response:**

```
MODE:NORMAL\n\x04
```

## System Commands

### HELP

List available commands.

**Request:** `HELP\x04`

**Response:**

```
COMMAND:INFO\nCOMMAND:BATTERY\n...\nCOMMAND:HELP\n\x04
```

### RESTART

Reboot glove to menu mode.

**Request:** `RESTART\x04`

**Response:**

```
STATUS:REBOOTING\n\x04
```

> [!NOTE]
> BLE connection will drop after this command.

## Parameter Reference

### Therapy Parameters

| Shorthand | Description     | Range       | Unit    |
| --------- | --------------- | ----------- | ------- |
| TYPE      | Actuator type   | LRA, ERM    | -       |
| FREQ      | Frequency       | 50-300      | Hz      |
| ON        | Time ON         | 0.010-1.000 | seconds |
| OFF       | Time OFF        | 0.010-1.000 | seconds |
| SESSION   | Duration        | 1-240       | minutes |
| AMPMIN    | Min amplitude   | 0-100       | %       |
| AMPMAX    | Max amplitude   | 0-100       | %       |
| PATTERN   | Pattern type    | RNDP, SEQ   | -       |
| MIRROR    | Mirror patterns | 0, 1        | boolean |
| JITTER    | Timing jitter   | 0-100       | %       |

## Command Timing

| Command        | Response Time | Notes                      |
| -------------- | ------------- | -------------------------- |
| PING           | <50ms         | Instant                    |
| INFO           | 100-1100ms    | Includes SECONDARY query   |
| BATTERY        | 100-1100ms    | Queries both gloves        |
| PROFILE_LIST   | <50ms         | Cached                     |
| PROFILE_LOAD   | 50-250ms      | Includes SECONDARY sync    |
| SESSION_START  | 100-500ms     | Battery checks + handshake |
| CALIBRATE_BUZZ | 50-2050ms     | Depends on duration        |

> [!TIP]
> Wait 100ms between commands. Maximum rate: 10 commands/second.

## Error Codes

| Error                        | Cause                         | Resolution           |
| ---------------------------- | ----------------------------- | -------------------- |
| Unknown command              | Invalid command name          | Check HELP           |
| Invalid profile ID           | Profile ID not 1-3            | Use PROFILE_LIST     |
| SECONDARY not connected      | No SECONDARY paired           | Connect SECONDARY    |
| Battery too low              | Voltage <3.3V                 | Charge gloves        |
| No active session            | Session not running           | Start session first  |
| Cannot modify during session | Profile change during therapy | Stop session first   |
| Invalid parameter name       | Unknown parameter             | Check PROFILE_GET    |
| Value out of range           | Invalid value                 | See parameter ranges |
| Not in calibration mode      | Calibration not active        | Send CALIBRATE_START |

## Internal Messages

During therapy, internal messages may appear in BLE stream. Filter by prefix:

| Prefix          | Description         | Action |
| --------------- | ------------------- | ------ |
| `SYNC:`         | Sync commands       | Ignore |
| `BUZZ:`         | Motor activation    | Ignore |
| `PARAM_UPDATE:` | Parameter broadcast | Ignore |
| `SEED:`         | Random seed         | Ignore |
| `GET_BATTERY`   | Battery query       | Ignore |

**Filtering Rule:** If message lacks `\x04` terminator, ignore it.

## Related Documentation

- [Architecture](Architecture) - System design
- [Synchronization Protocol](Synchronization-Protocol) - BUZZ and SYNC commands
- [System Concepts](System-Concepts) - vCR therapy overview
- [Quick Start](Quick-Start) - First-time setup
