# Architecture

Owner: `/design-consultant`. The narrative behind `design.yaml`: boards, power tree, data paths, interconnects.

Imported 2026-12-18 from fdn-v2-hardware and rewritten for the multi-board layout. This is the **last state of the old project** (12 V supply, DEV-KIT host, 2026-12-15); revised 2026-12-19 (LEDs, noodles) and 2026-12-20 (central board with the bare ESP32-P4-Module). The PoE-era sections were dropped. `/design-consultant` reconfirms it.

## Product and boards

The FDN is a wall-mounted kiosk with two docks for the PDN handheld. Compute and Wi-Fi are a Waveshare ESP32-P4-Module (P4 + C6, castellated) soldered to the central board, which also supplies everything the old dev board did: 3.3 V, USB, boot/reset, Ethernet, the DSI connector.

```text
 12 V brick ─► [power-jack] ──keyed 2P──┐
                                        ▼
        ┌──────────────────────────────────────────────────────────┐
        │ [central]  ESP32-P4-Module-32MB-U (IPEX ─► ext. antenna)  │──► fans ×2 (hard-wired)
  USB-C─┤  12 V protect · 12→5/3.3 V bucks · V5V star · V12V_OUT   │──► [noodles] keyed 7P ─► 3 × 600 mm 12 V noodles
  RJ45 ─┤  IP101GRI Ethernet · boot/reset · fan FETs · noodle PWM  │──►
        │  I²C pull-ups                                            │
        └──┬────┬───────┬───────┬──────┬───────┬──────────────────┘
           │DSI │PH12×2 │PH6    │PH4×2 │PH7+PH2│
           ▼    ▼       ▼       ▼      ▼       ▼
   [display-board] ◄ flex   [pdn-interface]×2  [fin-leds]  [uv-sensor] [ambient-temp]
   MIPI→LVDS ─► HD101IA-01U   NFC + 4 RGB LEDs   11 RGB
   + encoder + 2 buttons         │
                           [jack-breakout]×2 5-pole jack ◄─ straight 5-pole cable ─► PDN handheld
```

| Board | Qty | Contents | Link to central |
|-------|-----|----------|----------------|
| central (main) | 1 | ESP32-P4-Module, 12 V protection, 5 V and 3.3 V bucks, V5V star PPTC, Ethernet, USB-C, boot/reset, 1× fan FET (one PWM for both fans), noodle PWM outputs, connectors | — |
| power-jack | 1 | Barrel jack, keyed output, no protection | ic-power-in (keyed 2P, < 30 cm) |
| pdn-interface | 2 | MFRC522B + PCB antenna, IS31FL3236A + 4 RGB LEDs, link pass-through | ic-pdn-1/2 (PH 14P, 15–25 cm) |
| jack-breakout | 2 | Replaceable 5-pole 3.5 mm jack (TX, RX, GND, 2 GPIO) | via pdn-interface (ic-jack-breakout) |
| fin-leds | 1 | IS31FL3236A + 11 RGB LEDs on the fins | ic-fin-leds (PH 6P, 10–20 cm) |
| noodles | 1 | 3× low-side FET dimmers for the three 12 V noodles | ic-noodles (keyed 7P, < 30 cm) |
| uv-sensor | 1 | LTR-390UV-01 | ic-uv (PH 4P I²C) |
| ambient-temp | 1 | TMP102 | ic-ambient (PH 4P I²C) |
| display-board | 1 | MIPI→LVDS bridge, panel 3.3 V, LED-driver supply, EC11E encoder + 2 tact buttons | ic-display-power (PH 4P: V5V, V3V3, GND×2) + ic-screen (PH 7P); ic-dsi (flex, ≤ 100 mm) |

Layout: one KiCad project, one sheet per board, KiKit split (confirmed 2026-12-19). Board boundaries: `q-board-split` only has jack-breakout left (provisional).

## Power tree

