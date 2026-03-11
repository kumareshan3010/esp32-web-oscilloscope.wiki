# Future Improvements

## Planned Features

### Signal Acquisition
- [ ] **Dual channel** — use GPIO 35 as second input with separate attenuator
- [ ] **Variable sample rate** — selectable from browser (100Hz to 2kHz)
- [ ] **Trigger system** — rising/falling edge trigger with adjustable threshold
- [ ] **Pre-trigger buffer** — capture data before trigger event
- [ ] **Single shot mode** — capture one triggered event then stop

### Display
- [ ] **FFT spectrum** — frequency domain view alongside time domain
- [ ] **Cursor measurements** — two vertical/horizontal cursors with ΔV and Δt readout
- [ ] **Horizontal zoom** — zoom into a portion of the buffer
- [ ] **Persistence mode** — ghost traces showing previous sweeps
- [ ] **X-Y mode** — Lissajous figure display (requires dual channel)

### Input
- [ ] **AC/DC coupling switch** — software-controlled coupling selection
- [ ] **Input range selection** — switchable attenuator for ±5V / ±20V ranges
- [ ] **Probe compensation** — 1x/10x probe factor setting

### Data
- [ ] **CSV export** — download waveform data as spreadsheet
- [ ] **Waveform math** — add, subtract channels
- [ ] **Measurements history** — log min/max/freq over time

### Connectivity
- [ ] **Station mode** — option to connect to existing WiFi instead of AP mode
- [ ] **OTA updates** — update firmware over WiFi

### Hardware
- [ ] **PCB design** — professional PCB with BNC input connector
- [ ] **3D printed enclosure** — compact handheld form factor
- [ ] **Battery powered** — LiPo + TP4056 charger for portable use
- [ ] **Signal generator** — use ESP32 DAC (GPIO 25/26) as 0–3.3V output

---

## Contribution Ideas

If you would like to contribute to this project:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/trigger-system`
3. Implement and test your feature
4. Submit a pull request with a clear description

All contributions welcome — hardware improvements, UI enhancements, bug fixes, and documentation updates.
