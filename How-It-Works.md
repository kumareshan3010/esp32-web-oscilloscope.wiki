# How It Works

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        ESP32                                 │
│                                                              │
│  GPIO 34 ──► ADC ──► Sample Buffer ──► SSE Stream           │
│                           │                                  │
│              WebServer.h ─┤                                  │
│                           ├── GET /      → sends HTML page   │
│                           └── GET /data  → SSE stream        │
└──────────────────────────────────────────────┬──────────────┘
                                               │ WiFi AP
                                               │ 192.168.4.1
                                    ┌──────────▼──────────────┐
                                    │      Browser            │
                                    │                         │
                                    │  EventSource('/data')   │
                                    │       │                  │
                                    │  adcToVolt(raw)         │
                                    │       │                  │
                                    │  circular buffer        │
                                    │       │                  │
                                    │  Canvas draw()          │
                                    │  updateStats()          │
                                    └─────────────────────────┘
```

---

## Firmware — Loop Execution

```cpp
void loop() {
    server.handleClient();    // Handle any new HTTP requests
    delay(1);                 // Yield to WiFi stack

    // Only proceed if SSE client is connected
    if (!sseClientConnected) return;
    if (!sseClient.connected()) { ... disconnect handling ... }

    // Precise timing via micros()
    if (nowUs - lastSampleUs < sampleIntervalUs) return;
    lastSampleUs = nowUs;

    // Read ADC
    batchBuf[batchIdx++] = analogRead(ADC_PIN);

    // When batch is full, send as SSE event
    if (batchIdx >= BATCH_SIZE) {
        // "event: adc\ndata: 2047,2100,1980,...\n\n"
        sseClient.print(msg);
        batchIdx = 0;
    }
}
```

### Why Batching?

Sending one SSE event per sample would mean 500 HTTP-like events per second. Each has protocol overhead. Batching 10 samples per event reduces overhead by 10× while adding only 20ms latency (10 samples ÷ 500Hz).

### Why `delay(1)`?

The ESP32 WiFi stack runs on a FreeRTOS task. Without occasional yields, the main loop starves the WiFi task causing:
- Garbled HTTP responses (page shows as raw HTML text)
- Dropped SSE connections
- Watchdog timer resets

`delay(1)` yields for 1ms every loop — negligible impact on sampling (500Hz = 2ms per sample).

---

## Server-Sent Events (SSE) Protocol

SSE is a W3C standard for server-to-browser streaming over HTTP. Format:

```
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

retry: 2000

event: adc
data: 2047,2100,1980,2060,2030,2010,2090,2040,2055,2020

event: adc
data: 2035,2070,1990,...
```

The browser's `EventSource` API handles this automatically:
```javascript
const sse = new EventSource('/data');
sse.addEventListener('adc', (e) => {
    const values = e.data.split(',').map(Number);
    // process values...
});
```

`retry: 2000` tells the browser to reconnect after 2 seconds if connection drops.

---

## Browser — Circular Buffer

Incoming samples are stored in a `Float32Array` circular buffer of 600 elements:

```javascript
data[writeIdx] = adcToVolt(raw);
writeIdx = (writeIdx + 1) % MAX_POINTS;
```

When drawing, the buffer is read starting from `writeIdx` (oldest sample) and wrapping around — this produces a continuously scrolling waveform without shifting array data.

---

## Browser — Canvas Rendering

The waveform is drawn on an HTML5 Canvas element using the 2D context API:

```javascript
function draw() {
    // 1. Clear canvas
    // 2. Draw vertical grid lines (10 divisions)
    // 3. Draw horizontal grid lines + voltage labels (8 divisions)
    // 4. Draw centre crosshairs (dashed red)
    // 5. Draw waveform path through all 600 data points
    // 6. Draw ms/div label
}
```

The canvas is sized using `devicePixelRatio` for crisp rendering on high-DPI (Retina) screens.

---

## Voltage Conversion Chain

```
Real signal (e.g. +10V)
        │
        ▼
Attenuator: Vout = (10 × 8.2/108.2) + 1.65 = 2.408V
        │
        ▼
ESP32 ADC: raw = (2.408 / 3.3) × 4095 = 2990
        │
        ▼ (SSE stream)
Browser: vadc = (2990 / 4095) × 3.3 = 2.408V
         vin  = (2.408 - 1.65) × 13.195 = +10.00V  ✓
        │
        ▼
Canvas: y = (ch/2) - (10.0 / displayFullScale) × (ch/2)
            → plotted above centre line
```