```text
12 V brick (≥ 2.5 A / 30 W, regulated, ≤ 13.2 V)
  │ barrel jack [power-jack] (≥ 3 A, no protection)
  │ keyed 2-pin cable < 30 cm
  ▼ central J1 (keyed, ≥ 3 A/pin, not JST PH)
Q1 AO4407A reverse-polarity P-FET → D1 SMBJ15A TVS → F1 (≥ 16 V, hold ≥ 2.5 A) → bulk → V12V
  ├─► TPS62933 12→3.3 V 3 A buck ─► V3V3 ─► module (ESP_3V3 + VBAT), IP101GRI PHY, USB/boot logic, I²C pull-ups,
  │                                          sensors, IS31FL3236A VCC and LED anodes ×3, NFC logic
  ├─► TPS62933 12→5 V 3 A buck ─► V5V ─► MF-MSMF200L-2 star PPTC ─► satellite V5V
  │                                            ├─ display-board (3–5 W)
  │                                            └─ fans ×2
  └─► branch PPTC (≥ 16 V, hold ≥ 0.5 A) ─► V12V_OUT ─► keyed 7P (< 30 cm) ─► noodles ─► 3 × 600 mm 12 V noodles (≈ 0.10 A each, estimated)
```

### Power budget at max capacity (2026-12-20: 12 V input, three 600 mm 12 V noodles)

Everything on at once: LEDs full white at the firmware cap, display at full backlight, both fans at 100 %, all three noodles at the target brightness, Wi-Fi transmitting, Ethernet linked, both NFC readers polling. Fan and display figures are placeholders (`q-fan-mpn`, `q-display-backlight`).

**Noodle current (estimate, `q-noodle-load`).** The user bench-tested a **1200 mm** noodle at **21 V / 0.116 A = 2.44 W** and accepted that as the maximum brightness: **2.03 W per metre**. A **600 mm** noodle at the same brightness needs 0.6 m × 2.03 W/m = **1.22 W**. Rated 12 V, that is **I = P / V = 1.22 / 12 ≈ 0.10 A** each, **0.31 A and 3.7 W for three**. This assumes the same brightness per metre and the same efficacy at 12 V; check against the real noodle's datasheet. A noodle rated for more than 1.22 W at 12 V is simply capped in firmware by duty.

**V3V3 (12→3.3 V buck, 3 A part)** — display-board added 2026-12-22

| Load | Peak | Basis |
|------|------|-------|
| ESP32-P4-Module (P4 + PSRAM + flash + C6 Wi-Fi TX) | 1.0 A design (≈ 0.6 A expected) | P4 97–150 mA (datasheet), C6 Wi-Fi 6 TX bursts ≈ 350 mA; no module figure from Waveshare |
| IP101GRI PHY + RJ45 LEDs | 0.07 A | 100BASE-TX class |
| Fin LEDs, 33 ch | 0.33 A (0.76 A at the 23 mA hardware max) | 10 mA/ch firmware cap |
| PDN backlights, 2 × 12 ch | 0.24 A (0.55 A hw max) | 10 mA/ch cap |
| MFRC522B ×2 transmitting | 0.20 A | ≈ 100 mA each |
| Sensors, drivers' quiescent, pull-ups, logic | 0.02 A | |
| Display-board (panel 3.3 V 0.24 A, SN65DSI83 + 1.8 V LDO ≈ 0.13 A, translator/FET) over the 4P power cable | 0.5 A | added 2026-12-22, no local buck |
| **Total** | **≈ 2.4 A / 7.9 W** (**3.1 A if the LED cap fails — over the 3 A part**, `q-v3v3-margin`) | fits the 3 A buck only while the LED cap holds |

**V5V (12→5 V buck, 3 A / 15 W part)**

| Load | Peak | Basis |
|------|------|-------|
| Display backlight / LED-driver VIN | 4.2 W (0.84 A) | was 5.0 W; the 0.79 W panel logic and bridge moved to V3V3 on 2026-12-22; backlight unmeasured |
| Fans ×2 | 2.5 W (0.5 A) | 0.25 A each placeholder |
| **Total** | **≈ 6.7 W / 1.3 A** | 45 % of the buck; the star PPTC (2 A hold) has margin (`q-pptc-hold`) |

