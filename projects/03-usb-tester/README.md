# 🔧 Project 3: USB Power Tester

> **Measure voltage and current from any USB port — a practical tool you build yourself.**

**Difficulty:** ⭐⭐ | **Time:** 3 hours | **Cost:** ~$6 total

---

## What You'll Learn

- SMD soldering (0805 components)
- ADC (analog-to-digital) circuits
- OLED display integration
- USB-A pass-through design
- Current sensing with shunt resistors

## How It Works

```
USB IN ──→ ┌──────────────┐ ──→ USB OUT
 (5V)      │  CURRENT     │      (5V passthrough)
           │  SENSE       │
           │  ┌───────┐   │
  IN+ ─────┤─▶│ ACS712│───┤──── ADC → ATtiny85 → OLED Display
           │  │ or    │   │
  Rshunt ──┤  │ shunt │   │     Shows: V, I, P (watts), mAh
           │  └───────┘   │
           │  ATtiny85    │
           │  0.96" OLED  │
           └──────────────┘
```

**Two ways to measure current:**

1. **Shunt resistor (simple):** Small resistor (0.1Ω) in series. Measure voltage drop across it. V=IR → I=V/R. Cheap, simple, accurate enough.
2. **ACS712 (advanced):** Hall-effect current sensor. Galvanically isolated. More accurate but pricier.

**We'll use shunt resistor** — cheaper, simpler, great for learning.

## Bill of Materials

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U1 | ATtiny85-20PU | DIP-8 | 1 | Microcontroller |
| U2 | SSD1306 OLED | I2C 0.96" | 1 | Display module |
| R1 | 0.1Ω 1% | 2512 | 1 | Current shunt (5W) |
| R2 | 10kΩ | 0805 | 1 | Voltage divider top |
| R3 | 10kΩ | 0805 | 1 | Voltage divider bottom |
| R4 | 1kΩ | 0805 | 2 | I2C pull-ups |
| C1 | 100nF | 0805 | 1 | Decoupling |
| C2 | 10μF | 0805 | 1 | Bulk cap |
| J1 | USB-A Male | Through-hole | 1 | Input |
| J2 | USB-A Female | Through-hole | 1 | Output (passthrough) |
| SW1 | Tactile switch | 6mm | 1 | Mode/hold button |
| — | PCB | — | 1 | Order from Mayio PCB |

**Total BOM cost:** ~$5-7

> **Shunt resistor tip:** 0.1Ω at 1A = 0.1V drop = easy to measure. At 2A max = 0.2V drop, still well within ADC range.

## Step 1: Schematic

### USB Passthrough

```
USB-A Male (Input):          USB-A Female (Output):
  Pin 1 (VCC/5V) ────┬──── Pin 1 (VCC/5V)
                      │
                    [R1 0.1Ω]  ← shunt resistor
                      │
  Pin 4 (GND) ───────┴──── Pin 4 (GND)
  Pin 2 (D-) ──────────── Pin 2 (D-)
  Pin 3 (D+) ──────────── Pin 3 (D+)
```

### Voltage Divider (5V → 2.5V for ADC)

```
5V (after shunt) ──[R2 10kΩ]──┬──[R3 10kΩ]── GND
                               │
                          → ATtiny85 PB4 (ADC2)
```

ADC reads 0-5V but ATtiny85 is powered at 5V from USB, so we can actually read 5V directly on the ADC pin! Skip the voltage divider — ATtiny85 ADC supports VCC as reference.

**Simplified:**
```
5V (after shunt) ──────────────→ ATtiny85 PB4 (ADC2)
                                   (no divider needed)
```

### Current Sensing

```
5V input ──[R1 0.1Ω]── 5V output
              │
         Voltage across R1 = I × 0.1Ω
              │
         ATtiny85 PB3 (ADC3) measures this
```

Wait — we need to measure the voltage *across* the shunt, not one end. The ATtiny85 ADC measures voltage relative to GND, not differential.

**Solution:** Use two ADC pins — measure voltage before shunt (PB4) and after shunt (PB3):

