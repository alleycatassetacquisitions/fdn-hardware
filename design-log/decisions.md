# Design decisions

ADR-style log. **Every session that changes intent, parts, or schematic understanding appends at least one entry here** (or updates `open-questions.md`). Tag one-board entries `[board-id]`.

Newest first. Keep entries short — link to `research/` or `datasheets/` instead of restating specs.

---

### 2026-12-22 — Display-board takes V3V3 from central; third TPS62933 dropped [display-board, central]

- **Role:** `/design-consultant`, user decision. User asked why the central 3.3 V was not passed to the display-board.
- **Finding:** no decision ever rejected it. The display-board buck dates from when 3.3 V came from the dev-kit and the cable was 5 V only; when central gained its own 12→3.3 V buck on 2026-12-20, `display-board.power` was not revisited. The 2026-12-21 rejection of V3V3 on the DSI flex assumed the local buck.
- **Decision:** (1) display-board has **no buck**: panel VCC and the SN65DSI83 (via the AP2112K-1.8 LDO) run from central V3V3. (2) `ic-display-power` becomes **4P JST PH S4B-PH-K-S(LF)(SN)** (already locked, C157926; mating PHR-4 C111514): pin 1 V5V 1.0 A, pin 2 V3V3 0.5 A, pins 3–4 GND. PH-2AW and PHR-2 drop out of the display cable. (3) V5V keeps only backlight/LED-driver VIN (≈ 4.2 W), V5V total ≈ 6.7 W / 1.3 A. (4) V3V3 total ≈ 2.4 A, 3.1 A if the LED cap fails (`q-v3v3-margin`).
- **Alternatives rejected:** V3V3 on the 7P `ic-screen` pin 6 (single pin, one shared GND); V3V3 on the DSI flex (no spare pins, would carry current on the impedance-controlled flex); keeping the local buck.
- **Watch:** V5V and V3V3 on one PH 4P next to I²C 4P cables of the same family (mating mix-up, `ic-ambient`/`ic-uv`); decouple at the display-board connector (bulk + 100 nF per rail).
- **Affects:** `design.yaml` (display-board, central.display-power, ic-display-power, ic-dsi comment), `blocks/central.display-power.yaml`, `bom-targets.yaml`, `architecture.md`, `constraints.md`, `open-questions.md`. Display-board's AP2112K input stays V3V3; its research note assumed a local 3.3 V buck, check at the next datasheet pass.

---

### 2026-12-20 — User decisions: USBLC6 pin 5 on V3V3; FDN LED drivers copy the PDN circuit [central, pdn-interface, fin-leds]

- **Role:** user decision, recorded by `/datasheet-research`
- **`q-usblc6-vbus` closed:** USBLC6-2SC6 pin 5 goes to **V3V3 with 100 nF at the pin** (option A). The receptacle VBUS stays on its own `USB_VBUS` net (1 µF, never on a rail). Reason: a 12 V-powered board with the P4 D+ pull-up always on would back-feed ~3 V onto the cable VBUS via pin 5 if it sat on connector VBUS. See `research/USBLC6-2SC6/pins.md`.
- **LED blocks copy the PDN IS31FL3236A circuit:** `pdn-interface.leds` and `fin-leds.leds` use the PDN interface board's U5/U7 circuit as drawn: REXT **3.3 kΩ** (IMAX 23 mA, firmware caps brightness), the PDN decoupling set, SDB pulled high, no I²C pull-ups on the LED board, driver VCC and LED anodes on **one** rail, channel map LED k R/G/B = OUT(3k−2)/OUT(3k−1)/OUT(3k). Closes `q-led-rext` (3.3 kΩ) and `q-led-channel-map` (PDN convention).
- **`q-eth-temp` closed:** the user expects the in-box ambient well below 70 °C (not measured), so the HR911105A's 0–70 °C rating is accepted. Thermal figures in the packs that assume 85 °C ambient (AP2112K, IS31FL3236A) are conservative.
- **display-board is 4 layers** (`q-display-board-layers` closed): the 0.5 mm ZXH BGA escape and the DSI/LVDS 100 Ω pairs need inner planes. Caveat: `layout: kikit` shares one stackup across every board, so this raises `q-kikit-stackup` (whole panel 4 layers, or display-board in its own project).
- **display-board gets its own KiCad project** (`q-kikit-stackup` closed): 4 layers for display-board alone; central, power-jack, pdn-interface, jack-breakout, fin-leds, noodles, uv-sensor and ambient-temp stay in the 2-layer KiKit panel. The DSI cable (`ic-dsi`) then joins two projects, so its pins are checked by net name, not joined at a root sheet. Follow-ups: `design.yaml` (display-board `projectDir`, drop `kikitRef`/`sheet`, `ic-dsi` not wired at root) and toolkit support for this mixed setup.
- **Shared NFC MISO: no buffer on the test boards.** The user orders test boards first and bench-tests whether the MFRC522B releases MISO with NSS high, then decides for the final boards. Firmware should enable the P4 pull-up on GPIO10 (MISO). `q-nfc-spi` stays open on the bench result.
- **Rail stays V3V3** as in `design.yaml`, because the PDN's anode rail is its battery (BQ25619 SYS), which the FDN does not have. `q-led-headroom` stays open as a **bench check**: run green and blue on real NH-Z1921RGBA-SG parts at 3.3 V and 10 mA on the first boards. The circuit is unchanged either way; only the rail net would move.

---

### 2026-12-20 — MFRC522B research from the NXP datasheet: SPI straps, NRSTPD/NSS pull-ups, shared MISO unproven [pdn-interface]

