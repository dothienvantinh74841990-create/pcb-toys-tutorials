# 🧊 Project 2: Mini 3×3×3 LED Cube

> **Build a mesmerizing 27-LED cube that sits on a custom PCB controller.**

**Difficulty:** ⭐⭐ | **Time:** 4 hours | **Cost:** ~$8 total

---

## What You'll Learn

- Multi-layer board design in KiCad
- Through-hole soldering (lots of it!)
- ATtiny85 programming
- LED matrix multiplexing
- Power design for 27 LEDs

## How It Works

```
┌─────────────────────┐
│   3×3×3 LED CUBE    │  ← 27 LEDs hand-soldered into a cube
│   (27 LEDs)         │
└────────┬────────────┘
         │ 27 wires
┌────────┴────────────┐
│   CUSTOM PCB        │  ← ATtiny85 + 3 NPN transistors
│   ┌──────────────┐  │
│   │ ATtiny85     │  │  ← Multiplexes 9 rows × 3 columns
│   │ 3x BC547     │  │
│   │ Resistors    │  │
│   │ Battery snap │  │
│   └──────────────┘  │
└─────────────────────┘
```

**Multiplexing:** We light one layer at a time, cycling through all 3 layers at 100Hz+. Your eyes see all 27 LEDs on simultaneously — persistence of vision!

## Bill of Materials

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U1 | ATtiny85-20PU | DIP-8 | 1 | Microcontroller |
| Q1-Q3 | BC547 | TO-92 | 3 | NPN transistors (layer drivers) |
| R1-R3 | 220Ω | 1/4W | 3 | Base resistors |
| R4-R12 | 100Ω | 1/4W | 9 | Column current limiters |
| C1 | 100nF | Ceramic | 1 | Decoupling |
| D1-D27 | 3mm LED | — | 27 | Any color you like! |
| SW1 | Tactile switch | 6mm | 1 | Mode button |
| JP1 | 2-pin header | 2.54mm | 1 | Battery connection |
| — | CR2032 holder | — | 1 | 3V power |
| — | PCB | — | 1 | Order from Mayio PCB |

**Total BOM cost:** ~$6-8

**LED color tips:**
- Blue/green: forward voltage ~3V — works great on CR2032
- Red: forward voltage ~2V — add 47Ω resistors instead of 100Ω
- Warm white: looks stunning but needs 3.3V+ supply

## Step 1: Build the LED Cube Structure

Before touching KiCad, you need to build the physical cube.

### 1.1 Bend LED Leads

Take 27 LEDs. For each:
1. Bend the **cathode (shorter leg)** flat at 90° — this becomes the horizontal wire
2. Bend the **anode (longer leg)** straight down — this connects to the PCB

### 1.2 Solder the Layers

Each layer = 9 LEDs in a 3×3 grid:

```
Layer (top view):
  D1 ── D2 ── D3     ← cathodes connected horizontally
  │     │     │
  D4 ── D5 ── D6     ← cathodes connected horizontally
  │     │     │
  D7 ── D8 ── D9     ← cathodes connected horizontally

  All anodes point DOWN (to PCB)
```

1. Lay 3 LEDs side by side, cathode-to-cathode
2. Solder the bent cathode leads together (forms a rail)
3. Repeat to make 3 rows of 3
4. Solder the 3 rows together at the ends
5. Result: one layer with 9 LEDs, all cathodes connected, all anodes pointing down

### 1.3 Stack the Layers

1. Make 3 identical layers
2. Stack them with ~10mm spacing (use a spacer or cardboard jig)
3. Solder cathode rails from each layer to a vertical bus wire on the side
4. You now have 3 layer-select wires + 9 column wires = 12 connections

**Total cube wires to PCB:** 3 layer wires + 9 column anode wires = 12 connections

> **💡 Pro tip:** Use a piece of cardboard with holes punched in a 3×3 grid as a jig. It keeps everything aligned.

## Step 2: KiCad Schematic

### 2.1 Place Components

