# 🎮 Project 4: PCB Game Controller

> **Build a USB gamepad from scratch — custom PCB, ESP32-S3, analog sticks, and tactile buttons.**

**Difficulty:** ⭐⭐⭐ | **Time:** 6 hours | **Cost:** ~$12 total

---

## What You'll Learn

- Complex board routing (4-layer recommended)
- ESP32-S3 USB HID programming
- Analog stick integration (dual-axis potentiometers)
- USB-C connector soldering
- Gamepad protocol (HID descriptor)

## How It Works

```
┌─────────────────────────────────────────┐
│            PCB GAME CONTROLLER          │
│                                         │
│   [L1]                    [R1]          │
│                                         │
│      [D-Pad]        [ABXY buttons]     │
│        ↑↓←→          A  B  X  Y        │
│                                         │
│   [L-Stick]            [R-Stick]       │
│   (analog)             (analog)        │
│                                         │
│         [START]    [SELECT]             │
│         [HOME]                         │
│                                         │
│            ┌──────────┐                 │
│            │ ESP32-S3 │ ← USB HID      │
│            │          │   gamepad       │
│            └──────────┘                 │
│              [USB-C]                    │
└─────────────────────────────────────────┘
         │
    USB HID → PC recognizes as
    standard game controller
```

**ESP32-S3** has native USB — it shows up as a standard HID gamepad. No drivers needed on Windows/Mac/Linux.

## Bill of Materials

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U1 | ESP32-S3-WROOM-1 | Module | 1 | With USB, 8MB Flash |
| JS1 | Analog joystick | 2-axis | 2 | ALPS RKJXV series or cheap modules |
| SW1-SW12 | Tactile switch | 6mm | 12 | D-Pad(4) + ABXY(4) + L1/R1(2) + Start/Select(2) |
| R1-R12 | 10kΩ | 0805 | 12 | Pull-up resistors for buttons |
| R13-R14 | 100Ω | 0805 | 2 | USB data line protection |
| C1-C4 | 100nF | 0805 | 4 | Decoupling caps |
| C5 | 10μF | 0805 | 1 | Bulk cap |
| D1 | WS2812B | 5050 | 1 | Status LED (optional) |
| J1 | USB-C 16pin | SMD | 1 | USB connector |
| — | PCB (2-layer OK) | — | 1 | Order from Mayio PCB |

**Total BOM cost:** ~$10-15 (joysticks are the priciest part)

## Step 1: Schematic

### ESP32-S3 Connections

```
ESP32-S3 GPIO mapping:
  GPIO 0  → Button A (pull-up)
  GPIO 1  → Button B
  GPIO 2  → Button X
  GPIO 3  → Button Y
  GPIO 4  → D-Pad Up
  GPIO 5  → D-Pad Down
  GPIO 6  → D-Pad Left
  GPIO 7  → D-Pad Right
  GPIO 8  → L1 shoulder button
  GPIO 9  → R1 shoulder button
  GPIO 10 → Start button
  GPIO 11 → Select button
  GPIO 12 → L-Stick X (ADC)
  GPIO 13 → L-Stick Y (ADC)
  GPIO 14 → R-Stick X (ADC)
  GPIO 15 → R-Stick Y (ADC)
  GPIO 16 → WS2812B data (optional)
  GPIO 19 → USB D- (native USB)
  GPIO 20 → USB D+ (native USB)
```

### Button Wiring

```
3V3 ──[10kΩ]──┬──→ GPIO
               │
            [Button]
               │
              GND

When button pressed: GPIO reads LOW
When released: GPIO reads HIGH (pulled up by 10kΩ)
```

### Joystick Wiring

```
3V3 ──→ Joystick VCC
GND ──→ Joystick GND
Joystick VRx ──→ GPIO 12 (ADC1_CH5)
Joystick VRy ──→ GPIO 13 (ADC1_CH6)
Joystick SW   ──→ GPIO 14 (optional, stick press)
```

Each joystick has two potentiometers (X and Y axes). ADC reads 0-3.3V, center position = ~1.65V.

### USB-C Connection

```
USB-C Pin 1  (VBUS) → 5V (feed to ESP32 5V pin)
USB-C Pin 2  (D-)   → GPIO 19 (D-)
USB-C Pin 3  (D+)   → GPIO 20 (D+)
USB-C Pin 4  (CC1)  → 5.1kΩ → GND (device mode)
USB-C Pin 5  (GND)  → GND
USB-C Pin 9  (D+)   → GPIO 20 (redundant, USB-C has 2 rows)
USB-C Pin 10 (D-)   → GPIO 19
USB-C Pin 12 (CC2)  → 5.1kΩ → GND
USB-C Pin 16 (VBUS) → 5V
```

