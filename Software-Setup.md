# Software Setup

## Requirements

- Arduino IDE 1.8.x or 2.x
- ESP32 board support package
- **No external libraries needed**

---

## Step 1 — Install ESP32 Board Support

1. Open Arduino IDE
2. Go to **File → Preferences**
3. In "Additional Board Manager URLs" add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Go to **Tools → Board → Boards Manager**
5. Search **esp32** → Install **esp32 by Espressif Systems**

---

## Step 2 — Board Settings

| Setting | Value |
|---|---|
| Board | ESP32 Dev Module |
| Upload Speed | 921600 |
| CPU Frequency | 240MHz |
| Flash Size | 4MB |
| Partition Scheme | Default 4MB with spiffs |
| Port | Your COM/tty port |

---

## Step 3 — Open and Upload

1. Open `ESP32_Oscilloscope_SSE.ino`
2. Select correct board and port
3. Click **Upload**
4. Open **Serial Monitor** at **115200 baud**
5. You should see:
   ```
   ESP32 Oscilloscope - Booting...
   AP IP: 192.168.4.1
   WiFi: ESP32_Oscilloscope
   Browser: http://192.168.4.1
   ```

---

## Step 4 — Connect and Open

1. On your phone or PC, open WiFi settings
2. Connect to: **ESP32_Oscilloscope**
3. Password: **12345678**
4. Open browser at: **http://192.168.4.1**
5. The oscilloscope UI loads immediately

---

## Configuration Constants

All key parameters are in Section 1 of the code:

```cpp
#define ADC_PIN        34      // Change if using different GPIO
#define SAMPLE_RATE_HZ 10000     // Increase for higher frequency signals
#define BATCH_SIZE     10      // Samples per SSE packet

const char* AP_SSID     = "ESP32_Oscilloscope";   // Change hotspot name
const char* AP_PASSWORD = "12345678";              // Change password
```

### Changing Sample Rate

For higher frequency signals, increase `SAMPLE_RATE_HZ`. The practical maximum with SSE overhead is around **2000 Hz**. Also update the JavaScript constant:

```javascript
const SAMPLE_RATE = 10000;   // Must match firmware SAMPLE_RATE_HZ
```

### Changing Attenuator Values

If you use different resistor values, update the JavaScript constants:

```javascript
const R1    = 100000.0;   // Your actual R1 in ohms
const R2    =   8200.0;   // Your actual R2 in ohms
const VBIAS = 1.65;       // 3.3V / 2
```

---

## ArduinoDroid (Android)

This project was developed using ArduinoDroid on Android. Steps:

1. Install **ArduinoDroid** from Play Store
2. Go to **Board Manager** → install **esp32 by Espressif**
3. Select **ESP32 Dev Module**
4. Open the `.ino` file from Downloads
5. Tap **Upload**

No library installation needed — `WiFi.h` and `WebServer.h` are bundled with the ESP32 core.
