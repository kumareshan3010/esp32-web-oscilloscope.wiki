# Using the Oscilloscope

## UI Overview

```
┌─────────────────────────────────────────────────────┐
│  ~ ESP32 OSCILLOSCOPE              [●] [LIGHT]       │
├─────────────────────────────────────────────────────┤
│                                                      │
│   Waveform Canvas (real-time plot)                   │
│   - Green grid lines                                 │
│   - Cyan waveform                                    │
│   - Red centre crosshairs                            │
│   - Voltage labels on Y axis                         │
│   - ms/div label bottom-right                        │
│                                                      │
├─────────────────────────────────────────────────────┤
│  [−] 5.00 V/div [+]  [−] 1.00 ms/div [+]            │
│  [|| Pause]  [Auto]                                  │
├───────────────────────┬─────────────────────────────┤
│  Frequency:  xxx.x Hz │  Vpp:  x.xxx V              │
│  Vmin:  x.xxx V       │  Vmax: x.xxx V              │
│  Vrms:  x.xxx V       │  Duty: xx.x %               │
└───────────────────────┴─────────────────────────────┘
│  [ Save Screenshot ]                                 │
└─────────────────────────────────────────────────────┘
```

---

## Controls

### V/div (Voltage Scale)
- **[ - ]** button: Zoom in vertically (smaller V/div = bigger waveform)
- **[ + ]** button: Zoom out vertically (larger V/div = smaller waveform)
- Steps: 1V per tap
- Minimum: 0.5V/div
- Default: 5V/div (shows full ±20V range)

### ms/div (Time Scale)
- **[ - ]** button: Decrease time label
- **[ + ]** button: Increase time label
- Note: This adjusts the display label only. To change actual time resolution, change `SAMPLE_RATE_HZ` in firmware.

### Pause / Resume
- **[ || Pause ]**: Freezes the waveform for detailed inspection
- **[ > Resume ]**: Resumes live streaming
- Useful for capturing transient events

### Auto-scale
- **[ Auto ]**: Automatically sets V/div to fit the current signal amplitude
- Activates continuously — waveform stays fitted as amplitude changes
- **[ Auto ON ]**: Shows when auto-scale is active
- Clicking V/div buttons turns auto-scale off

### Theme Toggle
- **[ LIGHT ]**: Switches to light mode (white background, dark waveform)
- **[ DARK ]**: Switches back to dark oscilloscope mode

### Save Screenshot
- **[ Save Screenshot ]**: Downloads the current waveform canvas as a PNG image
- Filename format: `scope_1234567890.png` (timestamp)
- Background colour matches current theme

---

## Status Indicator

The coloured dot in the top-right corner:
- **Green (glowing)**: SSE stream connected, data flowing
- **Red**: Disconnected — browser will auto-reconnect in 2 seconds

---

## Measurements Panel

| Display | Calculation |
|---|---|
| **Frequency** | Zero-crossing count × sample rate / buffer size / 2 |
| **Vpp** | Max voltage − Min voltage in buffer |
| **Vmin** | Lowest sample in buffer |
| **Vmax** | Highest sample in buffer |
| **Vrms** | √(mean of squares) of all samples |
| **Duty** | % of samples above midpoint voltage |

All values are in **real input volts** (after attenuator reverse conversion).

---

## Tips for Good Measurements

### Frequency Accuracy
- Works best for signals with **clear zero crossings**
- For accuracy: ensure the buffer contains multiple complete cycles
- At 500Hz sample rate with 600 samples = 1.2 second window
- Best frequency range: **1Hz to 200Hz**

### Reducing Noise
- Use short probe wires
- Connect signal GND directly to ESP32 GND
- Add C1 (100nF) close to the bias node
- Use a stable USB power supply

### Measuring DC Voltages
- The waveform centres at 0V on the display
- A flat line above centre = positive DC
- A flat line below centre = negative DC
- Read exact value from Vmin/Vmax display

### Measuring AC Signals
- For pure AC: Vmin and Vmax should be equal and opposite
- Vpp = peak-to-peak amplitude
- Vrms = RMS value (for sine wave: Vrms = Vpp / (2√2) ≈ Vpp × 0.3536)
