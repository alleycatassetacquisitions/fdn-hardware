# IC selection

Owner: `/component-select` **IC mode**, after `/design-consultant` locks architecture.

Only ICs and electromechanical parts belong here. Passives go in `passive-bom.md` **after** schematic review.

Imported 2026-12-18 from fdn-v2-hardware. Every locked part below keeps its MPN, LCSC, global-library symbol and footprint, datasheet in `datasheets/` and (for ICs) its research pack. Full selection rationale is in the old `ic-selection.md`. Board ids are the new ones.

## Locked (carried over)

| MPN | LCSC | Board (qty) | Role | Locked | Research |
|-----|------|-------------|------|--------|----------|
| TPS62933DRLR | C3200405 | central | 12→5 V 3 A buck | 2026-12-14 | done |
| AO4407A | C16072 | central | 12 V reverse-polarity P-FET | 2026-12-14 | done |
| SMBJ15A | C83846 | central | 12 V input TVS | 2026-12-14 | done |
| MF-MSMF200L-2 | C89650 | central | V5V star PPTC (`q-pptc-hold`) | 2026-11-24 | done |
| SN74AHCT1G125DBVR | C7484 | central (3) | NeoPixel DIN 3.3→5 V | 2026-11-24 | done |
| AO3400A | C20917 | central (2) | fan low-side PWM | 2026-11-24 | done |
| 2.54-2*20 | C2977589 | central | 40-pin female header, 8.5 mm | 2026-11-24 | n/a |
| S10B-PH-K-S(LF)(SN) | C157947 | central (2) | PDN cables, central end | 2026-11-24 | n/a |
| S7B-PH-K-S(LF)(SN) | C157917 | central | screen-controls cable to display-board, central end | 2026-11-24 | n/a |
| S4B-PH-K-S(LF)(SN) | C157926 | central (2) | ambient + UV cables, central end | 2026-11-24 | n/a |
| S3B-PH-K-S(LF)(SN) | C157929 | central | NeoPixel cable, central end | 2026-11-24 | n/a |
| MFRC522B | C41361613 | pdn-interface (1 each) | NFC reader, UART | 2026-11-24 | **blocked** (`q-mfrc522b-extract`) |
| LTR-390UV-01 | C492374 | uv-sensor | UVA + ALS, I²C 0x53, **0 JLC stock** | 2026-12-15 | done |
| TMP102AIDRLR | C99269 | ambient-temp | ambient temp, I²C 0x48 | 2026-11-24 | done |
| EC11E18244A5 | C255515 | display-board | encoder + push switch | 2026-12-15 | done |
| TS-1187A-B-A-B | C318884 | display-board (2) | tact buttons | 2026-12-15 | done |

Dropped at import: **S2B-PH-K-S(LF)(SN) / C173752** (display 2P), replaced by the PDN standard PH-2AW below.

## Not yet chosen

Every board still has unchosen parts; `uv run python scripts/run_step.py worklist --phase ic` lists them.

- **central:** J1 keyed 12 V input connector, V12V_OUT connector, F1, branch PPTC, flyback diodes ×2, ESD for sensor and PDN lines.
- **power-jack:** barrel jack, output connector (mates J1).
- **pdn-interface:** WS2812-class LED, PH 10P mating header, crystal for MFRC522B, connector to jack-breakout, ESD.
- **jack-breakout:** 3.5 mm 5-pole jack (T/R1/R2/R3/S), 4-line ESD, connector to pdn-interface.
- **neopixel / uv-sensor / ambient-temp / display-board (2 headers):** satellite-end PH headers. Also neopixel: WS2812-class LED. display-board: MIPI→LVDS bridge, 3.3 V regulator, DSI FPC, LVDS connector.
- **Every PH cable:** housings (PHR-n) and crimps (SPH-002T-P0.5S class), chosen as mating sets.

## Changes 2026-12-19 (to process at `/component-select`)

- **Add:** IS31FL3236A-QFLS2-TR (C246443, PDN part; pdn-interface ×2, fin-leds ×1), S12B-PH-K-S(LF)(SN) (PDN cable, central end ×2, plus the pdn-interface end), S6B-PH-K-S(LF)(SN) (fin-leds cable), RGB common-anode LED (`q-led-mpn`), noodle connectors (`q-noodle-connector`), V12V_OUT 6-pin keyed connector.
- **Reuse:** AO3400A (C20917) on the fan FET; also on the noodles board ×3 (12 V rail, 600 mm noodles ≈ 0.10 A each).
- **Release (no longer used):** SN74AHCT1G125DBVR (C7484, ×3), S10B-PH-K-S(LF)(SN) (C157947), S3B-PH-K-S(LF)(SN) (C157929).

