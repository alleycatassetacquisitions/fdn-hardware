# IS31FL3236A-QFLS2-TR — pins

Source: `datasheets/extracted/IS31FL3236A-QFLS2-TR/tables/page-03-is31fl3236a-pin-description.yaml` (QFN-44 column). The imported symbol numbers the exposed pad as pin 45 (as in the PDN netlist). The 36 outputs are one group.

## Pin table

| Pin (QFN-44) | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 43, 44 | OUT1, OUT2 | current sink | LED channels 1–2 | LED cathodes | see "LED sinks" |
| 1–16 | OUT3–OUT18 | current sink | LED channels 3–18 | LED cathodes | — |
| 18–35 | OUT19–OUT36 | current sink | LED channels 19–36 | LED cathodes or NC | — |
| 17, 39 | GND | ground | ground | GND pour | both pins to GND |
| 45 (EP) | Thermal pad | ground | heat path + ground | GND pour with vias | "Connect to GND" |
| 38 | VCC | power in | supply 2.7–5.5 V | VCC decoupling (100 nF close, 1 µF, bulk) | — |
| 40 | R_EXT | analog | sets IMAX for all channels (pin sits at VEXT 1.3 V) | **REXT 3.3 kΩ to GND** | **must not float** (no defined current) |
| 36 | SDB | digital in | shutdown when low; rising edge resets the I²C block | **10 kΩ pull-up to V3V3** (FDN) | **must not float** |
| 37 | AD | digital in | I²C address bits A2:A1 | strap: GND / VCC / SCL / SDA | **must not float** |
| 41 | SDA | open drain I/O | I²C data | none on the satellite (pull-up on central) | — |
| 42 | SCL | digital in | I²C clock | none on the satellite (pull-up on central) | — |

Types: `power in`, `ground`, `current sink`, `digital in`, `open drain`, `analog`.

## Groups

### Power pins

- **VCC (38)** is the only supply pin. Logic and the current sinks run from it. Datasheet Figure 1: 1 µF + 0.1 µF on VCC. The 100 nF goes right at pin 38 to the pad/GND.
- **LED anode rail = VCC rail on both boards** (V3V3). Keep it that way: OUTx abs max is VCC + 0.3 V (`page-05-…absolute-maximum-ratings.yaml`). With anodes on a higher rail than VCC, an off channel floats up toward the anode rail through the LED and exceeds the rating. **Never put anodes on V5V while VCC is on V3V3.**
- All channels switch on together at the PWM edge, so the anode rail sees current steps up to 33 × IOUT on fin-leds. The datasheet warns of MLCC audible hum at 3 kHz and offers 22 kHz (`pages/page-12.md`). Bulk at the anode/VCC node handles the steps; set 4Bh = 0x01 in firmware.
- **GND (17, 39) + EP:** all to one GND pour. EP carries the heat (θJA 32.65 °C/W is for a JEDEC 4-layer board); use a via array under the pad.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| R_EXT (40) | 3.3 kΩ to GND (1 %) | REXT | open: no defined output current. Lower value raises every channel's current (min 2 kΩ = 38 mA) |
| SDB (36) | high | 10 kΩ to V3V3, both boards (`q-led-sdb`) | floating: may sit in shutdown or toggle, and each rising edge resets the I²C block |
| AD (37), pdn-interface | GND (build PDN1, 0x3C) or V3V3 (build PDN2, 0x3F) | 3-pad solder jumper (`design.yaml`) | **unbridged jumper = floating AD = undefined address**, possible clash with the other drivers. See `q-led-ad-jumper` |
| AD (37), fin-leds | tied to SCL (0x3D) | trace to the SCL net at the IC | floating: undefined address |

Input current on SDB/AD is 5 nA typ (`page-05-electrical-…yaml`), so any pull resistor from 10 kΩ to 100 kΩ holds the level. Logic high ≥ 1.4 V, so a 3.3 V pull-up is valid on every VCC from 2.7 to 5.5 V.

**AD jumper on pdn-interface:** the datasheet only allows a hard tie. Options for the schematic: (a) 3-pad jumper with the GND side pre-bridged by a trace (cut and re-bridge for PDN2), or (b) a pull-down to GND plus a 2-pad jumper to V3V3 (closed = 0x3F). Either keeps AD defined on a fresh board. `design.yaml` specifies only "3-pad solder jumper".

### LED sinks (OUT1–OUT36)