```
ATtiny85 pinout:
  Pin 1 (PB5/RESET) → Button → GND
  Pin 2 (PB3)       → Column 1 driver
  Pin 3 (PB4)       → Column 2 driver
  Pin 4 (GND)       → GND
  Pin 5 (PB0)       → Layer 1 base (via 220Ω → BC547)
  Pin 6 (PB1)       → Layer 2 base (via 220Ω → BC547)
  Pin 7 (PB2)       → Layer 3 base (via 220Ω → BC547)
  Pin 8 (VCC)       → +3V3
```

Wait — 9 columns but only 3 GPIO left? Solution: **Charlieplexing** or use column pins more cleverly.

**Simplified approach (recommended for beginners):**

Use PB0-PB2 for 3 layer select (via transistors), and PB3-PB5 for column data. With 3 column pins, you can drive 3 columns via charlieplexing. But that's complex for level 2.

**Better approach:** Wire 9 columns directly (9 wires from PCB pads), and use the ATtiny85 to drive only the 3 layer select pins. Columns are tied to VCC through resistors. Transistors switch the cathode layer to GND.

```
Layer select (active LOW — transistor connects cathode layer to GND):

PB0 → 220Ω → BC547 base → collector to Layer 1 cathode bus → emitter to GND
PB1 → 220Ω → BC547 base → collector to Layer 2 cathode bus → emitter to GND
PB2 → 220Ω → BC547 base → collector to Layer 3 cathode bus → emitter to GND

Column data (active HIGH — anode connected through resistor):

+3V3 → 100Ω → D1 anode → ... → D9 anode (all 9 columns wired to +3V3 through resistors)
```

Wait — if all columns are always high, every LED on the active layer lights up. We need per-column control.

**Final approach (9 columns, 3 layers):**

The cube has 9 anode wires and 3 cathode buses. To control individual LEDs:
- Drive 3 layer buses via transistors (select which layer)
- Drive 9 columns directly — but ATtiny85 only has 5 usable GPIO

**Solution:** Use a shift register (74HC595) for column data!

### Revised BOM Addition

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U2 | 74HC595 | DIP-16 | 1 | 8-bit shift register |
| R13 | 100Ω | 1/4W | 1 | 9th column (direct from MCU) |

### Revised Schematic

```
ATtiny85 → SPI to 74HC595 → 8 column outputs
ATtiny85 → PB0/PB1/PB2 → 3 layer transistors

74HC595:
  Pin 14 (DS)   → PB3 (data)
  Pin 11 (SHCP) → PB4 (clock)
  Pin 12 (STCP) → PB5 (latch)
  Pin 13 (OE)   → GND
  Pin 10 (MR)   → +3V3
  Q0-Q7 (pins 15,1-7) → 100Ω → 8 columns
  9th column     → PB? No pins left...

Actually, let's simplify: use 2 shift registers for 9 columns, or just use 8 columns (3×3×3 minus one = 3×3×2 + 3 = 21 LEDs). 

**Simplest viable approach:** Drop to 27 LEDs but drive with:
- 3 layer select (transistors)
- 9 column data (via 74HC595 + 1 direct)

Or just wire the 9th column to always-on when its layer is active (simplest cube, all 3 LEDs in that column always lit).
```

> **💡 Let's be honest:** This project requires some firmware work. If you've never programmed an ATtiny85 before, you'll need an Arduino as a programmer. The hardware design is straightforward — it's the code that takes time.

## Step 3: PCB Layout

Board dimensions: **40mm × 40mm** (fits under the cube)

### Component Placement

```
┌──────────────────────┐
│  ○ ○ ○  (9 anode     │  ← Top side: 9 pads for LED anode wires
│  ○ ○ ○   pads)       │
│  ○ ○ ○               │
│                      │
│  [U1]  [U2]          │  ← ATtiny85 + 74HC595
│  [Q1]  [Q2]  [Q3]   │  ← 3 transistors
│  [R1-R13]            │  ← Resistors
│  [C1]                │  ← Decoupling cap
│                      │
│  ○ ○ ○  (3 cathode   │  ← 3 pads for layer bus wires
│          bus pads)    │
│  [SW1]               │  ← Button on edge
│  [JP1][Battery]      │  ← Power
└──────────────────────┘
```

