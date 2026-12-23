# MFRC522B — pins

Source: NXP `datasheets/extracted/MFRC522_NXP/tables/page-06-7-1pin-descriptiontable-3-pin-description.yaml`, `page-07-table-3-pin-description-continued.yaml`, interface straps from `page-09-…table-5-connection-protocol-for-detecting-different-interface-typ.yaml`. Clone pin names come from the imported symbol `MFRC522B` in `global.kicad_sym`. The clone datasheets are image-only, so the NXP function is assumed for every pin.

## Pin table

| Pin | NXP name | Clone symbol name | Type | Function in SPI mode | External parts (by role) | Strapping / config |
|-----|----------|-------------------|------|----------------------|--------------------------|--------------------|
| 1 | I2C | **A1** | in | Interface select | tie to GND | **LOW for SPI. Must not float** |
| 2 | PVDD | PVDD | power | Digital I/O supply | 100 nF to PVSS | V3V3 (≤ DVDD) |
| 3 | DVDD | DVDD | power | Digital core supply | 100 nF to DVSS | V3V3 |
| 4 | DVSS | DVSS | ground | Digital ground | — | GND |
| 5 | PVSS | PVSS | ground | I/O ground | — | GND |
| 6 | NRSTPD | NRSTPD | in | Reset (rising edge) / hard power-down (LOW) | 10 kΩ pull-up to V3V3 + 100 nF to GND | **Must be HIGH to run. Must not float** |
| 7 | MFIN | **SIGIN** | in | MIFARE serial input (unused) | tie to GND (recommendation, datasheet silent) | — |
| 8 | MFOUT | **SIGOUT** | out | MIFARE serial output (unused) | none | NC |
| 9 | SVDD | SVDD | power | MFIN/MFOUT supply | 100 nF | V3V3 |
| 10 | TVSS | TVSS | ground | TX1 output-stage ground, antenna network return | C0/C2 return | GND |
| 11 | TX1 | TX1 | out (RF) | Antenna driver 1 | L0 (EMC filter) | — |
| 12 | TVDD | TVDD | power | Transmitter supply (60–100 mA) | 100 nF + 10 µF | V3V3 (same as AVDD/DVDD) |
| 13 | TX2 | TX2 | out (RF) | Antenna driver 2 | L0 (EMC filter) | — |
| 14 | TVSS | TVSS | ground | TX2 output-stage ground | as pin 10 | GND |
| 15 | AVDD | AVDD | power | Analog supply | 100 nF to AVSS | V3V3 |
| 16 | VMID | VMID | power (ref) | Internal reference | Cvmid to GND, R1 to RX | do not load |
| 17 | RX | RX | in (RF) | Receiver input | R1 to VMID, R2 + CRx from the TX1 filter node | — |
| 18 | AVSS | AVSS | ground | Analog ground | — | GND |
| 19 | AUX1 | **AUX** | out | Test output | none (optional test pad) | NC |
| 20 | AUX2 | **NC** | out | Test output | none | NC (harmless either way) |
| 21 | OSCIN | OSCIN | in | Crystal / external clock in | crystal + load cap | — |
| 22 | OSCOUT | OSCOUT | out | Crystal out | crystal + load cap | — |
| 23 | IRQ | IRQ | out | Interrupt (open-drain at reset) | none (not routed) | NC (see `interfaces.md`) |
| 24 | SDA/NSS/RX | **ALE** | in | **NSS** (SPI chip select, active low) | 10 kΩ pull-up to V3V3 at this board | from `NFC_CS` |
| 25–28 | D1–D4 | D1–D4 | I/O | Test port (unused in SPI) | none | NC (Table 5 lists "–" for SPI) |
| 29 | D5/ADR_1/SCK/DTRQ | D5 | in | **SCK** | none | from `SPI_SCK` |
| 30 | D6/ADR_0/MOSI/MX | D6 | in | **MOSI** | none | from `SPI_MOSI` |
| 31 | D7/SCL/MISO/TX | D7 | out | **MISO** | 100 Ω series (no buffer on test boards, user 2026-12-20) | to `SPI_MISO` |
| 32 | EA | **A0** | in | Interface select | tie to V3V3 (PVDD) | **HIGH for SPI. Must not float** |
| EP (33) | heatsink pad | EP | — | Thermal pad | GND | "connection not necessary; optional to DVSS" (`pages/page-07.md` note [3]): connect it to GND for thermal and mechanical reasons |

