# 🌡️ Project 5: ESP32 Weather Station

> **Build a complete weather station with temperature, humidity, pressure sensors, E-ink display, and WiFi data logging.**

**Difficulty:** ⭐⭐⭐⭐ | **Time:** 8 hours | **Cost:** ~$15 total

---

## What You'll Learn

- Multi-sheet schematics in KiCad
- Power design (solar + battery)
- E-ink display integration
- I2C sensor networking
- WiFi data logging (ThingSpeak / custom server)
- Low-power sleep modes

## How It Works

```
┌─────────────────────────────────────────┐
│        ESP32 WEATHER STATION            │
│                                         │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │BME280│  │BH1750│  │BMP180│  ← I2C  │
│  │T/H/P │  │Light │  │Backup│  sensors │
│  └──┬───┘  └──┬───┘  └──┬───┘         │
│     └─────────┴─────────┘              │
│              │ I2C bus                  │
│         ┌────┴─────┐                   │
│         │ ESP32    │                    │
│         │          │── WiFi → ThingSpeak│
│         └────┬─────┘                    │
│              │ SPI                      │
│         ┌────┴─────┐                   │
│         │ E-Ink    │ ← 2.9" display    │
│         │ Display  │   (weather info)   │
│         └──────────┘                   │
│                                         │
│  ┌─────────┐  ┌──────────┐             │
│  │ Solar   │  │ LiPo     │ ← Power     │
│   Panel   │  │ Battery  │              │
│  └────┬────┘  └────┬─────┘             │
│       └─────┬──────┘                   │
│         ┌───┴───┐                      │
│         │Charge │ ← TP4056             │
│         │ IC    │                      │
│         └───────┘                      │
└─────────────────────────────────────────┘
```

## Bill of Materials

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U1 | ESP32-WROOM-32 | Module | 1 | WiFi + BLE |
| U2 | BME280 | Breakout | 1 | Temp + Humidity + Pressure |
| U3 | BH1750 | Module | 1 | Light sensor (lux) |
| U4 | SSD1306 | 0.96" OLED | 1 | Alternative to e-ink |
| U5 | TP4056 | SOP-8 | 1 | LiPo charger IC |
| U6 | AMS1117-3.3 | SOT-223 | 1 | 3.3V regulator |
| R1 | 10kΩ | 0805 | 4 | I2C pull-ups, divider |
| R2 | 4.7kΩ | 0805 | 2 | I2C pull-ups (alt) |
| R3 | 1kΩ | 0805 | 1 | Solar indicator LED |
| R4 | 200Ω | 0805 | 1 | Status LED |
| C1 | 10μF | 0805 | 4 | Decoupling |
| C2 | 100nF | 0805 | 4 | Decoupling |
| D1 | Red LED | 0805 | 1 | Charge indicator |
| D2 | Green LED | 0805 | 1 | Status |
| J1 | JST-PH 2pin | 2.54mm | 1 | Solar panel connector |
| J2 | JST-PH 2pin | 2.54mm | 1 | LiPo battery connector |
| SW1 | Tactile | 6mm | 1 | Reset button |
| — | Solar panel | 5V 1W | 1 | Small USB-style panel |
| — | LiPo battery | 3.7V 1000mAh | 1 | 18650 or pouch cell |
| — | PCB (2-layer) | — | 1 | Order from Mayio PCB |

**Total BOM cost:** ~$12-18

## Step 1: Schematic

### ESP32 Pin Mapping

```
ESP32 GPIO assignments:
  GPIO 21 (SDA) → I2C SDA → BME280 SDA, BH1750 SDA, OLED SDA
  GPIO 22 (SCL) → I2C SCL → BME280 SCL, BH1750 SCL, OLED SCL
  GPIO 5        → E-ink CS (if using e-ink)
  GPIO 18       → E-ink CLK (SPI)
  GPIO 23       → E-ink DIN (SPI)
  GPIO 2        → E-ink DC
  GPIO 4        → E-ink RST
  GPIO 15       → E-ink BUSY
  GPIO 12       → Solar voltage ADC (via divider)
  GPIO 13       → Status LED
  GPIO 14       → Button
  ADC VP (GPIO36) → Battery voltage (via divider)
```

### I2C Bus

```
3V3 ──[4.7kΩ]──┬── SDA ──┬── BME280 SDA
                │         ├── BH1750 SDA
                │         └── OLED SDA
3V3 ──[4.7kΩ]──┬── SCL ──┬── BME280 SCL
                │         ├── BH1750 SCL
                │         └── OLED SCL
```

> **I2C addresses:** BME280 = 0x76, BH1750 = 0x23, SSD1306 OLED = 0x3C — all different, no conflicts!

### Power Design

```
Solar Panel (5V) ──→ TP4056 ──→ LiPo Battery (3.7V)
                                  │
                              AMS1117-3.3
                                  │
                              3V3 Rail ──→ ESP32 + Sensors + OLED

Battery voltage monitor:
  LiPo (3.0-4.2V) ──[10kΩ]──┬──→ ADC (GPIO36)
                              └──[10kΩ]── GND
  (divides by 2: ADC reads 1.5-2.1V, safe for 3.3V ADC)
```

### Solar Voltage Monitor

```
Solar Panel (0-5V) ──[10kΩ]──┬──→ ADC (GPIO12)
                              └──[10kΩ]── GND
  (divides by 2: max 2.5V to ADC)
```