**V12V_OUT (noodles, no converter)**: 3 × 1.22 W = **3.7 W / 0.31 A** (≈ 0.10 A each).

**12 V input**

| Branch | Peak | Basis |
|--------|------|-------|
| 5 V buck input | 8.3 W | 7.5 W / 0.90 |
| 3.3 V buck input | 7.0 W (9.9 W if the LED cap fails) | 6.1 W / 0.87 |
| Noodles (V12V_OUT) | 3.7 W | 3 × 1.22 W |
| Q1, F1, bulk, wiring losses | ≈ 0.3 W | |
| **Total** | **≈ 19.3 W → 1.6 A at 12 V** (≈ 22.2 W / 1.85 A worst) | a 30 W / 2.5 A brick runs at 64–74 % |

History: 45 W / 3.8 A with 1 A noodles (12 V, 2026-12-19), then 23 W / 0.96 A with 24 V noodles at 21 V (24 V input, now reverted), now 19 W / 1.6 A. The shorter 600 mm noodles take the noodle load from 24 W down to 3.7 W.

### Ratings for component selection (from this budget)

| Part | Carry at peak | Select for |
|------|---------------|-----------|
| 12 V brick | 19–22 W | ≥ 12 V / 2.5 A (30 W), regulated, never above 13.2 V |
| Barrel jack, ic-power-in cable, J1 | 1.85 A | ≥ 3 A |
| F1 | 1.85 A | hold ≥ 2.5 A, ≥ 16 V, trip below Q1's 9.2 A |
| Q1 AO4407A | 1.85 A | fine (≈ 0.05 W at 13 mΩ) |
| D1 SMBJ15A | surge | 12 V design values stand (standoff 15 V, clamp 24.4 V) |
| 5 V buck inductor | 1.5 A + ripple | Isat ≥ 4 A |
| 3.3 V buck inductor | 1.9 A (2.6 A worst) + ripple | Isat ≥ 4 A |
| V5V star PPTC | 1.5 A | MF-MSMF200L-2 (hold 2 A, 1.6 A at 50 °C) is enough |
| V12V_OUT branch PPTC + 7P connector | 0.31 A | PPTC hold ≥ 0.5 A, ≥ 16 V; connector ≥ 1 A/pin (≈ 0.16 A/pin with paired pins), keyed and not JST PH |
| Noodle FETs AO3400A | 0.10 A each | fine (30 V part on a 12 V rail, ≈ 1 mW) |
| Fan FET AO3400A + flyback | 0.5 A at 5 V | flyback Schottky ≥ 1 A |
| PDN cable V3V3 pin | 0.25 A (0.4 A worst) | JST PH fine |
| fin-leds cable V3V3 pin | 0.33 A (0.76 A worst) | JST PH fine |
| Display 2P cable | 1.0 A | JST PH fine |

Firmware power governor is required: cap LED brightness, dim backlight, never allow full white + max backlight + fans high together.

## Data paths

