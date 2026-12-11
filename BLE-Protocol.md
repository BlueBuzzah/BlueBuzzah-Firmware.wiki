# BLE Protocol

**This page is the formal source of truth for the BlueBuzzah phone↔firmware BLE protocol.**

Every command syntax, response format, parameter range, and error string below is verified against the firmware implementation (`src/menu_controller.cpp`, `src/ble_manager_nrf52.cpp` / `src/ble_manager_esp32.cpp`, `src/profile_manager.cpp`). Where the implementation has a known defect, it is documented inline rather than papered over — the protocol describes what the firmware *does*, not what it was meant to do.

> [!IMPORTANT]
> **Contract change policy:** any firmware change to a command, response, error string, or parameter range MUST update this page in the same PR — and the BuzzahBuddy app's `MockBluetoothService` must be updated to match byte-for-byte. The mock is the app's de-facto firmware; divergence here is how integration defects happen.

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
> Connect **only to PRIMARY**. Both roles advertise/carry the name `BlueBuzzah` (`BLE_NAME`, `config.h`), but SECONDARY never advertises for phones — it runs as a BLE central and connects to PRIMARY itself. PRIMARY accepts 2 peripheral connections (phone + SECONDARY) and distinguishes them by an `IDENTIFY:SECONDARY` handshake within 1000&nbsp;ms of connect; an unidentified connection defaults to PHONE. A phone app may optionally send `IDENTIFY:PHONE` immediately after connecting to skip the 1000&nbsp;ms wait (handled explicitly, no response sent). An `IDENTIFY:*` message arriving after the connection is already classified is consumed silently — it never produces an `ERROR` reply. One exception: a late `IDENTIFY:SECONDARY` on a link already classified as PHONE, while no SECONDARY is connected, reclassifies that link as the SECONDARY (glove interval restored, sync starts). This recovers a glove whose handshake missed the 1000&nbsp;ms window. The reference app (BuzzahBuddy) sends `IDENTIFY:PHONE` on every connect.

### Link Parameters

| Parameter | Value | Source |
| --- | --- | --- |
| ATT MTU | **200 bytes** (`BLE_MTU`). Only the GATT client can start the exchange: the SECONDARY requests it on connect; a phone must request it (iOS does automatically, Android apps must call `requestMtu`) or the link stays at 23 | `ble_manager_*.cpp` `BLEManager::begin()` / `_onCentralConnect` |
| Connection interval | 7.5–10 ms on the glove link; once a phone is identified the PRIMARY requests **30–50 ms** for it | `config.h` `BLE_INTERVAL_MIN/MAX_MS`, `BLE_PHONE_INTERVAL_MIN/MAX_UNITS` |
| Advertising | continuous; NUS UUID in the primary advertising packet (scan-response fallback if full); device name in scan response; restart on disconnect. 20–152.5 ms while the SECONDARY slot is free, **500 ms** while the SECONDARY is connected (only the phone slot is open) | `ble_manager_*.cpp` `setupAdvertising()` / `updateAdvertisingInterval()` |
| Authentication | **none** — any phone in range may connect and issue commands | (no authentication code in the firmware) |

## Message Format

### Commands (App → Glove)

```
COMMAND_NAME:ARG1:ARG2:...\x04
```

Parsing rules (from `MenuController::parseCommand`):

- **Only `\x04` (EOT) terminates a message over BLE** — the firmware buffers incoming bytes until it sees EOT. `\r` bytes are stripped as received; `\n` is stored verbatim and is **not** a wire-level terminator (a client sending `\n` without `\x04` will hang the command until buffer overflow). Once a complete message is received, the parser additionally treats `\n`/`\r` as end-of-command when tokenizing.
- Command and arguments are split on `:` (colon). Colons cannot appear inside argument values.
- The command token is case-insensitive (uppercased by firmware); **argument values are not**, with these exceptions matched case-insensitively: booleans (`true`/`false` where noted), `TYPE` values (`LRA`/`ERM`), and `PATTERN` values (lowercased on store).
- Limits: command ≤ 31 chars; ≤ 16 arguments of ≤ 63 chars each (longer tokens are truncated, extra arguments ignored); whole message ≤ 255 bytes. Menu commands are copied into a 4-slot queue of 256-byte entries (`MENU_CMD_MAX_LEN`, `main.cpp`) and run from `loop()`. **A longer command is silently discarded** — at the menu queue for 256–511 bytes, at the 512-byte RX buffer (`RX_BUFFER_SIZE`, `config.h`) beyond that — and so is a command that arrives while 4 are still queued. No error is returned; the app-side command will simply time out.

### Responses (Glove → App)

```
CMD:COMMAND_NAME\nKEY1:VALUE1\nKEY2:VALUE2\n\x04
```