- Each OUT is a low-side constant-current sink to the LED cathode. Peak current = IMAX × SL scale (1, 1/2, 1/3, 1/4, register 26h–49h). Average current = peak × PWM/256 (Formula 1, `pages/page-08.md`, `pages/page-09.md`).
- No series resistors: the sink regulates current. The sink needs **headroom VHR** = V_anode − Vf ≥ 0.4 V typ / 0.6 V max at 20 mA (`page-05-electrical-…yaml`); below that the channel delivers less than its set current (dimmer, not damaged).
- **Unused channels:** leave unconnected (PDN U7 OUT22–36 are no-connect), place no-connect flags. LED control default OUT = 0 keeps them off. pdn-interface: OUT13–OUT36 unused (24). fin-leds: OUT34–OUT36 unused (3).
- Peak currents in the datasheet tables are per channel; there is no total-current limit other than thermal (below).

### Channel-to-colour map

**Decided 2026-12-20 (user: copy the PDN LED circuit), `q-led-channel-map` closed.** The NH-Z1921RGBA-SG pinout is **pin 1 = common anode (+), pin 2 = R−, pin 3 = G−, pin 4 = B−** (`datasheets/extracted/NH-Z1921RGBA-SG/pages/page-06.md`). The PDN (U5, LED1–LED12) wires LED k pin 2/3/4 to OUT(3k−2)/OUT(3k−1)/OUT(3k). **Used on both FDN boards (PDN convention, so the PDN firmware map carries over):**

| LED k | R (pin 2) | G (pin 3) | B (pin 4) | PWM regs R/G/B | LED ctrl regs R/G/B |
|-------|-----------|-----------|-----------|----------------|---------------------|
| general | OUT(3k−2) | OUT(3k−1) | OUT(3k) | 0x00 + OUT# | 0x25 + OUT# |
| 1 | OUT1 | OUT2 | OUT3 | 01h/02h/03h | 26h/27h/28h |
| 4 (last on pdn-interface) | OUT10 | OUT11 | OUT12 | 0Ah/0Bh/0Ch | 2Fh/30h/31h |
| 11 (last on fin-leds) | OUT31 | OUT32 | OUT33 | 1Fh/20h/21h | 44h/45h/46h |

LED numbering order along the fins / around the panel is a layout choice; record it in the block file when drawn.

## LED headroom vs the anode rail (critical)

LED: NH-Z1921RGBA-SG, Vf at 25 °C (`datasheets/extracted/NH-Z1921RGBA-SG/tables/page-03-25-electro-optical-characteristics-temperature-25-c.yaml`). Note the test currents differ per colour and are **below** the 10 mA firmware cap, so Vf at 10 mA is higher than these figures for G and B (curve on LED `pages/page-04.md` is an image, value TBD).

Anode rail: V3V3 from the central TPS62933. Assumed window at the satellite 3.2–3.4 V (VFB 0.784–0.816 V from `research/TPS62933DRLR/overview.md`, plus divider tolerance and a few tens of mV cable drop; exact value TBD).

```text
Headroom = V_anode − Vf  ;  needed: ≥ VHR (0.4 V typ, 0.6 V max at 20 mA)

Colour  Vf min/typ/max (test I)   at 3.3 V: typ Vf / max Vf     at 3.2 V (low rail): typ / max
Red     1.8 / 2.1 / 2.5 V (15 mA)  1.2 V / 0.8 V   OK           1.1 V / 0.7 V   OK
Green   2.4 / 2.9 / 3.4 V (8 mA)   0.4 V / −0.1 V  MARGINAL/FAIL 0.3 V / −0.2 V FAIL
Blue    2.4 / 2.9 / 3.4 V (5 mA)   0.4 V / −0.1 V  MARGINAL/FAIL 0.3 V / −0.2 V FAIL
```

- **Red** has margin at any setting.
- **Green and blue** have ≈ 0.4 V with typical parts at their (low) test currents. That equals VHR typ at 20 mA; VHR at 10 mA is not specified (expected lower). A max-Vf part cannot reach its set current at all. Result: dim or uneven green/blue, white goes pink. No damage.
- **The PDN is not proof**: its anodes and VCC sit on the battery SYS rail (net `VCC`, BQ25619 SYS), not on 3.3 V (`pdn-core-hardware/constraints.md`).
- Options (`q-led-headroom`, for `/design-consultant`): (1) keep V3V3, bench-test real LEDs at 10 mA and accept the spread; (2) move **both** VCC and anodes to V5V (VCC 5.5 V max OK, I²C VIH 1.4 V still met from a 3.3 V bus, OUTx ≤ VCC + 0.3 V holds) but dissipation rises sharply (below) and needs a lower IMAX; (3) pick an LED with lower G/B Vf. Do **not** split VCC and anode rails.

## Per-channel power and thermal (critical)