| Bus / path | Master | Devices | Notes |
|------------|--------|---------|-------|
| MIPI DSI (2-lane) | P4 | display-board bridge → LVDS → HD101IA-01U 1280×800 | module pads 34–39 → central FPC → flex ≤ 100 mm (`ic-dsi`, `q-dsi-lanes`, `q-display-bridge`) |
| RMII Ethernet | P4 | IP101GRI PHY → RJ45 | GPIO 28–31, 34, 35, 49–52 (`research/ESP32-P4-Module/pins.md`) |
| USB Serial/JTAG | P4 | USB-C (data only) | GPIO24/25, ESD; flashing and console (`q-usb-programming`) |
| UART link ×2 | P4 | handheld via pdn-interface + jack-breakout | 3.3 V, ≤ 2 Mbaud; never UART0 (GPIO37/38); kiosk receives on T, transmits on R1 |
| JACK_GPIO1/2 ×2 | P4 (GPIO22/23 and 32/33) | handheld R2/R3 GPIOs | function TBD, deliberately undecided (`q-link-protocol`) |
| SPI2 (NFC) | P4 (master) | MFRC522B on each pdn-interface | shared SCK 9 / MOSI 8 / MISO 10, CS 7 (PDN1) and 11 (PDN2); ≤ 5 MHz, 100 Ω series, no IRQ/reset on the cable (`q-nfc-spi`) |
| I²C (GPIO12/13) | P4 | TMP102 0x48, LTR-390UV-01 0x53, IS31FL3236A ×3 (fin-leds, pdn-interface ×2) | one pull-up set on central, module has none (`q-i2c-addresses`, `q-led-address`, `q-i2c-bus-load`); six cables carry it |
| PWM ×3 | P4 (LEDC, ≥ 1 kHz) | 3 low-side FETs on the noodles board | GPIO40/41/42 (VO4 domain, outputs); gate pull-downs keep noodles off at boot |
| GPIO ×5 | P4 | encoder A/B/SW, BTN1/2 | GPIO2/3/4, 5, 53 (clean pins), active-low, 4.7 kΩ pull-ups on central |
| PWM ×1 | P4 (LEDC) | one AO3400A driving both fans | FAN_PWM on GPIO39 (VO4 domain, output); display bridge reset/backlight reserved on 43/44 |
| Avoid | GPIO0/1, 6, 54 | 32 kHz crystal and C6 ties on the module | `q-c6-tie` |

GPIO budget (v3, 2026-12-20): 20 clean-pin signals, 6 VO4 outputs (4 spare), Ethernet 10, USB 2, boot 2, UART0 2; `q-gpio-margin` closed. Assignment and the GPIO39–48 voltage-domain rule: `research/ESP32-P4-Module/pins.md`.

## PDN handheld

The handheld is a separate product (pdn-core-hardware: BQ25619 charger, TPS63802, MAX17260, ESP32-S3; pdn-interface-hardware: OLED, IS31FL3236A LEDs, buttons, two 5-pole link jacks). It docks into the kiosk's pdn-interface boards over its J1 link jack (UART0). Parts are standardized across both products (`constraints.md`, "Shared parts with PDN").

## Risks

- **Buck and star PPTC at their limits** (`q-buck-margin`, `q-pptc-hold`): measure, trim budget, or upsize.
- **Handheld link:** 5-pole on both ends (decided 2026-12-19); GPIO roles left undecided, wired to the header (`q-link-protocol`). PDN cable is 14-pin (SPI NFC) and fully used.
- **12 V hazards:** a brick floating above 15 V cooks D1; the central board cannot protect jack-board wiring (rate ≥ 3 A); 12 V must never reach a JST PH port (keyed, different families). The noodle cable puts 12 V and PWM pins in one keyed housing.
- **Module facts rest on Waveshare's wiki and an image-only schematic:** no current, decoupling or sequencing numbers, and USB-programming and RMII/VO4 details need the Espressif datasheet (`q-usb-programming`, `q-vo4-domain`, `q-c6-tie`).
- **RMII on two layers with DSI and USB** is tight (`q-central-layers`).
- **Noodle current is an estimate** from one bench test (`q-noodle-load`). **I²C:** one bus on six cables, three LED drivers (`q-i2c-bus-load`, `q-led-address`). **IS31FL3236A:** firmware must cap per-channel current and avoid SDB glitches at boot (`q-led-sdb`).
- **LED current on the central board:** pour + bulk at each connector, never on GPIO-width traces.
- **NFC antenna** on pdn-interface is DIY: keep clear of copper and LEDs; MFRC522B datasheet not yet readable (`q-mfrc522b-extract`).
- **Display bridge unchosen** and must work from 2 DSI lanes.
- **LTR-390UV-01 has zero JLC stock:** source off-JLC.
