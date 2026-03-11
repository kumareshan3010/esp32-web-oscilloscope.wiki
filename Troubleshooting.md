# Troubleshooting

## Browser Shows Raw HTML Instead of UI

**Cause:** Browser cached the old plain-text response, or WiFi stack was busy when page was requested.

**Fix:**
1. Hard refresh: hold the refresh button → "Hard reload" or clear cache
2. Close tab completely and reopen `http://192.168.4.1`
3. If persistent: clear browser cache for this site

---

## Page Does Not Load at All

**Check:**
1. Are you connected to `ESP32_Oscilloscope` WiFi? (not your home WiFi)
2. Open Serial Monitor — does it show `AP IP: 192.168.4.1`?
3. Try typing `http://192.168.4.1` manually — some browsers block non-HTTPS

**Fix:**
- Reconnect to ESP32 hotspot
- Disable mobile data (some phones use mobile data when WiFi has no internet)
- Try a different browser (Chrome recommended)

---

## Status Dot Stays Red (Not Connected)

**Cause:** SSE connection to `/data` failed or dropped.

**Fix:**
1. Wait 2 seconds — browser auto-reconnects
2. Refresh the page
3. Check Serial Monitor for "SSE client connected" message

---

## Waveform is Flat at Bottom or Top

**Cause:** Signal is clipping — ADC pin voltage is hitting 0V or 3.3V limit.

**Fix:**
1. Check your input signal doesn't exceed ±20V
2. Verify bias voltage at R3/R4 junction = 1.65V with a multimeter
3. Check R1 and R2 are correct values (100kΩ and 8.2kΩ)

---

## Waveform is Very Noisy

**Causes and fixes:**

| Cause | Fix |
|---|---|
| Poor grounding | Connect signal GND directly to ESP32 GND |
| Missing C1 | Add 100nF from bias node to GND |
| Long input wires | Use shorter wires or shielded cable |
| USB charger noise | Use a phone power bank instead |
| ADC multisampling off | Add `analogSetSamples(8)` in setup() |

---

## Frequency Reads 0.0 Hz

**Cause:** Signal amplitude too small for zero-crossing detection, or DC signal.

**Fix:**
1. Ensure signal has clear zero crossings (AC signal centred at 0V input)
2. Increase signal amplitude
3. Use Auto-scale to confirm signal is visible on screen

---

## Compile Error: WebServer.h Not Found

**Fix:**
- Make sure **ESP32 Dev Module** is selected, not Arduino Uno or other
- Reinstall ESP32 board support package
- `WebServer.h` is part of the ESP32 core — not available for AVR boards

---

## Upload Fails

**Fix:**
1. Check correct COM port is selected
2. Hold **BOOT** button on ESP32 while uploading starts, release when "Connecting..." appears
3. Reduce upload speed to 115200
4. Try different USB cable (some are charge-only)

---

## ADC Reads Wrong Voltage

**Cause:** Resistor values not exactly as specified, or ADC nonlinearity.

**Fix:**
1. Measure actual R1 and R2 values with a multimeter
2. Update `R1` and `R2` constants in JavaScript accordingly
3. Apply calibration: apply known voltage and calculate correction factor (see Attenuator Circuit wiki page)

---

## ESP32 Resets / Crashes Randomly

**Cause:** Watchdog timer triggered by long blocking operations.

**Fix:**
- The `delay(1)` in loop() should prevent this
- If still occurring, check if you modified the loop and removed the delay
- Use a stable 5V USB supply — underpowered supplies cause resets under WiFi load
