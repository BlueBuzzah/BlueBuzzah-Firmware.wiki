# Boot Sequence

30-second boot window for establishing bilateral BLE connections with clear LED feedback.

## Overview

The boot sequence establishes PRIMARY-SECONDARY BLE connections within a **30-second window**. Clear LED feedback indicates progress at every stage.

### Boot Sequence Goals

1. **Establish bilateral synchronization** between PRIMARY and SECONDARY
2. **Optional phone connection** for app control
3. **Visual feedback** via LED at every stage
4. **Safety-first approach** - fail gracefully if connections not established
5. **Automatic fallback** to default therapy if minimum requirements met

### Success Criteria

| Scenario          | PRIMARY | SECONDARY | Phone | Result                 |
| ----------------- | ------- | --------- | ----- | ---------------------- |
| Full Success      | ✓       | ✓         | ✓     | App control available  |
| Partial Success   | ✓       | ✓         | ✗     | Default therapy starts |
| PRIMARY Failure   | ?       | ✗         | ?     | Boot fails (red LED)   |
| SECONDARY Failure | ✗       | ?         | ✗     | Boot fails (red LED)   |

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
    [*] --> Initializing: Power On

    Initializing --> Advertising: BLE Init Complete
    note right of Advertising: LED: Rapid Blue Flash

    Advertising --> WaitingForDevices: Start Advertisement
    note right of WaitingForDevices: Timeout: 30 seconds

    WaitingForDevices --> SecondaryConnected: SECONDARY Connects
    note right of SecondaryConnected: LED: 5x Green Flash

    SecondaryConnected --> WaitingForPhone: No Phone Yet
    note right of WaitingForPhone: LED: Slow Blue Flash

    WaitingForPhone --> BothConnected: Phone Connects
    WaitingForPhone --> Ready: 30s Timeout

    BothConnected --> Ready: All Connected
    note right of Ready: LED: Solid Green

    WaitingForDevices --> Failed: 30s Timeout (no SECONDARY)
    note right of Failed: LED: Slow Red Flash
```

### Detailed Steps

**1. Initialization Phase (1-2s)**

- LED: Rapid blue flash
- Initialize BLE stack
- Begin advertising as "BlueBuzzah"

**2. Connection Wait Phase (0-30s)**

- LED: Rapid blue flash (continues)
- Accept connections from SECONDARY and phone
- On SECONDARY connect: 5x green flash

**3. Timeout Evaluation (at 30s)**

- No SECONDARY: FAILED (red LED, halt)
- SECONDARY only: SUCCESS_NO_PHONE (proceed)
- SECONDARY + phone: SUCCESS_WITH_PHONE (proceed)

**4. Ready State**

- LED: Solid green
- System ready for therapy

### Timeline Example

```
Time  | State                | LED                    | Connections
------|----------------------|------------------------|------------------
0.0s  | Initializing         | Rapid Blue Flash       | None
1.0s  | Advertising          | Rapid Blue Flash       | None
3.5s  | SECONDARY Connected  | 5x Green Flash         | SECONDARY
4.0s  | Waiting for Phone    | Slow Blue Flash        | SECONDARY
15.0s | Phone Connected      | (transition)           | SECONDARY + Phone
15.5s | Ready                | Solid Green            | All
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
    [*] --> Initializing: Power On

    Initializing --> Scanning: BLE Init Complete
    note right of Scanning: LED: Rapid Blue Flash

    Scanning --> Connected: Found PRIMARY
    note right of Connected: LED: 5x Green Flash

    Connected --> Ready: Connection Confirmed
    note right of Ready: LED: Solid Green

    Scanning --> Failed: 30s Timeout
    note right of Failed: LED: Slow Red Flash
```

### Detailed Steps

**1. Initialization Phase (1-2s)**

- LED: Rapid blue flash
- Initialize BLE as Central
- Begin scanning for "BlueBuzzah"

**2. Scanning Phase (0-30s)**

- LED: Rapid blue flash
- Scan for PRIMARY device
- On connect: 5x green flash

**3. Ready State**

- LED: Solid green
- Await commands from PRIMARY

## LED Indicator Reference

| State              | Color | Pattern     | Frequency | Meaning                     |
| ------------------ | ----- | ----------- | --------- | --------------------------- |
| BLE Init           | Blue  | Rapid Flash | 10 Hz     | Initializing                |
| Connection Success | Green | 5x Flash    | 5 Hz      | PRIMARY-SECONDARY connected |
| Waiting for Phone  | Blue  | Slow Flash  | 1 Hz      | Optional phone connection   |
| Ready              | Green | Solid       | -         | Boot complete               |
| Failed             | Red   | Slow Flash  | 1 Hz      | Boot failed                 |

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
    Rapid Blue Flash          :crit, blue1, 0, 15
    5x Green Flash            :active, green1, 15, 16
    Slow Blue Flash           :crit, blue2, 16, 25
    Solid Green               :active, green2, 25, 30

    section Events
    SECONDARY connects        :milestone, m1, 15, 0
    Phone connects            :milestone, m2, 25, 0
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
    Rapid Blue Flash          :crit, blue1, 0, 15
    5x Green Flash            :active, green1, 15, 16
    Slow Blue Flash           :crit, blue2, 16, 30
    Solid Green               :active, green2, 30, 31

    section Events
    SECONDARY connects        :milestone, m1, 15, 0
    Timeout (no phone)        :milestone, m2, 30, 0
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
    title Boot Failure
    dateFormat X
    axisFormat %Ss

    section LED State
    Rapid Blue Flash          :crit, blue1, 0, 30
    Slow Red Flash            :done, red1, 30, 35

    section Events
    Timeout (no connection)   :milestone, m1, 30, 0
```

