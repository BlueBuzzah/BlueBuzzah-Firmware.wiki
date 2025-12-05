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

```
[Smartphone] ──BLE UART──► [PRIMARY] ──BLE UART──► [SECONDARY]
```

**Important**: Connect **only to PRIMARY** (device named "BlueBuzzah"). PRIMARY automatically communicates with SECONDARY.

---

## Message Format

### Commands

```
COMMAND_NAME:ARG1:ARG2:...\x04
```

- Arguments separated by `:` (colon)
- Commands end with `\x04` (EOT character)

### Responses

```
KEY1:VALUE1\n
KEY2:VALUE2\n
\x04
```

- KEY:VALUE pairs, one per line
- All responses end with `\x04`
- Errors: First line is `ERROR:description`

### Example

```
Send: BATTERY\x04
Recv: BATP:3.72\nBATS:3.68\n\x04
```

---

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

---

## Device Information Commands

### INFO

Get comprehensive device information.

**Request:** `INFO\x04`

**Response:**

```
ROLE:PRIMARY
NAME:BlueBuzzah
FW:2.0.0
BATP:3.72
BATS:3.68
STATUS:IDLE
\x04
```

| Field  | Description                          |
| ------ | ------------------------------------ |
| ROLE   | PRIMARY or SECONDARY                 |
| NAME   | BLE device name                      |
| FW     | Firmware version                     |
| BATP   | PRIMARY battery voltage              |
| BATS   | SECONDARY battery voltage (or "N/A") |
| STATUS | IDLE, RUNNING, or PAUSED             |

---

### BATTERY

Get battery voltage for both gloves.

**Request:** `BATTERY\x04`

**Response:**

```
BATP:3.72
BATS:3.68
\x04
```

**Battery Thresholds:**

| Status   | Voltage  | LED                   |
| -------- | -------- | --------------------- |
| Good     | >3.6V    | Green                 |
| Low      | 3.3-3.6V | Orange                |
| Critical | <3.3V    | Red (therapy blocked) |

---

### PING

Connection test for latency measurement.

**Request:** `PING\x04`

**Response:**

```
PONG
\x04
```

---

## Therapy Profile Commands

### PROFILE_LIST

List available therapy profiles.

**Request:** `PROFILE_LIST\x04`

**Response:**

```
PROFILE:1:Regular VCR
PROFILE:2:Noisy VCR
PROFILE:3:Hybrid VCR
\x04
```

---

### PROFILE_LOAD

Load therapy profile by ID.

**Request:** `PROFILE_LOAD:2\x04`

**Profiles:**

| ID  | Profile     | Description                               |
| --- | ----------- | ----------------------------------------- |
| 1   | Regular VCR | 100ms ON, 67ms OFF, no jitter             |
| 2   | Noisy VCR   | 23.5% jitter, mirrored patterns (DEFAULT) |
| 3   | Hybrid VCR  | Mixed frequency                           |

**Response (Success):**

```
STATUS:LOADED
PROFILE:Noisy VCR
\x04
```

**Response (Error):**

```
ERROR:Invalid profile ID
\x04
```

**Restriction:** Cannot load during active session. Send `SESSION_STOP` first.

---

### PROFILE_GET

Get current profile settings.

**Request:** `PROFILE_GET\x04`

**Response:**

```
TYPE:LRA
FREQ:250
ON:0.100
OFF:0.067
SESSION:120
AMPMIN:50
AMPMAX:100
PATTERN:RNDP
MIRROR:True
JITTER:23.5
\x04
```

---

### PROFILE_CUSTOM

Set custom therapy parameters.

**Request:** `PROFILE_CUSTOM:ON:0.150:OFF:0.080:FREQ:210:JITTER:10\x04`

**Response:**

```
STATUS:CUSTOM_LOADED
ON:0.150
OFF:0.080
FREQ:210
JITTER:10
\x04
```

Only include parameters you want to change. Omitted parameters use current values.

---

## Session Control Commands

### SESSION_START

Start therapy session.

**Request:** `SESSION_START\x04`

**Response (Success):**

```
SESSION_STATUS:RUNNING
\x04
```

**Prerequisites:**

- SECONDARY must be connected
- Both batteries >3.3V
- No session already running

---

### SESSION_PAUSE

Pause active session.

