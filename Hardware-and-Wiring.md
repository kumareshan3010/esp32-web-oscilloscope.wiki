# Hardware and Wiring

## Components Required

### Core
| Component | Value/Model | Quantity |
|---|---|---|
| Microcontroller | ESP32 WROOM-32 | 1 |
| USB cable | Micro-USB or USB-C | 1 |
| Breadboard | Full size recommended | 1 |

### Attenuator Circuit
| Component | Value | Quantity |
|---|---|---|
| R1 | 100kΩ resistor | 1 |
| R2 | 8.2kΩ resistor | 1 |
| R3 | 10kΩ resistor | 1 |
| R4 | 10kΩ resistor | 1 |
| C1 | 100nF ceramic capacitor | 1 |
| D1, D2 | BAT54 Schottky diode | 2 |

### Optional but Recommended
| Component | Purpose |
|---|---|
| BNC connector | For proper probe connection |
| 10:1 oscilloscope probe | For signal conditioning |
| Small PCB | For permanent build |
| Enclosure box | Protection |

---

## Pin Connections

| Signal | ESP32 Pin | Notes |
|---|---|---|
| ADC Input | GPIO 34 | Input-only pin, ideal for ADC |
| 3.3V supply | 3V3 pin | Powers bias network |
| Ground | GND | Common ground |

**Important:** GPIO 34, 35, 36, 39 are input-only on ESP32 WROOM-32 — they have no internal pull-up/pull-down and cannot be used as outputs. This makes them ideal for clean ADC measurements.

---

## Full Wiring Diagram

```
ESP32                    Attenuator Circuit
─────                    ──────────────────

3V3 ──────────────────── R3 (10kΩ) ──┬── R4 (10kΩ) ── GND
                                      │
                                   BIAS NODE (1.65V)
                                      │
                                      ├── C1 (100nF) ── GND
                                      │
INPUT SIGNAL ── R1 (100kΩ) ──┬── R2 (8.2kΩ) ──┘
                              │
GPIO 34 ──────────────────────┤
                              │
                         D1 (BAT54) ── 3V3   (anode to GPIO34, cathode to 3V3)
                         D2 (BAT54) ── GND   (anode to GND, cathode to GPIO34)
```

---

## Breadboard Build Tips

1. Place the ESP32 across the centre gap of the breadboard
2. Build the bias network (R3, R4, C1) first and verify 1.65V at the bias node with a multimeter
3. Add R2 from bias node up to the ADC column
4. Add R1 from the ADC column to the input terminal
5. Add diodes last — D1 cathode to 3.3V rail, anode to ADC node; D2 anode to GND, cathode to ADC node
6. Use short jumper wires to minimize noise pickup

---

## Grounding

- Use a **single ground point** — connect ESP32 GND, bias network GND, and signal source GND all to the same point
- Poor grounding is the most common cause of noisy waveforms on DIY oscilloscopes
- If powering ESP32 from USB, the USB GND becomes the reference — connect signal GND there

---

## Input Connector

For a clean build, use a **BNC socket** as the input connector:
- BNC centre pin → R1 input
- BNC shield/outer → GND

This allows use of standard oscilloscope probes with 10:1 or 1:1 attenuation setting.