Types: `in`, `out`, `I/O`, `power`, `ground`.

## Clone vs NXP — differences to flag

| Item | NXP | Clone (symbol only) | Consequence |
|------|-----|---------------------|-------------|
| Pin 1 | `I2C` (interface select) | `A1` | The name suggests an address pin. Unconfirmed. Strap it per NXP (LOW), but give it a way to change (see below) |
| Pin 32 | `EA` (interface select / I²C address mode) | `A0` | Same as above. Strap HIGH per NXP |
| Pin 24 | `SDA/NSS/RX` | `ALE` | Name hints at a parallel-bus heritage. Assumed to be NSS |
| Pin 20 | `AUX2` | `NC` | Leave unconnected in both cases |
| Pins 7/8 | `MFIN/MFOUT` | `SIGIN/SIGOUT` | Same function, different name |
| Pin numbering, supplies, RF, oscillator | — | same numbers and names | Pin-compatible as far as the symbol shows |

The symbol names come from the LCSC/EasyEDA import, not from the clone datasheet, so they may just be a copied naming scheme. **Recommendation (critical):** draw the two interface-select straps through **0 Ω resistors or 3-pad solder jumpers** (pin 1: GND default / V3V3 alternate; pin 32: V3V3 default / GND alternate). Then a clone that reads its straps differently can be fixed on the bench without a respin. Both pins are plain CMOS inputs with ±1 µA leakage (`tables/page-75-table-153-characteristics.yaml`, "Pins EA, I2C and NRSTPD"), so a direct tie or a 0 Ω is enough; no pull resistor is needed.

## Groups

### Power pins

- **AVDD (15), DVDD (3), TVDD (12):** NXP requires **the same voltage on all three** (`pages/page-74.md` note [2]). All come from V3V3. Do not put a series resistor or LDO on only one of them. A low-DCR ferrite bead between TVDD and the analog/digital supplies is allowed (no DC difference), but the datasheet does not ask for one.
- **PVDD (2):** sets the digital I/O levels (VIH = 0.7 × PVDD, VIL = 0.3 × PVDD, VOH ≥ PVDD − 0.4 V at 4 mA). It must be ≤ DVDD (note [3]). V3V3 gives 3.3 V I/O, which matches the ESP32-P4 (VIH 0.75 × VDD, `q-p4-input-levels` closed).
- **SVDD (9):** supplies only the MFIN/MFOUT pins. Unused, but give it V3V3 and a 100 nF so MFIN has a defined input level.
- **Grounds:** DVSS (4), PVSS (5), TVSS (10, 14), AVSS (18) and EP all go to the one GND plane. TVSS carries the full antenna-driver current, so connect pins 10 and 14 to the plane with short, wide copper and put the C0/C2 returns there.
- **Decoupling:** NXP shows none in Figure 27 and gives no values. The values in `passives-required.md` are practice, not datasheet.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| I2C (1) | LOW | tie or 0 Ω to GND | HIGH → the chip comes up in I²C mode and ignores SPI. Floating → interface undefined |
| EA (32) | HIGH | tie or 0 Ω to V3V3 | LOW (with pin 1 LOW) → **UART mode** (Table 5). Floating → undefined |
| NRSTPD (6) | HIGH | 10 kΩ pull-up (+ 100 nF) | LOW → hard power-down: oscillator off, inputs disconnected, outputs frozen (`pages/page-33.md` §8.6.1). Floating → random power-down |
| NSS (24) | HIGH when idle | 10 kΩ pull-up on this board + host `NFC_CS` | Floating (host unpowered, booting, cable unplugged) → the chip can be selected by noise and drive MISO onto the shared bus |

The interface type is sensed **once, after a power-on or hard reset** (`pages/page-09.md` §8.1.1). The straps therefore have to be valid while V3V3 ramps, which a hard tie guarantees. They cannot be changed by firmware.