## Step 2: PCB Layout

Board size: **60mm × 50mm**

```
┌────────────────────────────────────┐
│                                    │
│  [ESP32]          [BME280]        │  ← Sensors away from ESP32 heat!
│                  [BH1750]         │
│                  [OLED header]    │
│                                    │
│  [AMS1117]  [TP4056]             │  ← Power section
│  [C1][C2]   [C3][C4]             │
│  [R1-R4]    [D1][D2]             │
│                                    │
│  [J1 Solar]  [J2 Battery]        │  ← Connectors at bottom edge
│  [SW1 Reset]                      │
│                                    │
└────────────────────────────────────┘
```

### Critical layout rules:

1. **Sensor isolation:** BME280 must be far from ESP32 — ESP32 generates heat that skews temperature readings. Minimum 15mm gap, or cut a slot in the PCB between them.
2. **Power section:** Keep TP4056 and AMS1117 away from sensors (heat again).
3. **Solar panel connector:** Should be accessible from outside an enclosure.
4. **Mounting holes:** 4× M3 holes, one in each corner.

## Step 3: Firmware

```cpp
// weather_station.ino
#include <WiFi.h>
#include <Wire.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define BATTERY_PIN 36
#define SOLAR_PIN 12

// WiFi credentials
const char* ssid = "YOUR_WIFI";
const char* password = "YOUR_PASS";

// ThingSpeak
const char* server = "api.thingspeak.com";
const String apiKey = "YOUR_API_KEY";

Adafruit_BME280 bme;
BH1750 lightMeter;
Adafruit_SSD1306 display(SCREEN_WIDTH, &SCREEN_HEIGHT, &Wire, -1);

float temperature, humidity, pressure, lux;
int batteryPercent;

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);  // SDA, SCL
  
  // Init sensors
  bme.begin(0x76);
  lightMeter.begin();
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  
  // WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED && millis() < 10000) {
    delay(500);
  }
  
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Weather Station v1.0");
  display.println("Connecting...");
  display.display();
  delay(2000);
}

void loop() {
  // Read sensors
  temperature = bme.readTemperature();
  humidity = bme.readHumidity();
  pressure = bme.readPressure() / 100.0F;
  lux = lightMeter.readLightLevel();
  
  // Read battery
  int raw = analogRead(BATTERY_PIN);
  float voltage = raw * 3.3 / 4095.0 * 2.0;  // ×2 for voltage divider
  batteryPercent = map(voltage * 100, 300, 420, 0, 100);
  batteryPercent = constrain(batteryPercent, 0, 100);
  
  // Display on OLED
  display.clearDisplay();
  display.setCursor(0, 0);
  display.setTextSize(1);
  display.printf("Temp: %.1f C\n", temperature);
  display.printf("Hum:  %.1f %%\n", humidity);
  display.printf("Pres: %.0f hPa\n", pressure);
  display.printf("Light: %.0f lx\n", lux);
  display.printf("Batt: %d%%\n", batteryPercent);
  display.printf("WiFi: %s\n", WiFi.status() == WL_CONNECTED ? "OK" : "OFF");
  display.display();
  
  // Upload to ThingSpeak every 60s
  static unsigned long lastUpload = 0;
  if (millis() - lastUpload > 60000) {
    uploadData();
    lastUpload = millis();
  }
  
  delay(5000);  // Read every 5 seconds
}

void uploadData() {
  if (WiFi.status() != WL_CONNECTED) return;
  
  WiFiClient client;
  if (client.connect(server, 80)) {
    String url = "/update?api_key=" + apiKey;
    url += "&field1=" + String(temperature, 1);
    url += "&field2=" + String(humidity, 1);
    url += "&field3=" + String(pressure, 1);
    url += "&field4=" + String(lux, 0);
    url += "&field5=" + String(batteryPercent);
    
    client.print("GET " + url + " HTTP/1.1\r\n");
    client.print("Host: api.thingspeak.com\r\n\r\n");
    client.stop();
    Serial.println("Data uploaded to ThingSpeak");
  }
}
```

## Step 4: Order PCB

```bash
zip -r weather-station-pcb.zip gerbers/
```

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

**5pcs from $2 | Free DRC review | 3-day turnaround**

## Step 5: Assembly

### Solder order:
1. **TP4056 + AMS1117** (power section first)
2. **Passive components** (resistors, capacitors)
3. **ESP32 module** — align carefully, it has castellated pads
4. **Pin headers** for BME280, BH1750, OLED (use female headers for easy sensor swap)
5. **Connectors** (J1, J2) and button
6. **LEDs** (orientation matters!)

### Important assembly notes:
- **ESP32 antenna edge** should overhang the PCB edge (no copper under antenna!)
- **BME280 module** should be mounted on pin headers, not soldered flat — allows airflow
- **Solar connector** should face up toward the panel

## Step 6: Test & Deploy

1. Flash firmware via USB
2. Check serial monitor — should read sensor values
3. Verify ThingSpeak dashboard shows data
4. Mount in weatherproof enclosure (3D print or IP65 box)
5. Point solar panel toward sun
6. Done — real-time weather data from your own station!

---

## 🛒 Order Your PCB

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

**Free DRC review** | **5pcs from $2** | **3-day turnaround**

---

**← [Project 4: Game Controller](../04-game-controller/README.md)**

*Made by [Mayio PCB](https://mayio.cloud) — We teach you to build, you order boards from us. 🤝*