## Changes 2026-12-20 (session 4: NFC SPI, one fan PWM; to process at `/component-select`)

- **Replace:** the PDN cable connector S12B-PH-K-S(LF)(SN) → **S14B-PH-K-S(LF)(SN)** (central ×2 plus the pdn-interface end ×2; the 2026-12-19 "Add" above now means the 14P). S10B stays on the release list.
- **Change qty:** AO3400A on central 2 → 1 (one FET drives both fans); noodle boards unchanged (2 + 1).
- **Check:** the fan flyback Schottky must be ≥ 1 A (the PDN's LBAT54HT1G is 200 mA); LED part: reuse NH-Z1921RGBA-SG (C2874118) or FM-3510RGBA-SG (C727903) from the PDN if the package fits (`q-led-mpn`).
- **Datasheet-research:** MFRC522B SPI-mode straps and MISO tri-state (`q-nfc-spi`, text PDF needed), IS31FL3236A AD table, power-up state and OUTx abs-max (`q-led-address`, `q-led-sdb`, `q-led-mpn`).

## Changes 2026-12-20 (central board replaces the shield; to process at `/component-select`)

- **Add:** ESP32-P4-Module-32MB-U (Waveshare, soldered; check LCSC/JLC availability, else hand-solder or consign; footprint from Waveshare's land-pattern zip), IP101GRI (Ethernet PHY, as on the dev kit), 25 MHz crystal, RJ45 with 100M magnetics (no PoE), Ethernet ESD array (dev kit: RClamp0524PATCT), USBLC6-2SC6 (C2827654, PDN part, USB ESD), USB-C receptacle (candidate: PDN's TYPEC-304-ACP16 C2982555), EN and BOOT tact switches (candidate: TS-1187A-B-A-B, already locked), DSI FPC connector (15-pin 1.0 mm assumed), external 2.4 GHz antenna + IPEX cable.
- **Reuse:** TPS62933DRLR now ×2 on central (5 V and 3.3 V bucks).
- **Release (no longer used):** 2.54-2*20 (C2977589, DEV-KIT stack header).

## Shared parts with PDN

Both products are ordered from the same manufacturer. **When a need matches one of these, use this exact part** (constraints.md). None are in this machine's global library yet, so `fetch-part --lcsc-id <C…>` at lock time.

| MPN | LCSC | Used in PDN as | Candidate use in FDN | Status here |
|-----|------|----------------|----------------------|-------------|
| PH-2AW (BOOMELE) | C16965 | battery connector, PH 2.0 2P RA (core B+/-1) | any other 2P PH (no longer the display header, 2026-12-22) | **adopted as intent**; lock + fetch at component-select |
| SRV05-4-P-T7 | C85364 | link-jack ESD (interface TV2/TV3) | ESD on PDN link lines, jack-breakout, I²C sensor ports (`q-protection-scope`) | candidate |
| PRTR5V0U2X | C2827688 | 2-line ESD (core D3) | ESD on 2-line ports (I²C sensor cables) | candidate |
| USBLC6-2SC6 | C2827654 | USB ESD (core D1) | **USB-C ESD on central (2026-12-20)** | candidate |
| LBAT54HT1G | C12744 | Schottky (core D4, D8) | small-signal Schottky; **200 mA**: check before using as fan flyback (≤ 0.25 A fans) | candidate, check rating |
| JK-MSMD500L-6 | C5224418 | PPTC on F1812 (core F1) | V5V star PPTC replacement under `q-pptc-hold` (same F1812 footprint) — verify hold/trip/voltage | candidate |
| AO3415A | C133233 | P-FET (core Q1) | not suitable for 12 V reverse polarity (Vds −20 V, gate drive): AO4407A stays | rejected for Q1 |
| MMBT2222A | C916372 | NPN, motor drive (interface Q2) | general NPN if one is needed | candidate |
| ESP32-S3-WROOM-1-N8R8 | C2913201 | handheld MCU | none (host is the ESP32-P4-Module) | n/a |
| TYPEC-304-ACP16 | C2982555 | USB-C receptacle | **central USB-C (data only)** if it fits the enclosure | candidate |
| DF40C-50DS/DP-0.4V(51) | C424646 / C424645 | PDN board-to-board | none (FDN boards are cabled) | n/a |

PDN generic placeholders still unchosen on their side (cannot be reused yet): LEDs D6/D7, switches SW1/SW3/SW4/SW5, 5-pole jacks J1/J2, NTC1, test points. If the PDN locks a tact switch or the 5-pole jack first, standardize on it. The jack especially: both ends now use a 5-pole jack (2026-12-19), so one part should serve the handheld J1/J2 and the kiosk jack-breakout; choose it jointly with the PDN design.

## IC intake 2026-12-20 (component-select, mode A, every board)

Worklist before: 7 parts in phase `ic`, 15 interconnect ends unchosen. After: **ic 0, interconnect ends 0.**
JLC figures from the local Konnect database, 2026-12-20.

### Parts locked

| Board(s) | Block / cable | MPN | LCSC | Stock | Library | Rationale |
|----------|---------------|-----|------|-------|---------|-----------|
| central | central.module | ESP32-P4-Module-32MB-U | — (off-JLC) | — | **no symbol/footprint yet** | Not sold by JLC/LCSC; buy from Waveshare, hand-solder or consign. Land pattern from Waveshare's zip, built by hand |
| central | central.ethernet | IP101GRI | C703537 | 17.4k | imported | Same PHY as the dev kit, so the RMII circuit lifts as-is. Rejected WIZNET-branded C910373 (1.2k, $1.76) |
| central | central.mcu-support | USBLC6-2SC6 | C2827654 | 165k | imported | Exact PDN part (core D1), 5 V, 0.35 pF |
| pdn-interface ×2, fin-leds | *.leds | IS31FL3236A-QFLS2-TR | C246443 | 4.1k | imported | Exact PDN part; VCC 2.7–5.5 V runs on V3V3 |

### Interconnects (mating sets)

| Cable | Both ends | LCSC | Housing + crimp | Why |
|-------|-----------|------|-----------------|-----|
| ic-power-in (12 V, 1.85 A) | B2P-VH(LF)(SN) | C160315 | VHR-2N-BK C595405 + SVH-21T-P1.1 C160349, 20 AWG | 10 A/pin, positive lock; VH 3.96 mm cannot mate PH or XH |
| ic-noodles (12 V + 3 PWM) | B7B-XH-A(LF)(SN) | C144398 | XHP-7 C144406 + SXH-001T-P0.6 C140573, 24 AWG | 3 A/pin for 0.18 A; XH 2.5 mm, a different family from J1 (VH) and the PH ports |
| ic-pdn-1/2 | S14B-PH-K-S(LF)(SN) | C157938 | PHR-14 C157958 + SPH-002T-P0.5S C111515 | Pinout fixed at 14P; **JLC stock 361**, PHR-14 LCSC stock 23 (buy housings from a distributor) |
| ic-jack-breakout | S5B-PH-K-S(LF)(SN) | C157923 | PHR-5 C265394 + SPH | jack-breakout stays a board: no 5-pole jack locked with the PDN yet |
| ic-dsi | AFA07-S15FCC-00 (JUSHUO, 15P 1.0 mm, bottom contact) | C262349 | 15P 1.0 mm FFC ≤ 100 mm, off-JLC | RPi DSI form; Type B FFC for pin 1 → pin 1 with both connectors top-side facing each other (confirm at layout) |
| ic-screen | S7B-PH-K-S(LF)(SN) (already locked) | C157917 | PHR-7 C157951 + SPH | — |
| ic-fin-leds | S6B-PH-K-S(LF)(SN) | C157920 | PHR-6 C157952 + SPH | 2 A/pin for 0.4 A |
| ic-display-power | S4B-PH-K-S(LF)(SN) | C157926 | PHR-4 C111514 + SPH | 4P since 2026-12-22 (V5V, V3V3, GND×2); was PH-2AW 2P |
| ic-ambient, ic-uv | S4B-PH-K-S(LF)(SN) (already locked) | C157926 | PHR-4 C111514 + SPH | — |

Housings and crimps are in `bom-targets.yaml` as `kind: cable` entries and in `design.yaml` `interconnects[].cable.parts`.

### Released (no board uses them)

SN74AHCT1G125DBVR C7484, 2.54-2*20 C2977589, S10B-PH-K-S(LF)(SN) C157947, S3B-PH-K-S(LF)(SN) C157929. The planned S12B was never locked.

### Left open by this session

- **ESP32-P4-Module-32MB-U symbol and footprint** must be built by hand (Waveshare land-pattern zip + `research/ESP32-P4-Module/pins.md`).
- **Datasheet PDFs** that could not be downloaded by script (LCSC, JST and mirrors return HTML): IP101GRI (IP101G family datasheet → `datasheets/IP101GRI.pdf`), JST PH / VH / XH catalogues, BOOMELE PH-2AW, JUSHUO AFA07. USBLC6-2SC6 uses ST's datasheet as reference.
- `q-pdn-v5v`: 14P kept; whether pin 1 stays V5V, becomes a spare or GND is a `/design-consultant` call.
- Block `needs:` that are not worklist rows yet (no MPN intent in `design.yaml`): F1 and V12V_OUT PPTCs, fan flyback Schottky, RJ45 magjack, 25 MHz crystal, Ethernet ESD, USB-C receptacle (PDN TYPEC-304-ACP16 C2982555 candidate), EN/BOOT switches, MFRC522B crystal, RGB LED (`q-led-mpn`), SRV05-4 / PRTR5V0U2X ESD, barrel jack, 5-pole jack, display bridge + regulator + LVDS connector, antenna.

## IC intake 2026-12-20, second batch (component-select, mode A, every board)

Worklist before: 10 parts in phase `ic`. After: **ic 0, interconnect ends 0.** JLC figures from the local Konnect database, 2026-12-20. All 10 symbols and footprints imported with `fetch-part`.

| Board(s) | Block | MPN | LCSC | Stock | Library | Rationale |
|----------|-------|-----|------|-------|---------|-----------|
| central | central.power-input (F1) | **TLC-MSMD250/16** (was MF-MSMF250/16X-2) | C262033 | 918 | imported | 1812, 2.5 A hold / 5 A trip, 16 V, $0.10. Bourns MF-MSMF250/16X-2 (C210838) has the same ratings but JLC stock 14; user chose the TLC clone 2026-12-20 |
| central | central.v12-out | MF-MSMF050-2 | C17313 | 91.7k | imported | 0.5 A hold, 1812, $0.095. JLC text says 15 V, Bourns Vmax is 60 V; both ≥ 16 V |
| central | central.ethernet | HR911105A | C12074 | 110k | imported | RJ45 + 100M magnetics + LEDs, no PoE, $1.73 |
| central, jack-breakout | central.ethernet, jack-breakout.jack | SRV05-4-P-T7 | C85364 | 70.7k | imported | Exact PDN part, ProTek, 5 V, 3.5 pF |
| central | central.cooling | SS14 | C2480 | 2.0M | imported | MDD 1 A / 40 V, Basic, fans ≈ 0.5 A total |
| central | central.mcu-support | TYPEC-304-ACP16 | C2982555 | 73.7k | imported | Exact PDN part, data only |
| pdn-interface (4), fin-leds (11) | *.leds | NH-Z1921RGBA-SG | C2874118 | 58.7k | imported | Exact PDN part. Max R 15 / G 8 / B 5 mA: firmware cap per channel |
| jack-breakout | jack-breakout.jack | PJ-603-6A | C145809 | 184 | imported | 5-pole TRRRS. **Imported footprint is through-hole** though JLC lists SMD; pole map and land pattern unverified (no datasheet yet, `q-link-jack`) |
| display-board | display-board.bridge | **SN65DSI83ZXHR** (was ZQER) | C2871688 | 69 | imported | ZQER (C702002, 0.65 mm BGA) has JLC stock 0. ZXHR is 5x5 mm, 0.5 mm pitch BGA, $6.45. User chose ZXHR 2026-12-20. Fine-pitch BGA on 2 layers: check fab via rules |
| display-board | display-board.power | AP2112K-1.8TRG1 | C176944 | 30.7k | imported | 600 mA 1.8 V LDO off 3.3 V, dropout 0.5 V at 600 mA |

Rejected: SN65DSI83TPAPRQ1 (HTQFP-64, automotive, $11.2, stock 19); LT9211C kept as the design-consultant alternative.

### Datasheets

Downloaded and extracted: AP2112K-1.8TRG1, SN65DSI83ZXHR. **8 parts blocked by HTTP 403** (listed in `datasheets/MISSING.md`): HR911105A, MF-MSMF050-2, NH-Z1921RGBA-SG, PJ-603-6A, SRV05-4-P-T7, SS14, TLC-MSMD250/16, TYPEC-304-ACP16. All have `research: false`, so no research pack is needed, but PJ-603-6A (pole map) and HR911105A (LED/shield pinout) need their PDFs before drawing.

### Research handoff

`/datasheet-research` for AP2112K-1.8TRG1 and SN65DSI83ZXHR, plus the earlier IP101GRI, IS31FL3236A-QFLS2-TR, MFRC522B and USBLC6-2SC6 rows.

## Part intake 2026-12-20, third batch (component-select, mode A, every board)

Worklist `--phase part` before: 0 pending, because the remaining choices were free-text block `needs:` the worklist does not parse. Converted to block `parts:` entries in `design.yaml`, so they are tracked now. JLC figures from the local Konnect database, 2026-12-20.

| Board(s) | Block | Kind | MPN | LCSC | Stock | Library | Rationale |
|----------|-------|------|-----|------|-------|---------|-----------|
| central | central.ethernet | crystal | 7U25000E20UCG (SJK) | C251615 | 5.9k | imported | 3225, CL 20 pF, ESR 40 Ω max: meets IP101GRI Table 14 (ESR ≤ 40 Ω, CL 20 pF, ±50 ppm). $0.097 |
| pdn-interface ×2 | pdn-interface.nfc | crystal | 7U27120E10UCG (SJK) | C251622 | 3.3k | imported | 3225, CL 10 pF, ESR 40 Ω max: meets NXP MFRC522 Table 153 (CL 10 pF, ESR ≤ 100 Ω). $0.128 |

Rejected: YXC X322525MOB4SI C9006 (JLC Basic, 330k stock, but ESR 50 Ω exceeds the IP101GRI's 40 Ω). TAITIEN / NDK 25 MHz parts cost more and offer no advantage.

Datasheets added: `7U25000E20UCG.pdf`, `7U27120E10UCG.pdf` (SJK, from JLC's vendor link), and `MFRC522_NXP.pdf` (NXP text datasheet, extracted). That gives research a text source for the MFRC522B scans (q-mfrc522b-extract).

Still not chosen: barrel jack (q-barrel-spec), 3× noodle connector (q-noodle-connector), 40-pin LVDS panel connector (q-panel-datasheet).

### Same session: user decisions (2026-12-20)

| Board | Block | Kind | MPN | LCSC | Stock | Library | Rationale |
|-------|-------|------|-----|------|-------|---------|-----------|
| power-jack | power-jack.input | connector | DC-005-5A-2.0 (XKB) | C381116 | 45k | imported | 5.5/2.1 (2.0 mm pin), THT right-angle, 5 A vs 1.85 A worst case. User's pick. Rejected Hroparts DC-005C-20A C84007 (3 A) and BOOMELE DC-005 2.0 C16214 (1 A) |
| noodles ×3 | noodles.drive | connector | B2B-XH-A(LF)(SN) | C158012 | 326k | imported | Noodles have bare leads (user), so they are re-terminated with XHP-2 (C144401) + SXH-001T-P0.6. Same XH family as the 7P noodle cable, so no new crimp tool; cannot mate with PH |

Closes q-barrel-spec (5.5/2.1 centre-positive) and q-noodle-connector (connector type). Noodle board placement in the enclosure is still open.

Datasheets: DC-005-5A-2.0.pdf (one-page drawing, image only) and B2B-XH-A_LF_SN.pdf (JST XH catalogue; XHP-2 points to it). Both came from JLC's vendor links and are extracted. The 8 PDFs that were missing last session are in place and extracted too.

System-level parts were added to `design.yaml` top-level `parts:` (user accepted): 12 V brick, IPEX 2.4 GHz antenna, 15P 1.0 mm Type-B FFC, 2 fans, HD101IA-01U panel, 3 noodles. None is in the JLC assembly database, so each still needs a supplier.

### Same session: screen controls (2026-12-20)

- **BTN1/BTN2 → panel-mount pushbuttons** (user). A 1.5 mm-actuator SMD tact switch only works with the board right behind the panel. Panel buttons on leads plug into an **S4B-PH-K-S(LF)(SN)** header on display-board (BTN1, GND, BTN2, GND; same part as ic-ambient/ic-uv), with a PHR-4 + 4× SPH harness. Button shortlist (taste call, user to pick): CIT BH16NFSBX (16 mm stainless, solder lug, Digi-Key), E-Switch PV2H240SS (16 mm, solder lug). Neither is in the JLC assembly database.
- **TS-1187A-B-A-B** is now on central only (EN + BOOT, qty 2). The BOM previously showed only display-board qty 2, which was wrong.
- **Encoder EC11E18244A5** stays PCB-mounted (user). Shaft decoded from the Alps product-line table: 6 mm flat (D), 20 mm. Knob shortlist: Cliff FC7258 (KMK10E, aluminium, 6 mm D bore).

### Same session: screen controls go SMD (2026-12-20, supersedes the panel-mount plan above)

The user mounts display-board directly behind the enclosure panel, so the controls reach through it. The panel-mount buttons, the S4B-PH header and the PHR-4 harness were dropped.

| Board | Block | Kind | MPN | LCSC | Stock | Library | Rationale |
|-------|-------|------|-----|------|-------|---------|-----------|
| display-board | display-board.ui | encoder | EC11J1525402 (Alps) | C209762 | 864 | imported | Reflow SMD EC11. Body 4.5 mm, smooth ø9 collar to 14.5 mm (a panel hole around it carries the knob's side load), 6 mm D-shaft to 24.5 mm. 30 detents / 15 pulses (user accepted), push switch, 100 N push-pull. Same A/C/B + D/E contacts as the EC11E, so the central-board circuit is unchanged |
| display-board ×2 | display-board.ui | button | TS-1102S-C-M-B (XKB) | C381050 | 5.6k | imported | 6×6 mm SMD, 300k cycles, 2.6 N. **Height placeholder (10 mm)**: the family runs 4.3–10 mm on one footprint; pick the code once the panel depth is known |

Released: EC11E18244A5 C255515 (THT). PDN reference: the PDN's SW1/SW3/SW4/SW5 are generic `SW_SPST` symbols with no part chosen, so there is nothing to reuse yet. Propose TS-1102S as the shared button for both products.
Rejected for the encoder: EC11J152540Z (stock 9), Bourns PEC11J-9220F (stock 3/44).

### Part intake: system parts (2026-12-21)

| Board | Block | Kind | MPN | LCSC | Stock | Library | Rationale |
|-------|-------|------|-----|------|-------|---------|-----------|
| display-board | display-board.ui | mechanical | FC7258 (Cliff KMK10E) | off-board (Digi-Key 4654-FC7258-ND) | ~220-300 | none | Shortlisted 2026-12-20; 6 mm D bore, knurled aluminium, 12.5 mm high. 6-week lead time |

Still open this session: HD101IA-01U connector (q-panel-datasheet), fans (q-fan-mpn), noodles (q-noodle-load); FFC, antenna and 12 V brick awaiting the user's confirmation of candidates.

User confirmed 2026-12-21: 12 V brick **GST36U12-P1J** (Digi-Key), antenna **ANT-2.4-FPC-SF100UF** (Digi-Key, TE Linx), FFC **FC-1.0B-15P-100mm** (LCSC C5242919, ic-dsi). All off-board, part-locked. FFC contact side unverified; GST36 output tolerance vs 13.2 V unverified.


## 2026-12-21 — central.mcu-support headers (JC6, JUART)

- **Decision:** XFCN PZ254V-11-04P (C2691448) for JC6, PZ254V-11-03P (C2937625) for JUART. Kind connector, board central, `part-locked`.
- **Specs:** 1xN 2.54 mm straight THT, 3 A/pin, gold-flash brass. Stock 860k / 771k, extended. Footprints global:HDR-TH_4P-P2.54-V-M and HDR-TH_3P-P2.54-V-M_PZ254V-11-03P (imported via fetch-part).
- **Why:** flash and console headers need nothing beyond 2.54 mm pins. Same family, deepest stock. Replaces the generic Connector:Conn_01x04_Pin / 01x03_Pin symbols.
- **Alternatives rejected:** red/yellow colour variants and the A40 variants (stock under 11k, same part).