- **Role:** datasheet-research (`research/MFRC522B/`)
- **Found:** (1) Both clone PDFs are image-only, so the pack uses the **NXP MFRC522 datasheet as the authority** for every number. The imported clone symbol uses the same pin numbers but names pin 1 `A1`, pin 32 `A0`, pin 24 `ALE`, pin 20 `NC` (NXP: I2C, EA, SDA/NSS, AUX2), so clone strap decoding is unconfirmed (`q-mfrc522b-extract`). (2) **SPI mode = pin 1 (I2C) LOW, pin 32 (EA) HIGH** (NXP Table 5), sensed once after power-on/hard reset. Draw them as 0 Ω/solder jumpers with an alternate pad, not hard copper. (3) Not routing NRSTPD means the board must hold it HIGH: 10 kΩ pull-up + 100 nF (LOW = hard power-down). SoftReset over SPI replaces the reset line. (4) Add a **10 kΩ pull-up on NSS** (`NFC_CS`) at the PDN end so the reader stays deselected while the host is off or booting. (5) IRQ is open-drain and released at reset (ComIEnReg 80h, DivIEnReg 00h), so NC is fine. (6) SPI mode 0, 10 MHz chip limit; 5 MHz over 25 cm leaves ≈ 64 ns of the 100 ns half-period. (7) **NXP does not specify MISO high-Z while NSS is HIGH**, so two readers on one MISO are unproven. Recommended (user to decide): a 74LVC1G125-class buffer per board with /OE = NFC_CS and a 0 Ω bypass. (8) AVDD = DVDD = TVDD must be the same voltage and PVDD ≤ DVDD: all on V3V3. (9) Antenna values: EMC filter 1.0 µH / 120 pF (14.53 MHz) as the starting point, matched to 40 Ω between TX1 and TX2. C1/C2/Rq/R1/R2 depend on the measured loop (`q-nfc-antenna-tune`). Crystal load caps 15 pF C0G (CL 10 pF, 3 pF stray assumed).
- **Updates:** `q-nfc-spi` (partly answered, MISO still open), `q-mfrc522b-extract`; **adds** `q-nfc-antenna-tune`, `q-nfc-xtal-drive`.
- **Affects:** `pdn-interface.nfc` drawing (straps, NRSTPD RC, NSS pull-up, optional MISO buffer, antenna trim pads).

---

### 2026-12-20 — SN65DSI83ZXHR research: 1.8 V-only control pins, 2-lane pixel-clock ceiling [display-board]

- **Role:** datasheet-research (`research/SN65DSI83ZXHR/`)
- **Found:** (1) EN, ADDR, SCL, SDA and REFCLK are 1.8 V CMOS with a **2.175 V abs max**. The 3.3 V host bus and GPIOs cannot connect directly: display-board needs an I²C 3.3↔1.8 V translator (4.7 kΩ pull-ups to V1V8 on the bridge side) and an open-drain or 1.8 V-buffered EN (`q-dsi83-levels`). (2) Table 7-2 requires the DSI clock in HS and the data lanes in LP11 **before** EN rises, and EN low for ≥ 10 ms on any reset. An RC alone cannot meet that at power-up, so EN gets a host reset line (`DSI83_RST`, GPIO 43/44, inverted via AO3400A) **plus** 220 nF to GND (cold start: t_EN = 1.204 × 200 kΩ × 220 nF ≈ 53 ms). (3) 2 DSI lanes at 1 Gbps/lane cap RGB888 at **pclk ≤ 83.3 MHz**; with the DSI-clock-derived LVDS clock, N = 6 and f_DSI = 6 × pclk ≤ 500 MHz. 1280×800@60 fits with ≤ 36 % blanking (`q-dsi83-pclk`). (4) ADDR tied to GND → **0x2C**, no bus collision. REFCLK 10 kΩ to GND (DSI-clock source). IRQ, DA2/DA3, RSVD1/2 and all 20 NC balls stay unconnected. (5) The ZXH ball map in the datasheet matches the imported symbol and footprint `BGA-64_L5.0-W5.0-P0.50-BL_SN65DSI84ZQER` (9×9, 0.5 mm, 17 depopulated).
- **Affects:** `display-board.bridge` (translator need, EN FET, V1V8 net name), `ic-dsi` pins 11–15 (`q-dsi83-cable-pins`), `blocks/central.display-dsi.yaml` reserved GPIO use.

---

### 2026-12-20 — IP101GRI research: crystal caps, REF_CLK, straps, centre tap [central]