> **⚠️ USB-C CC resistors are critical!** Without 5.1kΩ pulldowns on CC1 and CC2, the host won't supply power. This is the #1 USB-C design mistake.

## Step 2: PCB Layout

Board size: **140mm × 80mm** (standard gamepad shape)

```
┌──────────────────────────────────────────┐
│                                          │
│  (L1)                          (R1)      │
│                                          │
│     D-Pad          ┌──────┐   A B X Y    │
│     ↑↓←→           │ESP32 │              │
│                    │ S3   │              │
│  ┌──────┐          └──────┘  ┌──────┐    │
│  │L-Stk │                    │R-Stk│    │
│  └──────┘                    └──────┘    │
│                                          │
│              (START)  (SELECT)           │
│                                          │
│              ══[USB-C]══                 │
└──────────────────────────────────────────┘
```

### Routing tips:

1. **Joystick analog traces:** Keep away from digital signals (buttons). Route on inner layer if using 4-layer board.
2. **USB traces:** Length-match D+/D- (within 5mm). Keep short and straight.
3. **Button matrix:** All buttons share a common GND. Individual GPIO connections are straightforward.
4. **Mounting holes:** 4× M3 holes at corners for standoffs/enclosure.

## Step 3: Firmware

```cpp
// game_controller.ino — ESP32-S3 USB HID Gamepad
#include <USB.h>
#include <USBHIDGamepad.h>

USBHIDGamepad gamepad;

#define NUM_BUTTONS 12
const int buttonPins[NUM_BUTTONS] = {0,1,2,3,4,5,6,7,8,9,10,11};
const int joyLX = 12, joyLY = 13;
const int joyRX = 14, joyRY = 15;

void setup() {
  for (int i = 0; i < NUM_BUTTONS; i++) {
    pinMode(buttonPins[i], INPUT_PULLUP);
  }
  USB.begin();
  gamepad.begin();
}

void loop() {
  // Read joysticks (12-bit ADC, center ~2048)
  int lx = analogRead(joyLX);
  int ly = analogRead(joyLY);
  int rx = analogRead(joyRX);
  int ry = analogRead(joyRY);
  
  // Convert to -32767..+32767
  int16_t x1 = map(lx, 0, 4095, -32767, 32767);
  int16_t y1 = map(ly, 0, 4095, -32767, 32767);
  int16_t x2 = map(rx, 0, 4095, -32767, 32767);
  int16_t y2 = map(ry, 0, 4095, -32767, 32767);
  
  // Read buttons (active LOW)
  uint16_t buttons = 0;
  for (int i = 0; i < NUM_BUTTONS; i++) {
    if (!digitalRead(buttonPins[i])) {
      buttons |= (1 << i);
    }
  }
  
  // Send HID report
  gamepad.sendReport(x1, y1, x2, y2, buttons, 0);
  delay(10);
}
```

### Setup Arduino IDE for ESP32-S3

1. Add board URL: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
2. Board → ESP32 Arduino → ESP32S3 Dev Module
3. USB Mode → "TinyUSB" (not "USB-OTG")
4. Upload using built-in USB (no external programmer needed!)

## Step 4: Order PCB

```bash
zip -r game-controller-pcb.zip gerbers/
```

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

**5pcs from $2 | Free DRC review**

## Step 5: Assemble & Test

1. Flash firmware via USB
2. Solder USB-C connector first (hardest part!)
3. Solder ESP32 module
4. Solder joysticks (align carefully with PCB cutouts)
5. Solder all 12 buttons
6. Plug in USB — PC should detect "USB Game Controller"
7. Test in Windows Game Controller settings or a game!

**Troubleshooting:**
- PC doesn't detect: Check CC1/CC2 5.1kΩ pulldowns on USB-C
- Joystick drift: Calibrate in software (center offset)
- Button not working: Check pull-up resistor and solder joint

---

## 🛒 Order Your PCB

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

---

**← [Project 3: USB Tester](../03-usb-tester/README.md)** | **[Project 5: Weather Station →](../05-weather-station/README.md)**

*Made by [Mayio PCB](https://mayio.cloud) — We teach you to build, you order boards from us. 🤝*