```text
P_channel = (V_anode − Vf) × I_peak × D          (D = PWM/256; voltage across the sink = V_anode − Vf)
P_IC      = VCC × ICC + Σ P_channel               (ICC = 9 mA typ at REXT 3.3 kΩ)
TJ        = TA + P_IC × θJA                        (θJA = 32.65 °C/W, JEDEC 4-layer; a 2-layer board is worse, TBD)

Worst case = lowest Vf (most voltage on the sink), highest rail, full current, D = 1:
  V_anode = 3.4 V, Vf_R = 1.8 V, Vf_G = Vf_B = 2.4 V (min values), I_peak = IMAX = 23 mA
  P_R = 1.6 V × 23 mA = 36.8 mW     P_G = P_B = 1.0 V × 23 mA = 23.0 mW     per LED = 82.8 mW
  VCC × ICC = 3.4 × 9 mA = 31 mW

fin-leds (11 LEDs):        P_IC = 11 × 82.8 + 31 = 0.94 W  → ΔT = 0.94 × 32.65 ≈ 31 °C
pdn-interface (4 LEDs):    P_IC =  4 × 82.8 + 31 = 0.36 W  → ΔT ≈ 12 °C

At the firmware cap (SL = IMAX/2 = 11.5 mA, PWM ≤ 222 → 10 mA average; peak 11.5 mA):
  per LED = (1.6 + 1.0 + 1.0) V × 11.5 mA = 41 mW (×D)  → fin-leds ≤ 0.49 W, ΔT ≤ 16 °C

If VCC + anodes moved to V5V (5.1 V worst, option 2 above), full 23 mA:
  per LED = (3.3 + 2.7 + 2.7) V × 23 mA = 0.20 W → fin-leds 2.2 W, ΔT ≈ 72 °C  → needs REXT ≥ ~6.8 kΩ or a hard SL cap
```

Vf rises with current, so using the min Vf at the low test currents over-estimates dissipation: the figures above are an upper bound. At 3.3 V the IC is thermally comfortable on both boards; thermal shutdown (160 °C) is far away. LED die limit: IF 25 mA DC abs max per die (`…NH-Z1921RGBA-SG/tables/page-03-25-absolute-maximum-ratings…yaml`), IMAX 23 mA is under it with 2 mA margin and an unspecified IMAX spread. LED derating vs ambient is an image (TBD).

**Supply current per board** (VCC + anodes, from V3V3): fin-leds 33 × 23 mA + 9 mA = 0.77 A at the hardware max, 33 × 11.5 + 9 = 0.39 A at SL = IMAX/2 full PWM (`architecture.md` uses 0.33 / 0.76 A, consistent). pdn-interface 12 × 23 + 9 = 0.29 A at the hardware max; the ic-pdn-1/2 pin 2 budget (0.25 A incl. NFC) assumes the 10 mA cap.

## Application circuit decoded

Figure 1, `pages/page-01.md`:

| Component in figure | Pin | Why | FDN |
|---------------------|-----|-----|-----|
| VBattery to VCC and LED anodes | 38, LED anodes | one supply for logic, sinks and LEDs | V3V3 for both (see headroom) |
| 1 µF | VCC (38) | bulk at the IC | kept |
| 0.1 µF | VCC (38) | HF decoupling at the pin | kept |
| 4.7 kΩ × 2 to VDD | SDA, SCL | I²C pull-ups at the MCU | on central only, not on satellites |
| 100 kΩ | SDB (36) | defines SDB when the MCU line is released (PDN: pull-down) | 10 kΩ **pull-up** to V3V3 (no SDB line in the cable) |
| REXT 3.3 kΩ | R_EXT (40) | sets IMAX 23 mA | kept, 1 % |
| AD strap | AD (37) | I²C address | per board, see above |
| LEDs on OUT1–OUT36 | OUTx | common-anode loads | 4 RGB (12 ch) / 11 RGB (33 ch) |

## Path to the next IC

- **pdn-interface:** J1 (S14B-PH, ic-pdn-1/2) pin 2 V3V3 → VCC node (decoupling) → IS31 VCC + 4 LED anodes; pins 13/14 I2C_SDA/SCL straight to pins 41/42 (no series R or pull-ups here per `design.yaml`); pins 3/8 GND. Back on central: I²C to module GPIO12/13 with the single pull-up set.
- **fin-leds:** J1 (S6B-PH, ic-fin-leds) pins 1+2 V3V3 (both carry anode current; pin 1 budgeted 0.4 A), pins 3/6 GND, pins 4/5 I2C_SDA/SCL. Bulk at J1, then VCC decoupling at the IC. `design.yaml` still lists `V5V` in fin-leds `rails:` but the cable carries no V5V: stale entry.
- Shared bus: one physical bus (GPIO12/13) to six cables; three IS31 at 0x3C, 0x3D, 0x3F.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