- **Role:** `/datasheet-research` (`research/IP101GRI/`)
- **Crystal load caps are 33 pF C0G, not the dev kit's 20 pF.** Our 7U25000E20UCG is a CL 20 pF crystal: C = 2 × (20 − 4 pF stray) = 32 → 33 pF. The dev kit's 20 pF caps would give CL ≈ 14 pF and pull the crystal fast. `blocks/central.ethernet.yaml` `C_XTAL: 20pF` needs updating to 33 pF. Check the frequency on the first board (`q-eth-xtal-caps`).
- **The PHY sources the 50 MHz REF_CLK.** COL/RMII is strapped high with a 25 MHz crystal, so RXCLK/50M_CLKO (pin 14) must be wired to the PHY's own TXCLK/50M_CLKI (pin 10) **and** to P4 GPIO50 (Figure 8; the dev kit does the same). Route equal-length legs from a tee. The P4 EMAC runs in external-clock-input mode.
- **Straps (5.1 kΩ):** COL/RMII pull-up (RMII), PHY_AD0 pull-up + PHY_AD3 pull-down → **PHY address 1**, CRS/LEDMOD pull-up (LED mode 2: LED0 Link/ACT on green, LED3 100M on yellow). CRS_DV/FX_HEN stays unpulled (high = fiber). Must not float: pins 4, 11, 12.
- **Magjack centre taps get caps only, never 3.3 V; no external 49.9 Ω terminations.** Both are built in or forbidden by the datasheet (Table 1).
- **GPIO34/35 strap concern closed by the part:** the PHY's TXD inputs are Hi-Z with no pull, so the PHY cannot disturb the P4 boot straps.
- **Ethernet ESD (block need):** keep SRV05-4-P-T7 on the PHY side of the magjack (REF to PHY_3V3, 3.5 pF per line). The PHY alone is rated ±12 kV contact, so the array is margin, not a necessity.
- **ISET 6.19 kΩ 1 %** (datasheet). The dev kit's 6.2 kΩ 1 % is also acceptable.
- **Open:** `q-eth-reset` (the internal pull-up releases reset with 3.3 V, before Table 15's 11 ms; firmware pulse vs pull-down/RC), `q-eth-unused-txd`, `q-eth-esd-ref`, `q-eth-temp` (HR911105A rated 0–70 °C).

---

### 2026-12-20 — IS31FL3236A research: address, SDB and the 3.3 V headroom [pdn-interface, fin-leds]

- **Verified `q-led-address`:** AD table gives 0x3C (GND), 0x3D (SCL), 0x3E (SDA), 0x3F (VCC). PDN1 0x3C, PDN2 0x3F, fin-leds 0x3D are distinct on the shared bus and clear of TMP102 0x48 / LTR-390 0x53. A pdn-interface AD jumper with neither side bridged leaves AD floating: the strap needs a defined default (`q-led-ad-jumper`).
- **Verified `q-led-sdb`:** power-up defaults are SSD = 0 (software shutdown), OUT = 0 and PWM = 0 on every channel, so SDB tied to V3V3 through 10 kΩ keeps the LEDs dark until firmware runs.
- **Corrects 2026-12-20 ("the PDN proves the headroom at 3.3 V"):** the PDN's IS31 VCC and LED anodes are on net `VCC` = BQ25619 SYS (battery rail), not 3.3 V. At a 3.3 V anode rail, NH-Z1921RGBA-SG green/blue (Vf 2.9 V typ / 3.4 V max at 8 / 5 mA) leave ≈ 0.4 V typ and negative headroom on max-Vf parts, against VHR 0.4 V typ / 0.6 V max. Red is fine. Result: dim or uneven G/B, no damage. Reopened as `q-led-headroom`. Rule kept: VCC and anodes stay on one rail (OUTx abs max VCC + 0.3 V).
- **Raised `q-led-rext`:** REXT 3.3 kΩ = 23 mA hardware max (LED abs max 25 mA). A 6.8 kΩ REXT (11.2 mA) would make the 10 mA cap a hardware limit and halve fin-leds worst-case current (0.77 → 0.38 A). Not decided.
- **Proposed channel map (`q-led-channel-map`):** LED k R/G/B → OUT(3k−2)/OUT(3k−1)/OUT(3k), as the PDN wires U5.
- **Affects:** `research/IS31FL3236A-QFLS2-TR/`, pdn-interface.leds, fin-leds.leds.

### 2026-12-20 — USBLC6-2SC6 research: pin 5 (VBUS) on V3V3, not on the connector VBUS [central]

- **Role:** `/datasheet-research` (recommendation; user confirms `q-usblc6-vbus`)
- **Finding:** this board is self-powered and the P4 enables its D+ pull-up (GPIO25) without VBUS sense. With USBLC6 pin 5 on the receptacle VBUS (ST Fig. 13, PDN D1), the pull-up back-feeds about 3 V onto the cable's VBUS through the high-side diode when no host is attached. A Type-C source waits for vSafe0V (< 0.8 V) before applying VBUS, so C-to-C hosts may not attach. **Recommend pin 5 → V3V3 + 100 nF at the pin** (ST §2.2/§2.3 call that node "VCC"). Receptacle VBUS stays on its own net `USB_VBUS`, joined to no rail, with a non-critical 1 µF to GND. Pin 5 must not float (no clamp rail).
- **Also:** D+ on I/O1 (connector pin 6 → module pin 1), D− on I/O2 (4 → 3), flow-through, same orientation as the PDN. No series R, no external D+ pull-up. CC1 and CC2 each get their own 5.1 kΩ to GND (critical).
- **Open:** TECH PUBLIC datasheet (C2827654) not on file. The BOM note says 0.35 pF, but the ST datasheet on file gives 2.5/3.5 pF.
- **Affects:** `research/USBLC6-2SC6/`, `central.mcu-support` drawing.

---

### 2026-12-20 — AP2112K-1.8TRG1 research [display-board]

- **Role:** `/datasheet-research` (`research/AP2112K-1.8TRG1/`)
- **Thermal, not the 600 mA rating, sets this LDO's capacity:** SOT25 θJA 184 °C/W from 3.3 V allows only ≈ 134 mA at TA 85 °C (TJ 125 °C). The SN65DSI83 (112 mA max) fits at TJ ≈ 119 °C; **no other loads on the 1.8 V rail** without re-checking.
- **EN tied directly to V3V3** (always on). EN has an internal 3 MΩ pull-down, so an open EN means no 1.8 V. Bridge reset sequencing stays at the SN65DSI83 EN pin, which also keeps the LDO's 50 mA foldback limit out of the start-up path.
- **Dropout confirmed:** VIN needed 2.53 V; worst-case 3.2 V gives ≈ 0.67 V margin. VOUT 1.76–1.84 V worst case, inside the bridge's 1.65–1.95 V.
- **Open:** display-board `rails:` has no 1.8 V entry (proposed `V1V8`); datasheet gives no COUT max / ESR window for the ~10–12 µF of bridge decoupling on the output.

---

### 2026-12-20 — Consultant session 6: IC intent for the remaining parts [all boards]

**Decided (intent; `/component-select` locks LCSC and verifies ratings and stock)**
- **PDN reuse (constraints.md rule):** TYPEC-304-ACP16 (USB-C, data only), SRV05-4-P-T7 (ESD), NH-Z1921RGBA-SG (RGB LED, fin-leds and pdn-interface), TS-1187A-B-A-B (also EN and BOOT buttons on central). FM-3510RGBA-SG stays the LED fallback.
- **Protection scope (q-protection-scope, provisional):** ESD only where a line leaves the enclosure: SRV05-4-P-T7 on jack-breakout (T/R1/R2/R3), USBLC6 on USB-C, the magjack side of Ethernet. Internal PH cables get series R only, no ESD array. Rejected: ESD at every satellite port (adds parts, no exposed lines).
- **Fuses:** F1 Bourns MF-MSMF250/16X-2 (2.5 A hold, 16 V); V12V_OUT branch MF-MSMF050-2 (0.5 A hold). Both 1812, same family as the locked V5V MF-MSMF200L-2.
- **Fan flyback:** SS14 (1 A, 40 V). LBAT54HT1G rejected (200 mA). Fans connect to solder pads, no connector.
- **RJ45:** HR911105A (10/100 magjack, no PoE). IP101GRI reference clock: 25 MHz crystal chosen at component-select.
- **12 V connectors closed by `ic-selection.md`:** J1 = B2P-VH, V12V_OUT = B7B-XH. Noodle ends: recommend **B2P-VH ×3** (2-pin, one per noodle, same housing/crimp as J1, keyed against PH); user confirms the noodle termination (q-noodle-connector).
- **Display bridge:** TI SN65DSI83 primary, Lontium LT9211C alternative. Needs 1.8 V, so display-board gets a 3.3 V buck (third TPS62933, same design as central) and an AP2112K-1.8 LDO off 3.3 V. Rejected: LDO 5→3.3 V (0.6 W in SOT-23-5).

**Not decidable yet**
- HD101IA-01U panel datasheet is not in the project: backlight supply, sequencing and the 40-pin connector wait on it.
- 5-pole 3.5 mm jack: the PDN has not locked one; component-select searches JLC.
- Antenna (IPEX, off-JLC accessory) is outside the BOM.

**Follow-up, same day (user)**
- Link jack stays **5-pole** (user). Rejected the user's pick C22359728 (Same Sky SJ-435107RS): TRRS, 4 poles, and the handheld is 5-pole. Intent: PJ-603-6A (C145809, SMD right-angle TRRRS) pending datasheet check at component-select.
- Panel document supplied (elecok listing) has no pinout, backlight or connector data; confirms 3.3 V typ, LVDS 1-ch 8-bit 40-pin, embedded LED driver, embedded PCAP touch. `q-panel-datasheet` stays open.

## Carried over from fdn-v2-hardware (in force at import)

Digest of the old log (`~/Development/alleycat/fdn-v2-hardware/design-log/decisions.md` has the full rationale and rejected alternatives). Block names are the old single-board ones; the new ids are `shield.<block>` or the satellite board named.

### 2026-12-15 — Power-jack board split off; fused 12 V branch (V12V_OUT) [shield, power-jack]

- Barrel jack lives on the power-jack board, **no protection there**; keyed 2-pin cable < 30 cm to shield J1. Q1 AO4407A, D1 SMBJ15A, F1 at the shield cable entry.
- `v12-out`: V12V after F1 and the bulk → own ≥ 16 V PPTC → keyed connector to `aux-12v` (1 A placeholder), ~10 µF ≥ 35 V bulk, no extra TVS.
- Budget: buck ≈ 1.5 A + branch 1.0 A ≈ 2.5 A; brick ≥ 12 V / 3.5 A regulated ≤ 13.2 V; jack + cable ≥ 4 A; F1 ≥ 16 V, hold ≥ 3.5 A.
- Rejected: JST PH for 12 V; one family for J1 and V12V_OUT; protection on the jack board; branch tapped before F1.

### 2026-12-15 — LTR-390UV-01 research [uv-sensor]

- One channel at a time (firmware alternates `UVS_Mode`); fixed address 0x53; satellite needs only 0.1 µF + 4.7 µF; pull-ups on the shield; INT and NC open.

### 2026-12-15 — Screen-control research [shield, screen-control]

- 4.7 kΩ pull-up to V3V3 on ENC_A/B/SW and BTN1/2 on the shield, between the 100 Ω series R and the GPIO. No debounce caps (a cap behind 100 Ω would push 33 mA through a 10 mA encoder). Firmware Gray-code decode, one UI step per 2 counts (18 detents / 9 pulses).

### 2026-12-14 — Datasheet research for locked ICs [shield]

- Findings: star PPTC hold (2.0 A, 1.6 A at 50 °C) below the 2.4–2.6 A satellite peak; AHCT125 needs a defined input at boot; AO4407A has 0.6 V Vgs margin under the TVS clamp; TMP102 at 0x48, ALERT unused; TVS needs a regulated ≤ 15 V supply. All tracked as open questions.

### 2026-12-14 — Buck design: TPS62933, 5.0 V from 53.6 kΩ / 10.2 kΩ, 500 kHz, 6.8 µH [shield]

- Per datasheet Fig. 10-1: RT floating (500 kHz), SS 33 nF, FB 53.6k / 10.2k 1 % (4.82–5.19 V worst case), L 6.8 µH (Isat ≥ 5.8 A), COUT 2 × 22 µF 35 V, CIN 2 × 10 µF 50 V + 100 nF. No PG pin on this variant. `research/TPS62933DRLR/`.

### 2026-12-14 — JACK_SPARE becomes JACK_DETECT; GPIOs 5 and 47 [shield, pdn-interface]

- TRRS spare pole = handheld-presence detect, active-low, pull-up + series R + ESD on the shield; GPIO5 (PDN1), GPIO47 (PDN2). **Superseded 2026-12-19** (5-pole jack, 2 GPIO, no detect pole).

### 2026-12-14 — Host fed via 40-pin 5 V pins; DEV-KIT pin map [shield]

- Shield buck feeds host `VCC_5V` on 40-pin pins 2/4 (SH1.0 header unused). Host `VCC_5V` has an SMF5.0CA TVS. USB-C inputs are P-FET OR'd. Host 3.3 V buck 3 A max. Map: `research/ESP32-P4-Module-DEV-KIT/pins.md`.

### 2026-12-14 — Host swap to ESP32-P4-Module-DEV-KIT; 12 V supply; PoE dropped

- Host = Waveshare DEV-KIT (SKU 30560), PoE unused. System power = external 12 V; shield 12→5 V buck (3 A); 3.3 V stays host-supplied; new uv-sensor satellite (LTR-390UV-01, 4P I²C); shield stays a 40-pin stack-on.
- Supersedes all PoE-era decisions (10 W cap, PoE backup ladder, single-PD rule, `VCC_5V` tap).

### 2026-11-24 — NFC: MFRC522B UART + DIY PCB antenna [pdn-interface]

- MFRC522B (C41361613) in UART mode, user-designed 13.56 MHz loop antenna + matching; dedicated UART per PDN. Rejected PN532, NXP MFRC522, WS1850S, modules.

### 2026-11-24 — Host header 2×20 female 8.5 mm (C2977589) [shield]

### 2026-11-24 — JST PH, right-angle, pin counts locked

- All satellite cables JST PH 2.0 mm, right-angle TH `SnB-PH-K-S`: display 2P, NeoPixel 3P, ambient 4P, screen-control 7P, PDN 10P (pin 9 detect, pin 10 second GND). Fans hard-wired. Rejected GH/XH/mixed, SMD PH, clones (*note: the 2P now follows the PDN part, see 2026-12-18*).

### 2026-11-24 — PDN I/O topology [shield, pdn-interface]

- Per PDN: replaceable jack breakout (3.3 V UART), on-board UART NFC, 4× WS2812-class with dedicated DIN level-shifted on the shield (74AHCT1G125), ESD on exposed lines, 15–25 cm cable, twin pinouts. Never UART0 (GPIO37/38).

### 2026-11-24 — Screen-control: active-low to GND, no extra UI parts [display-board]

- (Board merged into display-board 2026-12-19.) Encoder with switch + two buttons only, switches to GND, 5–15 cm cable, no IC.

### 2026-11-24 — Cooling: 5 V dual MOSFET + remote ambient TMP102 [shield, ambient-temp]

- 5 V fans, hard-wired, independent N-MOSFET PWM each (≤ 0.25 A/fan plan), threshold band + PWM curve, no tach. TMP102 on a short remote harness in enclosure air. Rejected 12 V fans, shared FET, P4 die temp as ambient.

### 2026-11-24 — Lighting: 74AHCT1G125 + JST + ~33 Ω series DIN [shield, neopixel]

### 2026-11-24 — Display: power-only JST, V5V star PPTC, MIPI on host, no touch [shield, display-board]

- 3–5 W planning band (backlight measure deferred). One resettable PPTC on the shield V5V star feeding all satellite 5 V loads. MIPI flex from the host's DSI connector to MIPI→LVDS on the display-board; shield carries no MIPI. PCAP touch unused, not routed.

### 2026-09-17 — Panel identified: Innolux HD101IA-01U [display-board]

- 10.1" 1280×800, LVDS 1-ch 8-bit 40-pin, 340 nit, WLED with integrated driver, 3.3 V logic ~0.79 W. Backlight watts unknown (`q-display-backlight`).

### 2026-09-17 — 11 NeoPixels on the fin board [neopixel]

- 11 LEDs; full white optional, firmware-capped (3.3 W peak).

### 2026-09-14 — Compute stays on the Waveshare host; this project is the interconnect shield + satellites

- Avoid designing a custom P4 board; satellites connect by cable because the kiosk is physically large.

### 2026-12-20 — Back to a 12 V input; three 600 mm 12 V noodles (supersedes the two 24 V entries below)

- **Role:** `/design-consultant`, user decision. The tested noodle was 1200 mm; the noodles to be used are at most 500 mm, and 600 mm **12 V** noodles are available. The user asked for the operating current at the same brightness and a return to a 12 V supply.
- **Decision:** (1) System input is **12 V** again (brick ≥ 12 V / 2.5 A, ≤ 13.2 V). Input rail V12V, noodle branch V12V_OUT (PPTC, no converter), block `central.v12-out`. The 24 V parts decision is reverted: AO4407A, SMBJ15A and the two TPS62933 bucks stay. (2) The three noodles are **600 mm, 12 V**, on the one `noodles` board and one keyed 7-pin cable (V12V_OUT×2, GND×2, NOODLE_PWM1/2/3 on GPIO40/41/42). (3) **Noodle current estimate:** the bench test gives 2.44 W / 1.2 m = 2.03 W/m; 0.6 m → 1.22 W; at 12 V that is **≈ 0.10 A each, 0.31 A / 3.7 W for three**. (4) **Max-capacity 12 V input: ≈ 19.3 W / 1.6 A** (22.2 W / 1.85 A if the LED cap fails); V5V 7.5 W / 1.5 A; V3V3 1.9 A.
- **Reopens:** `q-noodle-load` as an estimate to verify. **Closes:** `q-24v-parts`. **Restores** `q-pfet-vgs`, `q-barrel-spec` (12 V / 2.5 A brick), updates `q-fuse-ratings` (F1 hold ≥ 2.5 A, V12V_OUT PPTC hold ≥ 0.5 A) and `q-v12-connector`.
- **Assumptions:** same brightness per metre at 12 V as the 1200 mm test at 21 V, same efficacy. If the 12 V noodle is rated above ≈ 1.22 W, the duty is capped in firmware. A pure-voltage-scaled 12 V noodle at 12 V would draw 12/21 of the test current per metre, i.e. 0.116 × 12/21 × 0.5 = 0.033 A per 600 mm if it is a resistive cut-to-length strip, which would be dimmer than the test; the power-matched figure (0.10 A) is the planning number.
- **Affects:** `design.yaml`, `blocks/central.{power-input,v12-out,noodles-io}.yaml`, `constraints.md`, `architecture.md`, `open-questions.md`, `bom-targets.yaml`, `ic-selection.md`, research banners removed.

---

### 2026-12-20 — Noodles run straight from 24 V at the bench-tested 21 V / 0.116 A (supersedes the 12 V buck below)

- **Role:** `/design-consultant`, user decision. The user bench-tested one noodle at 21 V / 0.116 A (2.44 W), is satisfied with that brightness as the maximum, and chose "all three run from 24 V, no 12 V buck".
- **Decision:** (1) No 24→12 V buck and no 12 V or 5 V noodle rail. All three noodles are fed from **V24V_OUT** (a PPTC-protected branch off V24V after F1) and dimmed by low-side PWM. (2) The two noodle boards merge into **one `noodles` board** (3 FETs) on one keyed 7-pin cable: V24V_OUT×2, GND×2, NOODLE_PWM1/2/3 (GPIO40/41/42). The old board ids `noodle-12v` / `noodle-5v`, interconnects `ic-noodle-12v` / `ic-noodle-5v` and nets NOODLE12_PWM1/2, NOODLE5_PWM are gone. (3) Firmware caps the duty so the load sees ≈ 21 V (≈ 87 % by voltage, ≈ 77 % by power if resistive; tune by eye). (4) Max-capacity input is **≈ 23 W / 0.96 A at 24 V** (1.1 A if the LED cap fails); V5V drops to 7.5 W / 1.5 A.
- **Closes:** `q-noodle-load`, `q-5v-noodle-supply`, `q-buck-margin`. **Updates:** `q-noodle-connector`, `q-24v-parts` (noodle FETs ≥ 40 V; AO3400A is 30 V against a 26.4 V rail), `q-fuse-ratings`, `q-v12-connector`, `q-pptc-hold`, `q-barrel-spec` (brick ≥ 1.5 A).
- **Assumption to verify:** the other two noodles behave like the tested one at 21 V.
- **Alternatives rejected:** keeping the 24→12 V buck and a 5 V noodle supply (the tested noodle takes 21 V, no converter needed).
- **Affects:** `design.yaml` (rails, led-noodles load, board `noodles`, `ic-noodles`, `central.v24-out`, `central.noodles-io`, questions), `blocks/central.{v24-out,noodles-io,power-input}.yaml` (`central.v12-out` renamed `central.v24-out`), `constraints.md`, `architecture.md`, `bom-targets.yaml`, `ic-selection.md`, AO3400A and pin-map research.

---

### 2026-12-20 — 24 V input, 12 V noodle rail from a buck, noodles ≤ 0.4 A (the 12 V buck part is superseded by the entry above)

- **Role:** `/design-consultant`, user decision ("I actually need 24 V supplied to the FDN; each of the three noodles will not draw more than 0.4 A")
- **Decision:** (1) The system input is **24 V** (brick ≥ 24 V / 2 A, regulated, ≤ 26.4 V). The input rail is renamed **V24V**. (2) The two 12 V noodles stay 12 V and the 5 V noodle stays 5 V (assumption: the noodles themselves did not change), so the central board gains a **24→12 V buck** generating V12V_OUT (0.8 A). (3) Each noodle draws at most **0.4 A**: 12 V pair 9.6 W, 5 V noodle 2 W. (4) Max-capacity input is **≈ 29 W / 1.2 A at 24 V** (was 45 W / 3.8 A at 12 V).
- **Consequences:** `q-noodle-load`, `q-5v-noodle-supply`, `q-buck-margin` closed (V5V peak 9.5 W of 15 W). **12 V-class parts no longer fit:** Q1 AO4407A (30 V), D1 SMBJ15A, the two TPS62933 bucks (30 V class). A SMBJ26A-class TVS clamps ≈ 42 V, so the rest of the input chain must be ≥ 45 V (`q-24v-parts`, `q-pfet-vgs`). F1 ≥ 32 V hold ≥ 2 A, jack and J1 ≥ 3 A, barrel size must not accept a 12 V brick (`q-barrel-spec`). V12V_OUT connector relaxes to ≥ 1 A/pin; AO3400A on the noodle boards (30 V, 12 V max) is unaffected.
- **Alternatives rejected:** running the 12 V noodles from 24 V directly (the noodles are 12 V parts); keeping a 12 V input and adding a 24 V path (no 24 V load exists).
- **Affects:** `design.yaml` (externalPower, rails, central.power-input/v12-out/power-3v3, power-jack, ic-power-in, noodle currents, questions), `blocks/central.{power-input,v12-out,noodles-io}.yaml`, `constraints.md`, `architecture.md` (tree, budget, ratings), `open-questions.md`, `bom-targets.yaml` and the AO4407A/SMBJ15A/TPS62933 research notes (marked 12 V-class).

---

### 2026-12-20 — LED anodes on V3V3

- **Role:** `/design-consultant`, user decision
- **Decision:** LED anodes move from V5V to V3V3 on fin-leds and pdn-interface, matching the PDN (driver VCC and anodes on one rail). fin-leds cable pin 1 becomes V3V3 (0.4 A peak on V3V3, was V5V).
- **Consequences:** V5V no longer feeds any LEDs. V5V on the PDN cables (pin 1) has no load (`q-pdn-v5v`). The V3V3 buck carries about 0.4 A more at peak; still inside its 3 A rating. The PDN proves the headroom at 3.3 V with its own LED parts (`q-led-mpn`).
- **Affects:** `design.yaml` (central.lighting, ic-fin-leds, pdn-interface rails and nets), `blocks/central.{lighting,pdn-io}.yaml`, `constraints.md`, `open-questions.md`.

---

### 2026-12-20 — NFC over SPI, one fan PWM, LED drivers on I²C (PDN practice), Espressif datasheet read

- **Role:** `/design-consultant`, user decisions + the Espressif ESP32-P4 datasheet v0.7 (`datasheets/Esp32-p4_datasheet_en.pdf`, extracted)
- **Decision:** (1) **The MFRC522B on each pdn-interface talks SPI, not UART.** Shared SCK/MOSI/MISO (module SPI2: GPIO9/8/10) and one NFC_CS per port (GPIO7, 11). The PDN cable grows to **JST PH 14-pin** (S14B-PH-K-S): V5V, V3V3, GND, JACK_TX/RX/GPIO1/GPIO2, GND, SPI_SCK/MOSI/MISO, NFC_CS, I²C SDA/SCL; IRQ and NRSTPD are not routed. (2) **One `FAN_PWM` signal drives both fans**: a single AO3400A (central qty 2 → 1), one 100 Ω gate R, one 10 kΩ pull-down, one flyback Schottky ≥ 1 A. (3) **LEDs over I²C** was already done on 2026-12-19; checked against the PDN schematic (`pdn-interface-hardware/design-context/as-built.yaml`) and adopted its practice: REXT 3.3 kΩ, same VCC decoupling, no I²C pull-ups on the satellites, AD strap, shared SDB. (4) **GPIO map v3** (`research/ESP32-P4-Module/pins.md`): I²C moves 7/8 → 12/13, encoder 2/3/4, BTN 5/53, FAN_PWM 39, noodles 40/41/42, display reserve 43/44.
- **LED addressing and shutdown:** the PDN sets AD to GND on one driver and VCC on the other. FDN: pdn-interface solder jumper GND/VCC (0x3C PDN1, 0x3F PDN2), fin-leds AD → SCL (0x3D). SDB: PDN has a shared `LED_OFF` net with a 100 kΩ pull-down and a test point; FDN has no spare cable pin, so SDB is tied to V3V3 via 10 kΩ and the registers keep the outputs off until firmware writes them (`q-led-sdb`).
- **Anode rail left as is:** the PDN puts LED anodes and driver VCC on one rail; the FDN keeps anodes on V5V pending the OUTx abs-max (`q-led-mpn`, with a recommendation to follow the PDN if it is below 5.5 V).
- **Datasheet results:** USB Serial/JTAG on GPIO24/25 can flash the P4 (GPIO35 = 0, GPIO36 = 1), so `q-usb-programming` is largely confirmed; input levels 0.75/0.25 VDD (`q-p4-input-levels` closed); VO4 domain 1.65–3.6 V with a 3.3 V LDO option but no stated power-up level (`q-vo4-domain` stays open); strapping pins GPIO34–38; JTAG pins GPIO2–5 reused for the encoder and buttons; RMII dev-kit mapping valid.
- **Alternatives rejected:** a SPI port per PDN (the cable has no pins for a second MISO/SCK); an LED_OFF line instead of the second GND (kept as the fallback if the driver does not power up off); two FETs on one PWM (extra parts for no benefit).
- **Closes:** `q-p4-input-levels`; **updates** `q-pdn-cable-pins` (now 14-pin), `q-usb-programming`, `q-vo4-domain`, `q-led-address`, `q-led-sdb`, `q-led-mpn`; **adds** `q-nfc-spi`.
- **Affects:** `design.yaml` (central.pdn-io, central.cooling, pdn-interface blocks, ic-pdn-1/2), `blocks/central.{pdn-io,cooling,noodles-io,display-dsi,lighting,sensors-io}.yaml`, `constraints.md`, `architecture.md`, `bom-targets.yaml` (AO3400A qty, S10B note), `ic-selection.md`, `research/ESP32-P4-Module/pins.md`, `research/AO3400A/`. Satellite boards other than pdn-interface (and its cable) are unchanged.

---

### 2026-12-20 — Central board with the bare ESP32-P4-Module replaces the dev-kit shield

- **Role:** `/design-consultant`, user decision
- **Decision:** (1) The `shield` board (stack-on for the Waveshare ESP32-P4-Module-DEV-KIT) is replaced by **`central`**, a board that carries the bare **ESP32-P4-Module-32MB-U** (castellated, 88 pads, 3.3 V only, IPEX antenna). Satellite boards and their cable pinouts do not change. (2) Everything the dev kit supplied moves onto `central`: a **12→3.3 V TPS62933 buck from V12V** (module, PHY, logic, pull-ups); **USB-C** data-only on GPIO24/25 with USBLC6-2SC6, UART0 console header, EN and BOOT buttons, C6 download pads; **100M Ethernet** (IP101GRI + RJ45, user chose to add it) on RMII GPIO28–31, 34, 35, 49–52, copied from the dev kit schematic; a **DSI FPC connector** and ≤100 mm flex to display-board (new `ic-dsi`); the **only I²C pull-ups**. (3) External antenna on the -U variant (user choice). (4) GPIO budget is solved: 22 signals + 3 reserved fit; 0/1 (32 kHz crystal), 6 and 54 (C6 ties), RMII, USB and BOOT pins excluded; GPIO39–48 sit in the ESP_LDO_VO4 domain (1.8 V default) so only boot-safe outputs go there (fans, noodles, display reserve). The 12 V peak rises to ≈4.2 A (F1 hold ≥ 5 A, brick still ≥ 5 A); the V5V peak falls to 12–16 W because the host left that rail.
- **Alternatives rejected:** keeping the dev kit (GPIO limit, user choice); 3.3 V from V5V (a second conversion stage, heavier V5V buck); a CH343 USB-UART bridge (extra IC, USB Serial/JTAG on the P4 should suffice, `q-usb-programming`); pad antenna variant (RF layout on the board); Wi-Fi only (user asked for Ethernet).
- **Facts and caveats:** Waveshare publishes only a pin table and an image-only 2-page schematic, no current, decoupling or sequencing numbers; the module has its own 1.2 V buck, crystals and flash. Pad map and assumptions: `research/ESP32-P4-Module/`. Unchecked: C6 ties on GPIO6/54 (`q-c6-tie`), VO4 domain (`q-vo4-domain`), USB download (`q-usb-programming`), flash variant (`q-module-variant`).
- **Closes:** `q-gpio-margin`, `q-i2c-pullups`, `q-shield-outline`, `q-mp1658-vin`. **Supersedes** the 2026-12-14 "Host fed via 40-pin 5 V pins" and "Host swap to DEV-KIT" entries and the 2026-12-19 pin table (BTN1/BTN2 unassigned).
- **Affects:** `design.yaml` (board `shield` → `central`, new blocks `central.power-3v3`, `.module`, `.mcu-support`, `.ethernet`, `.display-dsi`, `ic-dsi`, host, rails, questions), all `blocks/central.*.yaml`, `constraints.md`, `architecture.md`, `open-questions.md`, `ic-selection.md`, `bom-targets.yaml` notes, `research/ESP32-P4-Module/`, `datasheets/ESP32-P4-Module-*.pdf`. Satellites touched only where they named the host: display-board DSI wording.
- **Note:** older entries in this log still say "shield" and "DEV-KIT"; read them as `central` and the module.

---

### 2026-12-19 — IS31FL3236A replaces NeoPixels; LED noodle boards added; PDN cable 12-pin; aux-12v retired

- **Role:** `/design-consultant`, answers from the user
- **Decision:** (1) **All RGB LEDs use the PDN's IS31FL3236A-QFLS2-TR (C246443) over I²C**: fin board (11 RGB, 33 channels) and the backlight of each pdn-interface board (4 RGB, 12 channels), RGB common-anode LEDs. The board `neopixel` is renamed **`fin-leds`**. The three 74AHCT1G125 level shifters and the three NeoPixel DIN GPIOs go away. (2) **`aux-12v` is retired**: it was an unnamed placeholder, the two 12 V LED noodles are that load. New boards **`noodle-12v`** (2 channels, V12V_OUT, keyed 6-pin cable with 2 PWM lines) and **`noodle-5v`** (1 channel, V5V, 4P JST PH), each with low-side AO3400A (reuse of the fan FET) driven by host-GPIO PWM. Planning load 1 A per noodle until `q-noodle-load`. (3) **PDN cable becomes 12-pin PH** (closes `q-pdn-cable-pins`); the freed DIN pin plus the second GND slot hold I²C SDA/SCL. (4) ambient-temp and uv-sensor stay two boards. (5) `q-link-protocol` left undecided; JACK_GPIO1/2 get header pins. (6) `q-gpio-margin` deferred: fit what fits, user may change host.
- **Alternatives rejected:** PWM from an I²C PWM IC on the noodle board (user chose three host GPIOs, accepting the GPIO cost); one noodle board for both voltages; one 12 V and signal cable each (kept one mixed keyed cable for fewer cables, 12 V and PWM pins in the same keyed housing, not JST PH); keeping WS2812 on any board.
- **Consequences:** V5V peak 14–19 W vs the buck's 15 W, driven by the 5 V noodle placeholder (`q-5v-noodle-supply`, `q-buck-margin`). 12 V peak ≈ 3.8 A: brick ≥ 5 A, jack ≥ 5 A, F1 hold ≥ 4.5 A (`q-fuse-ratings`). GPIO demand stays 22 vs 20: 3 noodle PWM replace 3 NeoPixel DIN, BTN1/BTN2 unassigned. One I²C bus now spans six cables (`q-i2c-bus-load`); three drivers need distinct addresses (`q-led-address`); no spare pin for SDB (`q-led-sdb`).
- **Superseded:** the 2026-11-24 "Lighting: 74AHCT1G125 + JST + 33 Ω series DIN" and "PDN I/O topology" NeoPixel parts; `q-din-idle`, `q-ws2812-mpn`.
- **Affects:** `design.yaml`, `constraints.md`, `research/ESP32-P4-Module-DEV-KIT/pins.md`, blocks `shield.pdn-io`, `shield.lighting`, `shield.v12-out`, `shield.noodles-io`; `bom-targets.yaml` notes (AHCT125, S10B, S3B stale: release at `/component-select`).

---

### 2026-12-19 — Layout kikit confirmed; power-jack in project; jack-breakout provisional; 5-pole link re-confirmed

- **Role:** `/design-consultant`, answers from the user
- **Decision:** (1) `layout: kikit` — one KiCad project, one sheet per board, KiKit split (closes `q-layout`). (2) The power-jack board is part of this project (closes part (a) of `q-board-split`). (3) jack-breakout stays a separate board **provisionally**. The user's rule: the breakout is justified only if no part both exposes a female 5-pole audio jack at the enclosure surface and mounts on the pdn-interface board. Quick search found 5-conductor 3.5 mm jacks (through-hole and SMD, e.g. Same Sky SJ3-35094AG, Kycon STX-3542-5N-G-TR, Amphenol ACJS-NV35-5) but no confirmed 5-pole panel/bushing-mount part; the Same Sky SJ1-353x IP67 series may have a 5-pin variant, unchecked. `/component-select` settles it; a bushing-mount 5-pole that fits the enclosure folds the breakout into pdn-interface. Other reasons to keep it: replaceable worn jack, the NFC antenna on pdn-interface wants its own keep-out and position. (4) Handheld link: 5-pole jack, TX, RX, GND, 2 GPIO — same as the 2026-12-19 decision above, no change.
- **Alternatives rejected:** `projects` layout (loses end-to-end cable checks in one schematic).
- **Still open:** `q-board-split` (c) aux-12v and (d) one or two sensor boards; `q-pdn-cable-pins`, `q-link-protocol`, `q-gpio-margin`.
- **Affects:** `design.yaml` (`layout`, power-jack and jack-breakout `status`, `openQuestions`), `open-questions.md`.

---

### 2026-12-19 — Screen controls merge into the display board; kiosk link uses a 5-pole jack

- **Role:** user decision (recorded before `/design-consultant`)
- **Decision:** (1) The **screen-control board is removed**; its encoder (EC11E18244A5) and two buttons (TS-1187A-B-A-B) move onto **display-board** as block `display-board.ui`. Pull-ups and series R stay on the shield. The 7P controls cable now ends on display-board (J2) beside the 2P power cable (J1). (2) The kiosk link uses a **5-pole 3.5 mm jack carrying TX, RX, GND and 2 GPIO**, on jack-breakout, joined to the handheld's 5-pole jack by a straight-through cable. Kiosk poles: T = JACK_RX, R1 = JACK_TX, R2 = JACK_GPIO1, R3 = JACK_GPIO2, S = GND. `JACK_DETECT` is retired; GPIO5/47 become JACK_GPIO1.
- **Consequences, open:** each PDN port needs one more signal, but the 10P cable is full (`q-pdn-cable-pins`). The host header goes from 20 needed / 20 free to **22 / 20** (`q-gpio-margin`). Two cables to display-board could become one (`q-display-cable`).
- **Closes:** `q-handheld-link`, `q-trrs-map`. Supersedes the 2026-12-14 JACK_DETECT entry and the 2026-11-24 screen-control board.
- **Affects:** `design.yaml` (boards, `ic-screen`, `ic-pdn-*`, `ic-jack-breakout`), `bom-targets.yaml`, `constraints.md`, blocks `shield.pdn-io`, `shield.screen-control-io`.

---

### 2026-12-18 — Project restarted as multi-board fdn-core-hardware; docs imported from fdn-v2-hardware and the PDN projects

- **Role:** setup (documentation import, before `/design-consultant`)
- **Decision:** (1) The FDN kiosk is redesigned from scratch in `fdn-core-hardware` as a **multi-board KiCad project**, drafted as `layout: kikit`. (2) The old project's `system.satellites` became boards: shield, power-jack, pdn-interface ×2, jack-breakout ×2, screen-control, neopixel, uv-sensor, ambient-temp, display-board. Fans, `aux-12v`, the panel and the host stay off-board. Every cable became an `interconnects` entry with the pinouts locked in fdn-v2-hardware. (3) Carried over unchanged: the 15 ic-locked parts with their datasheets, extractions and research packs, the host DEV-KIT pin map, and every decision below that was still in force on 2026-12-15. (4) New rule: **reuse exact PDN parts** (pdn-core-hardware, pdn-interface-hardware) where a need matches, since both products are ordered from the same manufacturer. First application: the display 2P PH header S2B-PH-K-S (C173752) gives way to the PDN's PH-2AW (C16965), to be locked and fetched at `/component-select`.
- **Dropped as superseded:** PoE power architecture and backup ladder, the ≤10 W @ 5 V cap, the ESP32-P4-WIFI6-POE-ETH host research and schematic, the "power-jack board is a separate project" note (now a board here, to confirm), and the old shield schematic sheets (redesign starts from a blank sheet).
- **Found in the PDN projects:** the handheld's link jack is a **5-pole** 3.5 mm jack (T = TX, R1 = RX, R2/R3 = GPIO, S = GND) with 470 Ω series and SRV05-4 ESD on the handheld. That contradicts the old 4-pole TRRS + grounded-spare-pole `JACK_DETECT` assumption → `q-handheld-link` (`research/PDN-handheld/interfaces.md`).
- **Not decided here:** board boundaries (`q-board-split`), layout (`q-layout`). `/design-consultant` reconfirms everything marked `status: carried-over`.
- **Affects:** all files in this project.

---
- [2026-12-21] TPS62933DRLR pack extended with 3.3 V instance (31.6k/10.0k FB, 4.7 µH, 3×22 µF) for central.power-3v3.

- **2026-12-21 (review): no ESD on the noodle PWM lines.** `central.noodles-io` gets 100 Ω series resistors only (user decision), consistent with q-protection-scope (ESD only where a line leaves the enclosure). `design.yaml` line 249 still says "100 Ω series + ESD at the connector": reword at the next `/design-consultant` session.

- **2026-12-21 (consultation): J_DSI pins 11–15 assigned.** 11 I2C_SCL, 12 I2C_SDA, 13 GND, 14 DSI83_RST (GPIO43), 15 BL_PWM (GPIO44). Rejected: RPi 3V3 on 14/15 (display-board makes its own 3.3 V from V5V; a second 3.3 V source on the flex would back-feed); a dedicated I²C pair on the 7P ic-screen cable (already full, and the DSI83 must be configured before the DSI link is used). GND at 13 separates the I²C pair from the reset line. Level translation stays on display-board (q-dsi83-levels). If the panel needs no backlight control, pin 15 becomes a second GND.