**Request:** `SESSION_PAUSE\x04`

**Response:**

```
SESSION_STATUS:PAUSED
\x04
```

**Effect:** Motors stop immediately, timer frozen, LED flashes yellow.

---

### SESSION_RESUME

Resume paused session.

**Request:** `SESSION_RESUME\x04`

**Response:**

```
SESSION_STATUS:RUNNING
\x04
```

---

### SESSION_STOP

Stop active session.

**Request:** `SESSION_STOP\x04`

**Response:**

```
SESSION_STATUS:IDLE
\x04
```

**Effect:** Therapy stops, motors off, session cleared, allows profile changes.

---

### SESSION_STATUS

Get current session status and progress.

**Request:** `SESSION_STATUS\x04`

**Response (RUNNING):**

```
SESSION_STATUS:RUNNING
ELAPSED:300
TOTAL:7200
PROGRESS:4
\x04
```

| Field          | Description                           |
| -------------- | ------------------------------------- |
| SESSION_STATUS | IDLE, RUNNING, or PAUSED              |
| ELAPSED        | Seconds elapsed (excludes pause time) |
| TOTAL          | Total session duration in seconds     |
| PROGRESS       | Percentage (0-100)                    |

**Polling:** Every 1-5 seconds for UI progress updates.

---

## Parameter Commands

### PARAM_SET

Set individual therapy parameter.

**Request:** `PARAM_SET:ON:0.150\x04`

**Response:**

```
PARAM:ON
VALUE:0.150
\x04
```

Use `PROFILE_CUSTOM` for multiple parameters, `PARAM_SET` for single changes.

---

## Calibration Commands

### CALIBRATE_START

Enter calibration mode.

**Request:** `CALIBRATE_START\x04`

**Response:**

```
MODE:CALIBRATION
\x04
```

---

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
FINGER:0
INTENSITY:80
DURATION:500
\x04
```

PRIMARY automatically relays commands for fingers 4-7 to SECONDARY.

---

### CALIBRATE_STOP

Exit calibration mode.

**Request:** `CALIBRATE_STOP\x04`

**Response:**

```
MODE:NORMAL
\x04
```

---

## System Commands

### HELP

List available commands.

**Request:** `HELP\x04`

**Response:**

```
COMMAND:INFO
COMMAND:BATTERY
...
COMMAND:HELP
\x04
```

---

### RESTART

Reboot glove to menu mode.

**Request:** `RESTART\x04`

**Response:**

```
STATUS:REBOOTING
\x04
```

**Note:** BLE connection will drop after this command.

---

## Parameter Reference

### Therapy Parameters

| Shorthand | Description     | Range       | Unit    |
| --------- | --------------- | ----------- | ------- |
| TYPE      | Actuator type   | LRA, ERM    | -       |
| FREQ      | Frequency       | 150-300     | Hz      |
| ON        | Time ON         | 0.050-0.500 | seconds |
| OFF       | Time OFF        | 0.020-0.200 | seconds |
| SESSION   | Duration        | 1-180       | minutes |
| AMPMIN    | Min amplitude   | 0-100       | %       |
| AMPMAX    | Max amplitude   | 0-100       | %       |
| PATTERN   | Pattern type    | RNDP, SEQ   | -       |
| MIRROR    | Mirror patterns | 0, 1        | boolean |
| JITTER    | Timing jitter   | 0-50        | %       |

---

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

**Recommended:** Wait 100ms between commands. Maximum rate: 10 commands/second.

---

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

---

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

---

## Legacy Commands

For backward compatibility with BLE terminal apps:

| Old | New Equivalent    |
| --- | ----------------- |
| `g` | `BATTERY`         |
| `v` | `PROFILE_GET`     |
| `1` | `PROFILE_LOAD:1`  |
| `2` | `PROFILE_LOAD:2`  |
| `3` | `PROFILE_LOAD:3`  |
| `c` | `CALIBRATE_START` |
| `r` | `RESTART`         |

---

## Related Pages

- [Architecture](Architecture) - System design
- [Synchronization Protocol](Synchronization-Protocol) - BUZZ and SYNC commands
- [System Concepts](System-Concepts) - vCR therapy overview
- [Quick Start](Quick-Start) - First-time setup

---

_Source: `docs/BLE_PROTOCOL.md`_