- `KEY:VALUE` lines separated by `\n`; a trailing `\x04` terminates the response. Each line ≤ 127 chars.
- **Every reply is queued with two EOT bytes** (`\n\x04\x04`): `MenuController::sendResponse` appends one and the BLE TX queue (`enqueueTx`) appends another, and both are transmitted. A client that splits the stream on EOT should expect an empty frame after each reply and ignore it.
- **Every reply starts with `CMD:<COMMAND_NAME>`**, the uppercased command it answers (including errors, unknown commands, and deferred `INFO`/`BATTERY` replies). With no request IDs this is how a client tells a late reply to an earlier command from the one it is waiting for. Only a message that fails to parse at all gets an `ERROR` with no `CMD` line. Clients should fall back to key matching when it is absent. **The examples below omit the `CMD` line for brevity.**
- Errors: `CMD:<COMMAND_NAME>\nERROR:<description>` followed by `\x04`. See [Error Strings](#error-strings).
- Booleans are emitted as lowercase `true`/`false`. Floats use fixed decimals as specified per command.

> [!NOTE]
> **TX size limit — ~510 bytes, chunked over notifications.** Responses are built in a 512-byte buffer (`RESPONSE_BUFFER_SIZE`, `menu_controller.h`); a line that would overflow it is skipped, so an oversized response arrives with its trailing lines missing rather than being dropped. Responses are queued and sent as one or more BLE notification packets: each notification carries one ATT packet of at most MTU − 3 bytes, so a long response — `HELP` (~400 bytes) is the common case — arrives as **multiple notification packets on the RX characteristic**, and every response does on a link left at the default 23-byte MTU. Clients **MUST concatenate incoming notification payloads and wait for the trailing `\x04` (EOT)** before parsing; treating each notification as a complete response will truncate multi-packet replies.

> [!NOTE]
> **There are no unsolicited firmware→phone messages.** Session completion and secondary-glove loss are only observable by polling — and only `SESSION_STATUS` exposes the full state, including the battery states (see [Session States](#session-states)). Error states are never raised at all. Every response is a direct reply to a phone command.

## Command Summary

| Category             | Commands                                                                   | Count  |
| -------------------- | -------------------------------------------------------------------------- | ------ |
| Device Information   | INFO, BATTERY, PING                                                        | 3      |
| Profiles     | PROFILE_LIST, PROFILE_LOAD, PROFILE_GET, PROFILE_CUSTOM                    | 4      |
| Session Control      | SESSION_START, SESSION_PAUSE, SESSION_RESUME, SESSION_STOP, SESSION_STATUS | 5      |
| Parameter Adjustment | PARAM_SET                                                                  | 1      |
| Calibration          | CALIBRATE_START, CALIBRATE_BUZZ, CALIBRATE_STOP                            | 3      |
| System               | HELP, RESTART, THERAPY_LED_OFF, DEBUG                                      | 4      |
| Debug (bare, no response) | TEST, STOP                                                            | 2      |
| **Total**            |                                                                            | **22** |

See [Known Defects](#known-defects) for the remaining open issues (two touch responses: the double EOT on every reply, and the never-entered connecting state).

## Command Reference

### INFO

Device identity, battery, and coarse status. No arguments.

```
Send: INFO\x04
Recv: ROLE:PRIMARY\nNAME:BlueBuzzah\nFW:<version>\nHW:v2\nMOTORS:4\nPROFILE:1:regular_vcr\nBATP:4.02\nBATLP:NORMAL\nSECONDARY:1\nBATS:3.85\nBATLS:LOW\nSTATUS:IDLE\n\x04
```

On v3 the motor check keys follow `MOTORS`:

```
Recv: ROLE:PRIMARY\nNAME:BlueBuzzah\nFW:<version>\nHW:v3\nMOTORS:5\nMOTP:OK,OK,OK,OK,OPEN\nMOTS:OK,OK,OK,OK,OPEN\nPROFILE:1:regular_vcr\n...\x04
```

- `HW:<gen>` — hardware generation (`HW_VERSION_STRING`, `board_config.h`): `v2` (Feather nRF52840) or `v3` (ESP32-S3-WROOM-1U-N8R8). This is the authoritative board identifier for apps — use it (not `MOTORS`) to distinguish hardware generations. The same generation is also broadcast pre-connect in the advertisement's manufacturer data: company ID `0xFFFF` (little-endian) + `'B'` + version byte (`0x02`/`0x03`), see `BLE_MFG_DATA_INIT` in `config.h`.
- `MOTORS:<n>` — actuator count for this board (`MAX_ACTUATORS`, `board_config.h`): `4` on v2, `5` on v3. Note this is the board's *capacity*, not the number of motors physically connected.
- `MOTP:<tokens>` — v3 only: the PRIMARY's boot motor check, one token per finger in finger order (index, middle, ring, pinky, thumb), comma-separated, e.g. `MOTP:OK,OK,OK,OK,OPEN`. `OK` = motor present; `OPEN` = no motor seen on the port (the supply didn't dip while the port was driven); `NODRIVER` = the port's DRV2605 never initialized; `UNKNOWN` = not checked, the I2C bus was busy, a register read failed, or the whole check discarded because the supply dipped. It's a warning, never a fault: the supply dip is an indirect sign of a motor. A finger is a problem when it's one of index to pinky reading `OPEN` or `NODRIVER`, or the thumb reading `NODRIVER`; the glove's boot warning and the app use that rule. An empty thumb port (`OPEN`) on a 4-tactor glove is normal, and `UNKNOWN` never warns. The boot check's thumb token decides whether session patterns include the thumb (see [`FINGERS`](#parameters)). A serial `MOTOR_PRESENT` re-runs the check and updates `MOTP`, but doesn't change session patterns.
- `MOTS:<tokens>` — v3 only: the SECONDARY's boot motor check, same format and problem rule, as it last reported it with the internal `MOTOR_STATUS` message (see [Synchronization Protocol](Synchronization-Protocol#other-internal-messages)). Omitted when no SECONDARY is linked or it hasn't reported since connecting. v2 sends neither key; firmware before these keys sends neither.
- `PROFILE:<id>:<name>` — the currently loaded profile's 1-based ID and name (`ProfileManager::getCurrentProfileId()`/`getCurrentProfileName()`), e.g. `PROFILE:1:regular_vcr`. Only emitted when the profile manager is available (effectively always).
- `HW`, `MOTORS`, `MOTP` and `MOTS` (when sent), and `PROFILE` immediately follow `FW` (in that order) and precede the battery keys, on every response path (including the deferred-SECONDARY-query path below).
- `BATP`/`BATS`: PRIMARY/SECONDARY battery voltage, `%.2f`. When SECONDARY is connected, the firmware defers the response while it queries SECONDARY (internal `GET_BATTERY`, 1000 ms timeout); the SECONDARY answers with its last reading taken between pulses (up to 60&nbsp;s old, `0.00` before its first). On timeout or no SECONDARY, `BATS` is `0.00`. Any parsed command that arrives while the query is pending cancels it: the deferred INFO/BATTERY never gets a reply, and a second INFO/BATTERY starts a fresh query. `0.00` is the in-band "no reading" sentinel for both keys (`BATP:0.00` means the local measurement failed, not a dead pack — a real LiPo never reads 0 V); apps must treat `≤ 0` as "unknown".
- `BATLP`/`BATLS`: PRIMARY/SECONDARY battery level, `NORMAL`, `LOW` or `CRITICAL`, each right after its voltage. This is the level the LED and the `SESSION_START` battery check use: low takes two readings in a row below 3.8&nbsp;V (`BATTERY_LOW_VOLTAGE`) and clears only at 3.9&nbsp;V, so a glove can read above 3.8&nbsp;V and still be `LOW`. Apps should show low from these keys, not from the voltage. Omitted when the matching voltage is `0.00`. `BATLS` is the level the SECONDARY last pushed (`NORMAL` until its first push after connecting). Firmware before these keys sends voltages only.
- `SECONDARY:<0|1>` — whether the SECONDARY is linked to the PRIMARY right now (`1`) or not (`0`), read before the battery query, so it's right even when `BATS` is `0.00` from a timeout. Right after `BATP`/`BATLP`, on every response path. `SESSION_START` is refused while it's `0`. Firmware before this key sends nothing; apps can only guess the link from `BATS`.
- `STATUS` is a **collapsed 4-value approximation**: `IDLE`/`RUNNING`/`PAUSED`/`READY` only. Error/battery/connection states are invisible here — poll `SESSION_STATUS` for the true state.
- Errors: none (always succeeds).

### BATTERY

Battery voltages and levels only (`BATLP`/`BATLS` as in INFO). Same deferred-SECONDARY behavior as INFO; no `SECONDARY` or `STATUS` field.

```
Send: BATTERY\x04
Recv: BATP:4.02\nBATLP:NORMAL\nBATS:3.85\nBATLS:LOW\n\x04
```

### PING

Connectivity check. No arguments.

```
Send: PING\x04
Recv: PONG:\n\x04
```

- `PING` is also an internal PRIMARY↔SECONDARY sync message, and the internal-message prefix filter still runs before command dispatch on that channel — but a connection identified as PHONE (see [Connection Model](#connection-model)) always bypasses the filter, so a phone-originated `PING\x04` reaches `handlePing()` and gets a response. Suitable for connectivity/health checks.
- `PONG` is emitted with an empty value (`PONG:` with nothing after the colon, per the `KEY:VALUE\n` format).
- Errors: none (always succeeds for an identified PHONE connection).

### PROFILE_LIST

Lists built-in profiles. No arguments.

```
Send: PROFILE_LIST\x04
Recv: PROFILE:1:regular_vcr\nPROFILE:2:noisy_vcr\nPROFILE:3:hybrid_vcr\nPROFILE:4:custom_vcr\nPROFILE:5:gentle\nPROFILE:6:quick_test\n\x04
```

- One `PROFILE:<id>:<name>` line per profile, IDs are 1-based. **There are 6 built-in profiles** (see [Built-in Profiles](#built-in-profiles)).
- Errors: `ERROR:Profile manager not available`

### PROFILE_LOAD

Loads a built-in profile by ID, persists it, then **reboots the device**.

```
Send: PROFILE_LOAD:2\x04
Recv: STATUS:REBOOTING\nPROFILE:noisy_vcr\n\x04
```

- After the response the firmware drains its TX queue (≤ 300 ms), disconnects every link, and resets. The app should start reconnecting as soon as it sees `STATUS:REBOOTING` (~3 s until the glove advertises again).
- Rejected while a session is active — `RUNNING`, `PAUSED`, or `LOW_BATTERY` (`isActiveState()`, matching [Session States](#session-states)). The session must be stopped first.
- Errors: `ERROR:Profile ID required` · `ERROR:Profile manager not available` · `ERROR:Session must be stopped before loading a profile` · `ERROR:Invalid profile ID`

### PROFILE_GET

Returns the currently loaded profile's parameters. No arguments.

```
Send: PROFILE_GET\x04
Recv: TYPE:LRA\nFREQ:250\nON:100.0\nOFF:67.0\nSESSION:120\nAMPMIN:100\nAMPMAX:100\nPATTERN:rndp\nMIRROR:0\nJITTER:0.0\nFINGERS:4\n\x04
```

- `ON`/`OFF` are **milliseconds** (`%.1f`), `SESSION` is minutes, `JITTER` is percent (`%.1f`), `MIRROR` is `0`/`1`.
- `FINGERS` is emitted **last**, after `JITTER`. It reports the profile's `numFingers`, not the board's motor count — use `INFO`'s `MOTORS` field for the hardware maximum. Built-in profiles default it to the board's motor count, so it reads `FINGERS:5` on v3. A session uses the smaller of `FINGERS` and the fingers in use: index to pinky, plus the thumb on v3 only when the PRIMARY's boot motor check found it (`MOTP`), so a standard v3 glove with 4 tactors runs 4 fingers.
- Errors: `ERROR:Profile manager not available` · `ERROR:No profile loaded`

### PROFILE_CUSTOM

Applies KEY:VALUE parameter pairs to the **Custom profile** (ID 4) and persists them. Does not reboot.

```
Send: PROFILE_CUSTOM:ON:80:OFF:53\x04
Recv: STATUS:CUSTOM_LOADED\n\x04
```

- **The Custom profile must be loaded first** (`PROFILE_LOAD:4`). Any other active profile is rejected — preset profiles are immutable.
- **`PATTERN`, `TYPE`, and `FREQ` are rejected on Custom.** They are not part of the persisted override, so they cannot be changed. Custom is RNDP-only by design.
- Requires an even number of arguments (≥ 2). **All key names are checked against the locked set before any pair is applied**, so a locked key rejects the whole command with nothing applied (the error echoes the key as sent, not uppercased). An unknown key or a pair that fails its *range* check still aborts mid-batch, leaving earlier pairs applied in RAM but **nothing persisted** — re-read with `PROFILE_GET` to resynchronise after any error.
- On success the whole batch is written to `/custom.bin` once. If that write fails, the response is `ERROR:Parameters applied but could not be saved` — the values are live in RAM but will not survive a reboot or profile switch.
- Valid keys and ranges: see [Parameters](#parameters).
- Errors: `ERROR:Cannot modify parameters during active session` · `ERROR:Invalid parameter format (KEY:VALUE pairs required)` · `ERROR:Profile manager not available` · `ERROR:Custom profile must be loaded before editing parameters` · `ERROR:Parameter <KEY> is not adjustable on the Custom profile` · `ERROR:Invalid parameter: <KEY>` · `ERROR:Parameters applied but could not be saved`

#### Custom profile persistence

Custom's editable parameters live in their own file, `/custom.bin`, separate from `/settings.bin`. They survive both a switch to another profile and back, and a power cycle.

The separation is structural: `settings.bin` holds a single parameter block for the active profile and is rewritten by `PROFILE_LOAD` for **every** profile, so it cannot also hold Custom's values.

- Precedence on load: built-in defaults → `custom.bin` (the override wins). `settings.bin` supplies only the role and profile, never parameters, for every profile.
- The override is re-applied on both `PROFILE_LOAD:4` and the boot path, so a device that reboots with Custom active keeps the user's values.
- Fields are revalidated against the current bounds on load; an out-of-range field falls back to the built-in default rather than rejecting the whole record.
- `FACTORY_RESET` deletes `/custom.bin` as well as `/settings.bin`.

### SESSION_START

Starts a session using the current profile, on both gloves. Refused unless the SECONDARY is connected.

```
Send: SESSION_START\x04
Recv: SESSION_STATUS:RUNNING\nELAPSED:0\nTOTAL:7200\nSESSION_ID:184467\n\x04
```

- `TOTAL` is the session length in seconds from the active profile (correct for Custom); `ELAPSED` is always 0 here.
- `SESSION_ID` identifies this session (see [SESSION_STATUS](#session_status)). Absent on older firmware.
- Errors: `ERROR:Therapy engine not available` · `ERROR:Session already active` · `ERROR:Primary glove error` (the PRIMARY is in `ERROR`: a boot hardware fault, held until reboot) · `ERROR:Secondary glove error` (the linked SECONDARY reported a boot hardware fault) · `ERROR:Secondary not connected` (session is bilateral, so the PRIMARY never starts alone; checked before the battery, and `INFO` shows it as `SECONDARY:0`) · `ERROR:Battery too low` (either glove's battery is low: two readings in a row below 3.8&nbsp;V, `BATTERY_LOW_VOLTAGE`, too low to finish a 2-hour session, and it clears only at 3.9&nbsp;V; the SECONDARY pushes its own level to the PRIMARY after every check; a glove with no reading yet is unknown and doesn't block the start) · `ERROR:Sync not ready` — the SECONDARY is connected but bilateral clock sync hasn't converged (typically < 1 s after the gloves connect). Transient: retry after ~500 ms. Once the SECONDARY has been connected 10 s (`SYNC_START_FALLBACK_MS`) the start is accepted even without sync — the same fallback auto-start uses. Both gloves then stay silent until sync converges, and the session ends with `LAST_REASON:ERROR` if 5 macrocycles in a row are skipped. · `ERROR:Cannot start in current state` — the state machine refused to enter `RUNNING`; session doesn't start.
- Pattern mapping nuance: the engine maps `PATTERN` `rndp`→RNDP, `sequential`→SEQUENTIAL, and `mirrored`→MIRRORED. MIRRORED is a random permutation forced identical on both hands, regardless of the `MIRROR` flag; for the other two patterns `MIRROR` decides whether the hands share a sequence.

### SESSION_PAUSE / SESSION_RESUME / SESSION_STOP

```
Send: SESSION_PAUSE\x04   → Recv: SESSION_STATUS:PAUSED\n\x04
Send: SESSION_RESUME\x04  → Recv: SESSION_STATUS:RUNNING\n\x04
Send: SESSION_STOP\x04    → Recv: SESSION_STATUS:IDLE\n\x04
```

- `SESSION_PAUSE` errors: `ERROR:No active session`
- `SESSION_RESUME` errors: `ERROR:No active session` · `ERROR:Session is not paused`
- `SESSION_STOP` never errors — it is safe to send in any state (also performs an emergency motor stop).
- All three forward the transition to SECONDARY when connected.

### SESSION_STATUS

The **only** command that exposes the true device state.

```
Send: SESSION_STATUS\x04
Recv: SESSION_STATUS:RUNNING\nELAPSED:120\nTOTAL:7200\nPROGRESS:1\nSESSION_ID:184467\nPAUSED:0\n\x04

Send: SESSION_STATUS\x04
Recv: SESSION_STATUS:READY\nELAPSED:0\nTOTAL:0\nPROGRESS:0\nLAST_ID:184467\nLAST_ELAPSED:121\nLAST_PAUSED:0\nLAST_TOTAL:300\nLAST_REASON:POWER_OFF\n\x04
```

- `SESSION_STATUS` is one of the full 11 state names (see [Session States](#session-states)).
- `ELAPSED`/`TOTAL` in seconds, `PROGRESS` 0–100 (integer). All three are `0` when no session exists. They stay live while `PAUSED`, and **`ELAPSED` holds still during a pause**: it counts session time, so paused time doesn't count toward the session length.
- While a session is running or paused, `SESSION_ID` identifies it: a positive integer (31 random bits from the hardware RNG), unique for practical purposes even across reboots. Beside it, `PAUSED` gives the seconds paused so far (a pause in progress included), so a phone joining mid-session can place its start at now − `ELAPSED` − `PAUSED`. A bench `TEST` session has neither key and is never summarized.
- While no session is running, the `LAST_*` keys describe **the most recent session that ended**, so a phone that wasn't watching can record exactly how it ended. They appear on every non-running reply and are absent until the first session ends.
  - `LAST_ID` — that session's `SESSION_ID`. Match on it: the summary persists in flash (`/last_session.bin`) across reboots and stays until the next session ends, so it may describe an older session than the one the phone is tracking.
  - `LAST_ELAPSED` — wall-clock seconds from start to end, pauses included (unlike `ELAPSED`). `LAST_PAUSED` — how many of those seconds were paused. Active time = `LAST_ELAPSED − LAST_PAUSED`.
  - `LAST_TOTAL` — the planned length (`TOTAL`).
  - `LAST_REASON` — `COMPLETED` (ran to `TOTAL`), `STOPPED` (`SESSION_STOP`, a serial stop or profile change, a diagnostic command, or the PRIMARY's stop reaching the SECONDARY), `CONNECTION_LOST` (the glove-to-glove link dropped), `POWER_OFF` (v3 power switch), `BATTERY` (either glove's battery read below 3.3&nbsp;V, `BATTERY_CRITICAL_VOLTAGE`, on two checks in a row, taken between pulses; a below-threshold reading is re-checked 5&nbsp;s later), `ERROR` (the linked SECONDARY reported a boot hardware fault while the session ran, or 5 macrocycles in a row were rejected by the SECONDARY or skipped for lack of clock sync, so neither glove was playing).
  - Not recorded: `TEST` sessions, and a session cut short by losing power without the switch (v2 has no switch; a battery pull or a crash leaves the previous summary in place).
  - Absent on older firmware.
- Errors: none.

### PARAM_SET

Sets a single profile parameter on the **Custom profile** (ID 4) and persists it. No reboot.

```
Send: PARAM_SET:ON:80\x04
Recv: PARAM:ON\nVALUE:80\n\x04
```

- Same gating as `PROFILE_CUSTOM`: Custom must be loaded, and `PATTERN`/`TYPE`/`FREQ` are rejected. A single-parameter edit persists exactly like a one-pair batch, so it cannot report success and then vanish on reboot.
- Parameter name is case-insensitive; echoed back uppercased. Valid keys/ranges: see [Parameters](#parameters).
- Errors: `ERROR:Cannot modify parameters during active session` · `ERROR:Parameter name and value required` · `ERROR:Profile manager not available` · `ERROR:Custom profile must be loaded before editing parameters` · `ERROR:Parameter <KEY> is not adjustable on the Custom profile` · `ERROR:Invalid parameter name or value out of range` · `ERROR:Parameter applied but could not be saved`

### CALIBRATE_START / CALIBRATE_BUZZ / CALIBRATE_STOP

```
Send: CALIBRATE_START\x04              → Recv: MODE:CALIBRATION\n\x04
Send: CALIBRATE_BUZZ:0:80:500\x04      → Recv: FINGER:0\nINTENSITY:80\nDURATION:500\n\x04
Send: CALIBRATE_STOP\x04               → Recv: MODE:NORMAL\n\x04
```

- `CALIBRATE_BUZZ:<finger>:<intensity>:<duration>` — finger range is **board-dependent**: `0..(2*MOTORS-1)` where `MOTORS` is the `INFO`/`MAX_ACTUATORS` value for the connected (PRIMARY) glove — `0-7` on v2 (4 motors/glove), `0-9` on v3 (5 motors/glove). Intensity 0–100, duration 50–2000 ms.
- Firmware finger map (`config.h`): `0`=Index, `1`=Middle, `2`=Ring, `3`=Pinky, `4`=Thumb (Thumb only exists on 5-motor boards). Indices `0..MOTORS-1` are the PRIMARY glove; `MOTORS..2*MOTORS-1` map to the same fingers on the SECONDARY glove (i.e. finger index `MOTORS` = SECONDARY's Index, etc.).
- Fingers `< MOTORS` buzz the local (PRIMARY) glove directly. Fingers `>= MOTORS` are relayed to SECONDARY as an internal `CALIB_BUZZ:<localFinger>:<intensity>:<duration>` message (`localFinger = finger - MOTORS`), which SECONDARY executes the same way. This requires a connected SECONDARY; if none is connected, the command errors instead of silently no-op'ing.
- **Non-blocking**: the buzz is a `millis()`-based one-shot (`MenuController::calibrationBuzz` / `updateCalibrationBuzz`, polled once per `loop()`). The response is sent **immediately**, before the buzz duration elapses — the main loop (including BLE processing and PRIMARY↔SECONDARY sync) is never stalled.
- `CALIBRATE_START` errors: `ERROR:Cannot calibrate during active session`
- `CALIBRATE_BUZZ` errors: `ERROR:Not in calibration mode` · `ERROR:Finger, intensity, and duration required` · `ERROR:Invalid finger index (0-N)` (N = `2*MOTORS-1` for the connected board) · `ERROR:Intensity out of range (0-100)` · `ERROR:Duration out of range (50-2000ms)` · `ERROR:Motor disabled` (local finger whose DRV2605 failed to initialize) · `ERROR:Secondary glove not connected` (finger `>= MOTORS` with no SECONDARY connected). A relayed buzz to a disabled SECONDARY motor is ignored silently.
- `CALIBRATE_STOP` never errors; performs an emergency motor stop, cancels any pending one-shot buzz, and sends internal `CALIB_STOP` so a connected SECONDARY cancels a relayed buzz.

### HELP

Lists command names, one `COMMAND:<name>` line each.

- The response (21 lines with the leading `CMD:HELP`, ~410 bytes) fits under the 511-byte TX cap but exceeds a single BLE notification (MTU − 3 = 197 bytes at the 200-byte MTU) — it arrives as **multiple notification packets**. Clients must reassemble notifications until `\x04` (EOT); see [Responses](#responses-glove--app).
- Errors: none.

### RESTART

Stops any session and reboots the device.

```
Send: RESTART\x04
Recv: STATUS:REBOOTING\n\x04
```

- After the response the firmware drains its TX queue (≤ 300 ms), disconnects, and resets; reconnect as soon as `STATUS:REBOOTING` arrives. Errors: none.

### THERAPY_LED_OFF

Query or set whether the status LED stays off during a session. Persisted to flash; synced to SECONDARY.

```
Send: THERAPY_LED_OFF\x04         → Recv: THERAPY_LED_OFF:false\n\x04       (query)
Send: THERAPY_LED_OFF:true\x04    → Recv: THERAPY_LED_OFF:true\n\x04        (set)
```

- Accepted set values: `true`/`false` (case-insensitive) or literal `1`/`0`.
- A low battery overrides it: that glove's LED pulses orange during a session either way.
- Errors: `ERROR:Profile manager not available` · `ERROR:Invalid value. Use: true/false or 1/0`

### DEBUG

Query or set debug mode. Same value rules, persistence, SECONDARY sync (`DEBUG_SYNC`), and errors as `THERAPY_LED_OFF`; responds `DEBUG:<true|false>`.

### TEST / STOP (debug, bare commands)

`TEST\x04` / `STOP\x04` (also lowercase `test`/`stop`, exact match only) start/stop a hardware motor test. Intercepted in `main.cpp::onBLEMessage()` **before** menu dispatch, on both PRIMARY and SECONDARY, with **no response sent**. A SECONDARY linked to its PRIMARY refuses `TEST`, and a link that comes up during a test ends it. Not intended for app use; slated for removal or debug-build gating.

## Parameters

Valid keys for `PROFILE_CUSTOM` and `PARAM_SET` (`ProfileManager::setParameter`, keys case-insensitive):

Bounds are defined once as `PARAM_*` constants in `include/config.h` and enforced identically at set time (`setParameter`) and at custom-override load (`loadCustomOverride`). Out-of-range values are **rejected**, never clamped; `ON`, `OFF` and `JITTER` also reject non-finite values (`nan`, `inf`) the same way (`PROFILE_CUSTOM` answers `Invalid parameter: <KEY>`, `PARAM_SET` the out-of-range error).

| Key | Type | Valid Range / Values | Unit |
| --- | --- | --- | --- |
| `ON` | float | 50–200 | **ms** |
| `OFF` | float | 30–200 | **ms** |
| `SESSION` | int | 1–240 | minutes |
| `AMPMIN` | int | 20–100, must be ≤ `AMPMAX` | % |
| `AMPMAX` | int | 20–100, must be ≥ `AMPMIN` | % |
| `MIRROR` | int | `0` = off, any non-zero = on | — |
| `JITTER` | float | 0–50 | % |
| `FINGERS` | int | 1–MOTORS (board-dependent) | count |
| `TYPE` | enum | `LRA`, `ERM` — **rejected on Custom** | — |
| `FREQ` | int | 50–300 — **rejected on Custom** | Hz |
| `PATTERN` | enum | `rndp`, `sequential`, `mirrored` — **rejected on Custom** | — |

> [!IMPORTANT]
> `TYPE`, `FREQ`, and `PATTERN` are accepted by `ProfileManager::setParameter` but rejected by the `PROFILE_CUSTOM`/`PARAM_SET` handlers whenever Custom is the active profile — and Custom is the only editable profile. In practice this means **they cannot be set over BLE at all**. They are listed here because they still appear in `PROFILE_GET` output.
>
> `FREQ` in particular is inert: the profile field is stored and reported, but never reaches the DRV2605. Burst frequency is 250 Hz for every profile.

> [!NOTE]
> `AMPMIN` and `AMPMAX` are cross-checked against each other. Because keys are applied **in order**, a client moving the whole amplitude window must order its writes so the window is widened first — e.g. going from 30/70 to 80/100, send `AMPMAX:100` before `AMPMIN:80`, otherwise `AMPMIN:80` is rejected against the still-stored max of 70. Every valid target pair is reachable in two writes, but only in the correct order.

> [!NOTE]
> `MIRROR` accepts any integer (no boolean validation).

> [!NOTE]
> **Jitter is limited at macrocycle generation, not at input.** The requested `JITTER` is always accepted up to 50%, but each onset's shift is capped at (`OFF` − 6&nbsp;ms) / 2, so adjacent bursts stay at least `MIN_INTER_BURST_GAP_MS` (5 ms) apart after event times round to whole milliseconds — consecutive bursts closer than that mask one another. At `ON:100 OFF:67` the cap is about 36.5%. At `ON:200 OFF:30`, 50% requested yields roughly 10.4% effective (the ±57.5&nbsp;ms shift is capped at ±12&nbsp;ms). The Custom defaults (`ON:100 OFF:67 JITTER:0`) are never clamped, and neither is the 23.5% jitter of the built-in profiles that use it.

> [!NOTE]
> **`FINGERS` is applied at `SESSION_START`.** It sets how many fingers per hand the pattern drives; valid range is `1..MOTORS` for the connected board (validated in `ProfileManager::setParameter`). `MenuController::handleSessionStart` initializes `numFingers = MAX_ACTUATORS` and, when a profile is loaded, overrides it with `profile->numFingers`. If no profile value is set (or no profile is loaded), the session drives all fingers in use. Patterns always play index to pinky (fingers 0–3) on both boards, whatever the boot motor check found. On v3 the thumb is added only when the PRIMARY's own check reported it `OK`; the PRIMARY's result decides for both gloves, and a boot whose check was discarded after a supply dip leaves the thumb out. The session drives the smaller of `FINGERS` and that set (4, or 5 with the thumb).

## Built-in Profiles

| ID | Name | Description | FREQ | ON/OFF (ms) | JITTER | AMP | SESSION | PATTERN | MIRROR |
| -- | ---- | ----------- | ---- | ----------- | ------ | --- | ------- | ------- | ------ |
| 1 | `regular_vcr` | Regular vCR — non-mirrored, no jitter (default) | 250 | 100/67 | 0% | 100–100 | 120 min | rndp | no |
| 2 | `noisy_vcr` | Noisy vCR — mirrored, 23.5% jitter | 250 | 100/67 | 23.5% | 100–100 | 120 min | rndp | yes |
| 3 | `hybrid_vcr` | Hybrid vCR — non-mirrored, 23.5% jitter | 250 | 100/67 | 23.5% | 100–100 | 120 min | rndp | no |
| 4 | `custom_vcr` | Custom vCR — the only user-editable profile | 250 | 100/67 | 0% | 100–100 | 120 min | rndp | no |
| 5 | `gentle` | Gentle — lower amplitude | 250 | 80/87 | 15% | 30–70 | 60 min | sequential | yes |
| 6 | `quick_test` | Quick test — 5 minutes | 250 | 100/67 | 23.5% | 50–100 | 5 min | rndp | yes |

Profile 4 is the only profile `PROFILE_CUSTOM` and `PARAM_SET` will edit; the values above are its first-use defaults, restored by `FACTORY_RESET`. Custom's defaults match Regular vCR. Burst frequency is 250 Hz on every profile. Every profile's `FINGERS` defaults to the board's motor count (4 on v2, 5 on v3).

`SESSION_START` drives each profile's configured `AMP` range: a session runs at a fixed amplitude when min and max are equal, and randomises per burst within the range otherwise.

Settings persist to flash (InternalFS on v2, LittleFS on v3) as binary `/settings.bin` (magic `0xBB`) — not JSON. The Custom profile's user-edited parameters persist separately to `/custom.bin` (magic `0xBC`); see [Custom profile persistence](#custom-profile-persistence).

## Session States

`SESSION_STATUS` returns the raw state-machine name. The state machine defines 11 states, but current firmware never enters `CONNECTING`: nothing fires its trigger. `ERROR` is entered only at boot. The battery states reflect the PRIMARY's own battery; a low or critical SECONDARY shows only in `BATLS` from `INFO`/`BATTERY` (and in a refused start or `LAST_REASON:BATTERY`).

| State | Meaning for the app |
| --- | --- |
| `IDLE` | No session; ready to start |
| `CONNECTING` | Glove-to-glove link establishing — **never entered** |
| `READY` | Connected, session not started |
| `RUNNING` | Session active |
| `PAUSED` | Session paused |
| `STOPPING` | Transitional — wait for `IDLE` |
| `ERROR` | Boot hardware fault on the PRIMARY: no motor driver started or the motor task failed (the v3 boot motor check only warns). Starts are refused (`Primary glove error`) until the glove is rebooted; nothing else leaves this state. A SECONDARY fault doesn't show here, only as `Secondary glove error` on start |
| `LOW_BATTERY` | Session still running on a low battery (below 3.8&nbsp;V); treat as `RUNNING`. Pause, stop and completion work as from `RUNNING`; returns to `RUNNING` if the battery recovers to 3.9&nbsp;V, and a session resumed on a low battery comes back as `LOW_BATTERY` |
| `CRITICAL_BATTERY` | Battery critical: session stopped (`LAST_REASON:BATTERY`), motors off. Returns to `IDLE` once the glove charges to 3.8&nbsp;V; no reboot needed. Never entered from `ERROR` |
| `CONNECTION_LOST` | SECONDARY glove link lost (authoritative signal for "second glove disconnected"). Demotes to `IDLE` after 30&nbsp;s (`CONNECTION_LOST_TIMEOUT_MS`) if the glove hasn't come back |
| `PHONE_DISCONNECTED` | Phone link lost. Cleared when a phone connection is identified (`IDENTIFY:PHONE` or the 1000&nbsp;ms timeout), so a reconnecting app rarely sees it. Identification restores the state from before the drop, even if the session ended meanwhile (see [Known Defects](#known-defects)) |

> [!WARNING]
> `INFO`'s `STATUS` field reports `LOW_BATTERY` as `RUNNING` and collapses everything else outside `RUNNING`/`PAUSED`/`READY` to `IDLE`. Clients must poll `SESSION_STATUS` to observe connection states.
>
> Treat this set of 11 states as **open, not closed** — new states may be added in future firmware. Clients must parse any string not in this table as an `UNKNOWN` state, distinct from `IDLE`. Falling back to `IDLE` for an unrecognized state causes false "session ended" behavior.

## Error Strings

Canonical list — clients mapping errors to user-facing messages must match against these exact strings:

| Error string | Emitted by |
| --- | --- |
| `Invalid command format` | parser (empty/unparseable command) |
| `Unknown command: <CMD>` | dispatcher |
| `Profile manager not available` | PROFILE_*, PARAM_SET, THERAPY_LED_OFF, DEBUG |
| `Profile ID required` | PROFILE_LOAD |
| `Invalid profile ID` | PROFILE_LOAD |
| `Session must be stopped before loading a profile` | PROFILE_LOAD |
| `No profile loaded` | PROFILE_GET |
| `Cannot modify parameters during active session` | PROFILE_CUSTOM, PARAM_SET |
| `Invalid parameter format (KEY:VALUE pairs required)` | PROFILE_CUSTOM |
| `Invalid parameter: <KEY>` | PROFILE_CUSTOM |
| `Custom profile must be loaded before editing parameters` | PROFILE_CUSTOM, PARAM_SET |
| `Parameter <KEY> is not adjustable on the Custom profile` | PROFILE_CUSTOM, PARAM_SET |
| `Parameters applied but could not be saved` | PROFILE_CUSTOM |
| `Parameter applied but could not be saved` | PARAM_SET |
| `Parameter name and value required` | PARAM_SET |
| `Invalid parameter name or value out of range` | PARAM_SET |
| `Therapy engine not available` | SESSION_START |
| `Session already active` | SESSION_START |
| `Primary glove error` | SESSION_START |
| `Secondary glove error` | SESSION_START |
| `Secondary not connected` | SESSION_START |
| `Battery too low` | SESSION_START |
| `Sync not ready` | SESSION_START |
| `Cannot start in current state` | SESSION_START |
| `No active session` | SESSION_PAUSE, SESSION_RESUME |
| `Session is not paused` | SESSION_RESUME |
| `Cannot calibrate during active session` | CALIBRATE_START |
| `Not in calibration mode` | CALIBRATE_BUZZ |
| `Finger, intensity, and duration required` | CALIBRATE_BUZZ |
| `Invalid finger index (0-N)` (N = `2*MOTORS-1` for the board) | CALIBRATE_BUZZ |
| `Intensity out of range (0-100)` | CALIBRATE_BUZZ |
| `Duration out of range (50-2000ms)` | CALIBRATE_BUZZ |
| `Motor disabled` | CALIBRATE_BUZZ |
| `Secondary glove not connected` | CALIBRATE_BUZZ |
| `Invalid value. Use: true/false or 1/0` | THERAPY_LED_OFF, DEBUG |

## Known Defects

Open issues in the current firmware; each is documented at its command or section above.

| # | Defect | Effect |
| --- | --- | --- |
| 1 | No unsolicited notifications | All state changes require polling `SESSION_STATUS` |
| 2 | Oversized or queue-overflow commands are silently discarded | Commands over 255 bytes, or sent while 4 are still queued, time out with no error |
| 3 | No BLE authentication; bare `TEST`/`STOP` reachable | Any phone in range can control the device |
| 4 | Every reply ends with two EOT bytes | Clients splitting on EOT must ignore the empty frame |
| 5 | Connecting state is never entered | `CONNECTING` never appears in `SESSION_STATUS` |

## Serial Console

USB serial (115200 baud, lines terminated by `\n` or `\r`, at most 95 characters) accepts a **serial-only** management set handled before BLE dispatch (`main.cpp::handleSerialCommand`):

`SET_ROLE:PRIMARY|SECONDARY` (persists role + reboots; accepted at any time — only the pre-configuration boot window restricts input to this command) · `GET_ROLE` · `GET_VER` · `SET_PROFILE:REGULAR|NOISY|HYBRID|GENTLE` (persists + reboots) · `GET_PROFILE` · `LATENCY_ON` / `LATENCY_ON_VERBOSE` / `LATENCY_OFF` / `GET_LATENCY` / `RESET_LATENCY` · `GET_CLOCK_SYNC` / `GET_SYNC_STATS` / `RESET_CLOCK_SYNC` · `MOTOR_DIAG` (buzz every channel) / `MOTOR_PRESENT` (open-load probe of every motor port, refreshing the motor check; on v3 it updates `INFO` `MOTP` and a linked SECONDARY resends `MOTOR_STATUS`; it doesn't change session patterns, since the thumb is decided once at boot) / `MOTOR_TEST:<n>` (drive finger `n`, 0 = index, for 2 s at full amplitude) — assembly QA, each stops a running session first · `FACTORY_RESET` (deletes `/settings.bin`, `/custom.bin` and the last-session summary `/last_session.bin`, reboots) · `REBOOT`

Any serial input not matching those falls through to the same handler as BLE messages — so the full command set above is also usable over serial on a PRIMARY device. Serial-only command output is human-readable log text, not the `KEY:VALUE\x04` wire format.
