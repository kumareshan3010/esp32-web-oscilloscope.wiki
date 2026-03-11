# Attenuator Circuit

## Why an Attenuator?

The ESP32 ADC accepts only **0V to 3.3V**. Real-world signals — power supply rails, audio amplifier outputs, motor drive signals — routinely swing to ±5V, ±12V, or ±20V. Without an attenuator, connecting such signals directly would instantly destroy the ESP32.

The attenuator solves two problems:
1. **Scales down** the voltage so it fits within 0–3.3V
2. **Shifts up** negative voltages so they map above 0V (ADC cannot read negative voltages)

---

## Design Goals

| Parameter | Target | Achieved |
|---|---|---|
| Input range | ±20V | ±20V |
| Output range | 0–3.3V | 0.13V–3.17V |
| Bias point | 1.65V (midpoint) | 1.65V |
| Input impedance | >100kΩ | 108.2kΩ |

---

## Circuit Explanation

### Resistor Divider (R1 + R2)

R1 and R2 form a voltage divider that attenuates the input signal:

```
Vdivider = Vin × R2 / (R1 + R2)
         = Vin × 8200 / 108200
         = Vin × 0.07578
```

So a ±20V input is scaled to ±1.516V at the divider output.

### Bias Network (R3 + R4)

R3 and R4 create a stable 1.65V reference (half of 3.3V):

```
Vbias = 3.3V × R4 / (R3 + R4)
      = 3.3 × 10000 / 20000
      = 1.65V
```

This bias is added to the attenuated signal, shifting it up so the full range maps to 0.13V–3.17V.

### Combined Output

```
Vout = (Vin × R2/(R1+R2)) + Vbias

Verification:
  Vin = +20V:  Vout = +1.516 + 1.65 = 3.166V  ✓ (below 3.3V)
  Vin =   0V:  Vout =  0.000 + 1.65 = 1.650V  ✓ (midpoint)
  Vin = -20V:  Vout = -1.516 + 1.65 = 0.134V  ✓ (above 0V)
```

### Protection Diodes (D1 + D2)

BAT54 Schottky diodes clamp the ADC pin voltage:
- **D1** (anode → ADC, cathode → 3.3V): Prevents ADC pin exceeding ~3.6V
- **D2** (anode → GND, cathode → ADC): Prevents ADC pin going below ~-0.3V

These activate only on fault conditions — transient spikes, accidental overvoltage — and do not affect normal operation.

### Decoupling Capacitor (C1)

100nF from bias node to GND filters noise and stabilizes the bias voltage. Place it physically close to the R3/R4 junction on the breadboard.

---

## Reverse Conversion (Firmware)

The browser JavaScript reverses the attenuator math to display real input voltage:

```javascript
const R1       = 100000;    // 100kΩ
const R2       =   8200;    // 8.2kΩ
const VBIAS    = 1.65;      // volts
const ATT_GAIN = (R1 + R2) / R2;   // = 13.195

function adcToVolt(raw) {
  const vadc = (raw / 4095) * 3.3;      // ADC counts → ADC pin voltage
  return (vadc - VBIAS) * ATT_GAIN;     // → real input voltage
}
```

---

## Accuracy Considerations

### Resistor Tolerance
Standard resistors are ±5% tolerance. For better accuracy:
- Use **1% metal film resistors** for R1 and R2
- Measure actual resistor values with a multimeter and update `R1` and `R2` constants in the code

### ADC Nonlinearity
The ESP32 ADC has known nonlinearity, especially at the extremes (near 0V and 3.3V). For best accuracy:
- Keep signals in the 0.2V–3.1V range at the ADC pin
- This corresponds to approximately ±18V input range
- The ESP32 Arduino core includes an `analogSetWidth()` and correction curve option

### Bias Stability
The 1.65V bias is derived from the 3.3V regulator. If your 3.3V supply fluctuates, the bias shifts and zero-crossing errors appear. Use a stable USB power supply.

---

## Calibration

To calibrate the displayed voltage against a known reference:

1. Apply a known DC voltage (e.g. exactly 5.00V from a regulated supply)
2. Note what the oscilloscope displays
3. Calculate correction factor: `correction = actual / displayed`
4. Multiply `ATT_GAIN` in the JavaScript by the correction factor
5. Re-upload

For example, if you apply 5.00V and it displays 5.23V:
```
correction = 5.00 / 5.23 = 0.956
new ATT_GAIN = 13.195 × 0.956 = 12.615
```