```
5V input ──→ PB4 (ADC voltage) ──[R1 0.1Ω]──→ PB3 (ADC current sense)
                                                    │
5V output ←────────────────────────────────────────┘
```

Current = (V_pb4 - V_pb3) / 0.1Ω

### OLED Connection (I2C)

```
ATtiny85:
  PB0 (SDA) → OLED SDA + 1kΩ pull-up to VCC
  PB1 (SCL) → OLED SCL + 1kΩ pull-up to VCC
  PB2 (button) → SW1 → GND
  VCC → OLED VCC
  GND → OLED GND
```

> **💡 Note:** ATtiny85 doesn't have hardware I2C. Use software I2C (TinyWireM library).

## Step 2: PCB Layout

Board size: **40mm × 25mm** (USB stick form factor)

```
┌──────────────────────────────────┐
│                                  │
│  [USB-A Male]   [R1 shunt]   [USB-A Female]  ← Top edge: USB passthrough
│                                  │
│  [ATtiny85]     [OLED header]   ← Center: MCU + display connector
│  [R2][R3][R4]                   │
│  [C1][C2]                       │
│  [SW1]                          │
│                                  │
└──────────────────────────────────┘
```

### Critical routing:

1. **Current path** (USB VCC through shunt to output): use **thick traces** ≥1mm, or better: use copper pour
2. **Shunt resistor** should have wide pads for thermal management
3. **Signal traces** (I2C, ADC): 0.25mm is fine
4. Keep the board narrow enough to fit as a USB stick

## Step 3: Firmware

```cpp
// usb_tester.ino
#include <TinyWireM.h>
#include <SSD1306_tiny.h>

#define SHUNT 0.1  // ohms
#define V_PIN A2   // PB4 = ADC2
#define I_PIN A3   // PB3 = ADC3

SSD1306 display(0x3C);

void setup() {
  TinyWireM.begin();
  display.init();
  display.clear();
  display.drawString(0, 0, "USB Tester v1.0");
  display.display();
  delay(1000);
}

void loop() {
  // Read voltages
  int v_raw = analogRead(V_PIN);
  int i_raw = analogRead(I_PIN);
  
  // Convert to actual values
  float v_out = v_raw * 5.0 / 1023.0;
  float v_sense = i_raw * 5.0 / 1023.0;
  float voltage = v_out;  // USB voltage
  float current = (v_out - v_sense) / SHUNT;
  float power = voltage * current;
  
  // Display
  display.clear();
  display.drawString(0, 0,  "USB Power Tester");
  display.drawString(0, 16, "V: " + String(voltage, 2) + " V");
  display.drawString(0, 32, "I: " + String(current, 2) + " A");
  display.drawString(0, 48, "P: " + String(power, 2) + " W");
  display.display();
  
  delay(200);
}
```

## Step 4: Order PCB

```bash
zip -r usb-tester-pcb.zip gerbers/
```

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

**5pcs from $2 | Free DRC review | 3-day turnaround**

## Step 5: Assemble

Solder order:
1. **SMD components first** (R1-R4, C1-C2) — use solder paste + hot air, or fine-tip iron
2. **USB connectors** (J1, J2) — align carefully, they bear mechanical stress
3. **OLED header pins** — for easy OLED module attachment
4. **ATtiny85 socket** (optional) — or solder directly
5. **Button** (SW1)

> **SMD soldering tip:** Apply solder to one pad first, place component with tweezers, reflow that pad. Then solder the other pad. Don't try to solder both pads simultaneously.

## Step 6: Test

1. Plug into USB power source (charger, laptop)
2. Plug a device into the output (phone, LED strip)
3. Readings should show ~5V and the current draw of your device
4. Press button to hold/peak readings

---

## 🛒 Order Your PCB

📱 **WhatsApp:** https://wa.me/message/XHJGCF6MS56QC1
🌐 **Web:** https://mayio.cloud

---

**← [Project 2: LED Cube](../02-led-cube/README.md)** | **[Project 4: Game Controller →](../04-game-controller/README.md)**

*Made by [Mayio PCB](https://mayio.cloud) — We teach you to build, you order boards from us. 🤝*