## Connection Requirements

### BLE Advertisement Parameters (PRIMARY)

| Parameter | Value        |
| --------- | ------------ |
| Interval  | 500ms        |
| Duration  | 30 seconds   |
| Name      | "BlueBuzzah" |

### BLE Scanning Parameters (SECONDARY)

| Parameter | Value        |
| --------- | ------------ |
| Interval  | 100ms        |
| Window    | 50ms         |
| Duration  | 30 seconds   |
| Target    | "BlueBuzzah" |

### Connection Established

After BLE connection:

1. **1MHz hardware timebase started** - `hiresClockBegin()` brings up TIMER4 + HFXO right after the SoftDevice is enabled and before any sync traffic (radio-anchor timestamping is also initialized here when the experimental flag is on)
2. PRIMARY begins sending PINGs (1 second idle / 4Hz during therapy via unified PING/PONG keepalive)
3. SECONDARY monitors PING reception for connection health
4. **Connection interval verified** - queried and logged after connection; warning if negotiated interval exceeds 12ms (phone OS may override requested 7.5ms)
5. PING/PONG latency measurement starts immediately for clock synchronization
6. EMA-smoothed offset used for bilateral synchronization

See [Synchronization Protocol](Synchronization-Protocol) for details.

## Timing Analysis

### Typical Boot (Success)

| Event                      | Duration | Cumulative |
| -------------------------- | -------- | ---------- |
| Arduino Boot               | 0.3s     | 0.3s       |
| BLE Stack Init             | 1.0s     | 1.3s       |
| Start Advertising/Scanning | 0.1s     | 1.4s       |
| Device Discovery           | 1.5s     | 2.9s       |
| Connection Establishment   | 0.5s     | 3.4s       |
| Service Discovery          | 0.3s     | 3.7s       |
| LED Success Indicators     | 1.0s     | 4.7s       |
| **Total**                  |          | **~4.7s**  |

### Worst-Case Boot (Failure)

| Event                  | Duration | Cumulative |
| ---------------------- | -------- | ---------- |
| Arduino Boot           | 0.3s     | 0.3s       |
| BLE Stack Init         | 2.0s     | 2.3s       |
| Scanning (no device)   | 27.7s    | 30.0s      |
| LED Failure Indication | 0.5s     | 30.5s      |
| **Total**              |          | **~30.5s** |

## Troubleshooting

### Devices Stuck on Blue Flashing LED

**Possible Causes:**

1. Devices out of range (> 1-2 meters)
2. BLE interference
3. One device not powered on
4. Settings file missing or corrupt

**Solutions:**

1. Place devices within 0.5 meters
2. Power cycle both devices simultaneously
3. Check battery voltage (> 3.4V)
4. Verify `settings.json` exists

### Red Flashing LED After 30 Seconds

**Possible Causes:**

1. Roles not configured correctly
2. Devices not powered on simultaneously
3. BLE hardware failure

**Solutions:**

1. Verify device roles via serial monitor
2. Reflash firmware: `pio run -t upload`
3. Check serial for initialization errors

### PRIMARY Green, SECONDARY Red

**Possible Causes:**

1. SECONDARY powered on late
2. Connection dropped immediately
3. Asymmetric hardware failure

**Solutions:**

1. Power on both simultaneously
2. Check SECONDARY serial for scan results

### Boot Succeeds But Therapy Fails

**Possible Causes:**

1. Haptic hardware not initialized
2. I2C communication failure
3. Initial sync failed

**Solutions:**

1. Test motors in calibration mode
2. Check I2C addresses (0x70 mux, 0x5A DRV2605)
3. Check serial for SYNC errors

### Intermittent Boot Failures

**Possible Causes:**

1. BLE interference varies
2. Battery voltage borderline
3. Timing race condition

**Solutions:**

1. Monitor battery voltage (should be > 3.5V)
2. Enable debug logging
3. Try increasing boot timeout (temporary)

## Best Practices

### For Reliable Boot

1. Power on devices **simultaneously** (within 1-2 seconds)
2. Keep devices **close** (< 1 meter) during boot
3. Ensure **good battery** (> 3.5V)
4. **Avoid BLE interference** (Wi-Fi routers, other Bluetooth)
5. **Monitor LED feedback** for diagnostic information

### For Development

1. Use **serial monitor** for detailed logs
2. Test **one component at a time**
3. Use **calibration mode** to verify hardware
4. Check **settings files** before assuming hardware failure

## Error Recovery

Boot failures require **manual power cycle**. There is no auto-retry after:

- Connection timeout (30s)
- Handshake failure (READY/ACK not received)
- Hardware initialization failure

## Related Documentation

- [System Concepts](System-Concepts) - PRIMARY-SECONDARY architecture
- [Synchronization Protocol](Synchronization-Protocol) - Time sync details
- [Architecture](Architecture) - Boot code location
- [Quick Start](Quick-Start) - First-time setup