**Must not float:** I2C (1), EA (32), NRSTPD (6), NSS (24). **Recommended tied:** MFIN (7) to GND.
**May float by design:** MFOUT (8), AUX1 (19), AUX2 (20), IRQ (23), D1–D4 (25–28).

### SPI group (24, 29, 30, 31)

NSS, SCK, MOSI are inputs. MISO is an output. The NXP pin type for MOSI and MISO is I/O because the same pins serve I²C/UART. Bus details, timing and the MISO-sharing problem are in `interfaces.md`.

### Antenna / RF group (10–14, 16, 17)

TX1/TX2 drive the antenna differentially through identical halves: L0 → C0 to TVSS → C1 series → C2 to TVSS → Ra → loop. RX samples the TX1 half after L0 through R2 + CRx, biased by R1 to VMID. All values are in `passives-required.md`. This group is one subcircuit. Draw it symmetric and keep the TVSS node as its single return.

### Oscillator (21, 22)

27.12 MHz crystal between OSCIN and OSCOUT, one load cap from each pin to GND (Figure 22, `pages/page-33.md`; Figure 27). Pin capacitance 2 pF each (`tables/page-78-table-153-…yaml`).

## Application circuit decoded

NXP Figure 27 (`images/MFRC522_NXP.pdf-0081-06.png`) walked against the pin table:

| Component in figure | Pin | Why |
|---------------------|-----|-----|
| supply → DVDD, AVDD, TVDD, PVDD | 3, 15, 12, 2 | One supply for all. PVDD may be lower, here it is the same V3V3 |
| PVSS, AVSS, DVSS, TVSS to ground | 5, 18, 4, 10/14 | Grounds |
| NRSTPD from the microprocessor | 6 | Host-controlled reset/power-down. **Here: pull-up + RC instead** (not routed on the cable) |
| host interface | 24, 29–31 (+1, 32 straps) | Here SPI. The figure leaves the strap pins implicit, Table 5 defines them |
| IRQ to the microprocessor | 23 | Here not routed, firmware polls |
| L0 (×2) | 11, 13 | EMC low-pass filter inductors, one per driver |
| C0 (×2) to TVSS | 11/13 side of L0 → 10/14 | EMC filter capacitors. Together with L0 they set the filter cutoff |
| C1 (×2) series | filter node → antenna side | Series matching capacitors |
| C2 (×2) to TVSS | antenna side of C1 → 10/14 | Parallel matching capacitors, resonate the loop at 13.56 MHz |
| Ra (×2) | C1/C2 node → antenna | Damping resistors, set the antenna Q (the "Rq" in this pack) |
| Lant | between the two Ra | The PCB loop |
| R2, CRx | TX1 filter node → RX (17) | R2 is the top of the RX divider, CRx blocks DC so RX can sit at VMID |
| R1 | RX (17) → VMID (16) | Bottom of the RX divider, also biases RX to VMID |
| Cvmid | VMID (16) → ground | Filters the internal reference |
| 27.12 MHz crystal + 2 caps | 21, 22 | Oscillator with load capacitors |

## Path to the next IC

- **SPI to the ESP32-P4 (central board):** D5/SCK (29) ← cable pin 9 `SPI_SCK` ← 100 Ω ← GPIO9. D6/MOSI (30) ← pin 10 `SPI_MOSI` ← 100 Ω ← GPIO8. D7/MISO (31) → [optional tri-state buffer] → 100 Ω (at this board) → pin 11 `SPI_MISO` → GPIO10. NSS (24) ← pin 12 `NFC_CS` ← 100 Ω ← GPIO7 (PDN1) / GPIO11 (PDN2). **Both PDN boards share SCK/MOSI/MISO**; only NSS is per port (`design.yaml` `ic-pdn-1`, `ic-pdn-2`). Pin 8 GND is the return for the SPI group.
- **Power:** cable pin 2 V3V3 → board V3V3 → all five supply pins. Cable pins 3 and 8 GND.
- **Antenna:** TX1/TX2 → matching network → PCB loop on this board. Keep the loop clear of copper pours and away from the four backlight LEDs and the IS31FL3236A (`design-log/architecture.md`, NFC antenna note).
- **No other IC connects to the MFRC522B.** IRQ, NRSTPD, MFIN/MFOUT, AUX and D1–D4 stay on this board.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