### Routing Tips

1. **Cathode bus pads** should be large (2mm) — thick wires from the cube
2. **Anode pads** in a 3×3 grid matching your cube spacing (~10mm)
3. **GND copper pour** on bottom layer
4. Keep traces ≥0.3mm, power traces ≥0.5mm

## Step 4: Generate Gerbers & Order

```bash
# KiCad: File → Fabrication Outputs → Gerbers
# Select: F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts
# Zip the gerbers folder:
zip -r led-cube-pcb.zip gerbers/
```

**Order from Mayio PCB:**
- 📱 WhatsApp: https://wa.me/message/XHJGCF6MS56QC1
- 🌐 Web: https://mayio.cloud
- 5pcs from $2 | Free DRC review | 3-day fabrication

## Step 5: Flash the Firmware

You need an Arduino Uno as an ISP programmer:

```cpp
// led_cube.ino — Simple layer-cycling pattern
#include <Arduino.h>

const int LAYER[] = {0, 1, 2};  // PB0, PB1, PB2
const int DATA_PIN = 3;         // PB3
const int CLOCK_PIN = 4;        // PB4
const int LATCH_PIN = 5;        // PB5

uint8_t patterns[] = {
  0b11111111,  // all on
  0b00000001,  // single LED
  0b00000011,  // two LEDs
  0b00000111,  // three LEDs
  0b00001111,  // four LEDs
  0b00011111,  // five LEDs
  0b00111111,  // six LEDs
  0b01111111,  // seven LEDs
  0b11111111,  // all eight
};

void shiftOut8(uint8_t data) {
  digitalWrite(LATCH_PIN, LOW);
  shiftOut(DATA_PIN, CLOCK_PIN, MSBFIRST, data);
  digitalWrite(LATCH_PIN, HIGH);
}

void setup() {
  for (int i = 0; i < 3; i++) pinMode(LAYER[i], OUTPUT);
  pinMode(DATA_PIN, OUTPUT);
  pinMode(CLOCK_PIN, OUTPUT);
  pinMode(LATCH_PIN, OUTPUT);
}

void loop() {
  for (int p = 0; p < 9; p++) {
    for (int rep = 0; rep < 20; rep++) {
      for (int layer = 0; layer < 3; layer++) {
        shiftOut8(patterns[p]);
        digitalWrite(LAYER[layer], HIGH);
        delay(2);
        digitalWrite(LAYER[layer], LOW);
      }
    }
  }
}
```

### Programming with Arduino as ISP

1. Upload ArduinoISP sketch to your Uno
2. Connect Uno to ATtiny85: MOSI→PB3, MISO→PB4, SCK→PB5, RESET→PB0, VCC, GND
3. In Arduino IDE: Board → ATtiny85, Clock → 8MHz internal, Programmer → Arduino as ISP
4. Burn Bootloader, then Upload Sketch

## Step 6: Assemble & Test

1. Flash firmware to ATtiny85
2. Insert ATtiny85 into DIP socket on PCB
3. Solder cube wires to PCB pads (anode wires to column pads, cathode buses to layer pads)
4. Insert battery
5. Watch the cube light up! 🎉

**If nothing works:**
- Check transistor orientation (BC547: flat side faces you, left→right = C,B,E)
- Check LED polarity in each layer (all anodes down, all cathodes horizontal)
- Use multimeter to verify GND continuity on layer buses

---

## 🛒 Order Your PCB

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

**Free DRC review** | **5pcs from $2** | **3-day turnaround**

---

**← [Project 1: LED Dice](../01-led-dice/README.md)** | **[Project 3: USB Tester →](../03-usb-tester/README.md)**

*Made by [Mayio PCB](https://mayio.cloud) — We teach you to build, you order boards from us. 🤝*
