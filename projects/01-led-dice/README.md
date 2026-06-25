# 🎲 Project 1: LED Electronic Dice

> **Your first PCB!** Build a 6-sided electronic dice that rolls LEDs when you press a button.

**Difficulty:** ⭐ | **Time:** 2 hours | **Cost:** ~$5 (board + components)

![LED Dice concept](../../assets/led-dice-concept.png)

---

## What You'll Learn

- KiCad schematic capture (placing components, wiring)
- KiCad PCB layout (footprints, routing, copper pours)
- Generating Gerber files for manufacturing
- Soldering through-hole components
- Basic digital logic (555 timer + counter)

## Bill of Materials

| Component | Value | Package | Qty | Notes |
|-----------|-------|---------|-----|-------|
| U1 | NE555P | DIP-8 | 1 | Timer IC |
| U2 | CD4017BE | DIP-16 | 1 | Decade counter |
| R1 | 10kΩ | 1/4W | 1 | Pull-up |
| R2 | 1kΩ | 1/4W | 1 | LED current limiter |
| C1 | 100nF | Ceramic | 1 | Decoupling |
| C2 | 10μF | Electrolytic | 1 | Timing |
| D1-D6 | Red LED | 3mm | 6 | Dice faces |
| SW1 | Tactile switch | 6mm | 1 | Roll button |
| JP1 | 2-pin header | 2.54mm | 1 | Battery connector |
| — | CR2032 | Battery holder | 1 | 3V power |
| — | PCB | — | 1 | Order from Mayio PCB |

**Total BOM cost:** ~$3-4 (buy from LCSC, Digikey, or Mouser)

## How It Works

```
┌─────────┐     ┌──────────┐     ┌──────────┐
│  555     │────▶│ CD4017   │────▶│ LEDs D1-6│
│  Timer   │     │ Counter  │     │ (dice    │
│  (clock) │     │ (1-of-6) │     │  faces)  │
└────┬─────┘     └──────────┘     └──────────┘
     │
  [Button] → Press to start clock
  [3V]      → Power from CR2032
```

**The 555 timer** generates clock pulses when the button is held.
**The CD4017** is a decade counter — it cycles through 10 outputs, one at a time.
We wire only outputs 0-5 (6 sides of a die) and loop output 6 back to reset.

When you release the button, the counter stops — that's your "roll."

## Step 1: Schematic in KiCad

### 1.1 Create a New Project

1. Open KiCad 8+
2. File → New Project → Name it `led-dice`
3. Double-click `led-dice.kicad_sch` to open the schematic editor

### 1.2 Place Components

Press `A` to open the symbol library. Search and place:

- `NE555` (from `Timer` library)
- `CD4017` (from `Counter` library)
- 6x `LED` (from `Device` library)
- 2x `R` (resistor)
- 2x `C` (capacitor)
- 1x `SW_Push` (pushbutton)
- 1x `PWR_FLAG` and `+3V3`, `GND` power symbols

### 1.3 Wire the Circuit

**555 Timer connections:**
```
Pin 1 (GND)    → GND
Pin 2 (TRIG)   → Pin 6 (THR)
Pin 3 (OUT)    → Pin 14 (CLK) of CD4017
Pin 4 (RESET)  → +3V3
Pin 5 (CTRL)   → 100nF cap → GND
Pin 6 (THR)    → Pin 2 + 10kΩ pull-up → +3V3
Pin 7 (DISCH)  → 10kΩ → +3V3
Pin 8 (VCC)    → +3V3
```

**Button:** Between Pin 2 of 555 and GND (active low — pressing connects to ground, starting oscillation)

**CD4017 connections:**
```
Pin 16 (VDD)  → +3V3
Pin 8 (VSS)   → GND
Pin 14 (CLK)  → Pin 3 of 555
Pin 13 (EN)   → GND (always enabled)
Pin 15 (RST)  → Pin 6 output (Q6) — resets after 6 counts
Pin 3 (Q0)    → LED1 → 1kΩ → GND
Pin 2 (Q1)    → LED2 → 1kΩ → GND
Pin 4 (Q2)    → LED3 → 1kΩ → GND
Pin 7 (Q3)    → LED4 → 1kΩ → GND
Pin 10 (Q4)   → LED5 → 1kΩ → GND
Pin 1 (Q5)    → LED6 → 1kΩ → GND
```

> **💡 Tip:** Use power flags (PWR_FLAG) on both VCC and GND nets so KiCad's ERC doesn't complain.

### 1.4 Run ERC (Electrical Rules Check)

Click the ✅ icon. Fix any errors before proceeding.

**Expected:** 0 errors, maybe a few warnings (those are OK).

## Step 2: PCB Layout

### 2.1 Generate Netlist

In the schematic editor: Tools → Update PCB from Schematic (F8).

### 2.2 Define Board Outline

In the PCB editor:
1. Select the `Edge.Cuts` layer
2. Draw a circle ~35mm diameter (dice shape!)
3. Place components inside the circle

### 2.3 Place Components

Arrange in a logical pattern:
- **Center:** CD4017 (the main IC)
- **Top:** 555 timer
- **Bottom:** Battery holder
- **Perimeter:** 6 LEDs arranged in a circle (like dice dots!)
- **Edge:** Button — accessible from outside

### 2.4 Route Traces

1. Set trace width to **0.3mm** for signals, **0.5mm** for power
2. Route each LED from its CD4017 output pin
3. Route power (+3V3 and GND) traces wider
4. Use `B` to fill the GND zone (copper pour)

### 2.5 Add Silkscreen

Add fun silkscreen text:
- "🎲 LED DICE v1.0"
- "mayio.cloud" (small, bottom edge)
- Number labels near each LED (1-6)

### 2.6 Run DRC (Design Rules Check)

Click the ✅ icon. **Must be 0 errors** before generating Gerbers.

## Step 3: Generate Gerber Files

### 3.1 Plot Gerbers

1. File → Fabrication Outputs → Gerbers (.gbr)
2. Select all layers: F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts
3. Output directory: `gerbers/`
4. Click Plot

### 3.2 Generate Drill Files

1. File → Fabrication Outputs → Drill Files (.drl)
2. Output directory: `gerbers/`
3. Click Generate Drill File

### 3.3 Zip and Order

```bash
cd led-dice/
zip -r led-dice-gerbers.zip gerbers/
```

**Order from Mayio PCB:**
1. Go to [mayio.cloud](https://mayio.cloud) or WhatsApp: https://wa.me/message/XHJGCF6MS56QC1
2. Send the Gerber zip
3. Get 5pcs for ~$2 (2-layer, 100×100mm board)
4. Free DRC review included — we'll check your files before production
5. 3-day fabrication + worldwide shipping

## Step 4: Solder and Assemble

### Order of soldering (low to high):

1. **IC sockets** (U1, U2) — flat, solder first
2. **Resistors** (R1, R2) — bend leads, insert, solder
3. **Ceramic capacitor** (C1) — no polarity
4. **LEDs** (D1-D6) — **long leg = anode (+)**, check polarity!
5. **Electrolytic capacitor** (C2) — **stripe = negative side**
6. **Battery holder** — last, it's the tallest

### Soldering tips:
- Heat the pad AND the lead for 2-3 seconds
- Apply solder to the junction, not the iron
- Good joint = shiny, cone-shaped
- Bad joint = dull, blobby = reheat and add flux

## Step 5: Test!

1. Insert CR2032 battery (positive side up)
2. Press the button — LEDs should cycle rapidly
3. Release — one LED stays lit = your roll!
4. Press again for a new roll

**If nothing works:**
- Check battery polarity
- Check LED polarity (long leg = +)
- Check IC orientation (notch/dot = pin 1)
- Use multimeter to check for shorts between VCC and GND

---

## 🛒 Order Your PCB

Ready to make this real? Send your Gerbers to:

📱 **WhatsApp:** [https://wa.me/message/XHJGCF6MS56QC1](https://wa.me/message/XHJGCF6MS56QC1)
🌐 **Web:** [https://mayio.cloud](https://mayio.cloud)

**Free DRC review** — we check your files before manufacturing.
**5pcs from $2** — Shenzhen direct, 3-day turnaround.

---

**Next:** [Project 2: Mini 3×3×3 LED Cube →](../02-led-cube/README.md)

*Made by [Mayio PCB](https://mayio.cloud) — We teach you to build, you order boards from us. 🤝*
