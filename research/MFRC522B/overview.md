# MFRC522B — overview

- **Role in this design:** `pdn-interface` / `pdn-interface.nfc` (qty 2, one per PDN dock board). 13.56 MHz ISO/IEC 14443 A (MIFARE/NTAG) reader in **SPI slave mode** on the shared SPI2 bus from the central board, driving a DIY PCB loop antenna.
- **Package:** QFN-32 5 × 5 mm, 0.5 mm pitch, exposed pad 3.3 mm (`bom-targets.yaml` footprint `VQFN-32_L5.0-W5.0-P0.50-BL-EP3.3`). Same body and pin count as the NXP HVQFN32 (SOT617-1) (`MFRC522_NXP/tables/page-03-table-2-ordering-information.yaml`).
- **Manufacturer:** JSMSEMI, a clone of the NXP MFRC522. LCSC C41361613.
- **Datasheets:**
  - `datasheets/MFRC522B.pdf` → `datasheets/extracted/MFRC522B/`: **empty** (image-only scan, 47 pages, 0 characters on every page; `manifest.yaml`).
  - `datasheets/MFRC522B_JSMSEMI_zh.pdf` → `datasheets/extracted/MFRC522B_JSMSEMI_zh/`: **empty** too (also a scan).
  - `datasheets/MFRC522_NXP.pdf` → `datasheets/extracted/MFRC522_NXP/` (NXP Rev. 3.9, 27 April 2016): **the only text source.** Every number in this pack comes from it unless marked otherwise.
- **Locked in:** `design-log/ic-selection.md` 2026-11-24 (UART). Moved to SPI 2026-12-20 (`decisions.md`).

> **Source caveat.** The clone's own datasheets cannot be read, so nothing here is confirmed for the JSMSEMI die. The pinout is taken from NXP. The only clone-side evidence is the imported symbol (`global.kicad_sym`, symbol `MFRC522B`). Its pin numbers line up with NXP, but some pin *names* differ (see `pins.md` → Clone vs NXP). Treat the strap pins and MISO behaviour as **assumed NXP-compatible** until the clone is checked on the bench or a text datasheet turns up (`q-mfrc522b-extract`).

## What it does

The MFRC522 is a complete 13.56 MHz reader front end. Two push-pull antenna drivers (TX1, TX2) drive the loop antenna differentially through an EMC low-pass filter and a capacitive matching network. They put out the carrier with 100 % ASK modified-Miller modulation toward the card. A receiver on pin RX, biased at VMID, demodulates the card's 847.5 kHz subcarrier load modulation. The digital core handles ISO 14443 A framing, parity, CRC, the MIFARE Classic crypto, a 64-byte FIFO, a timer and the interrupt logic. The host (ESP32-P4 on the central board) only reads and writes registers over SPI. On this board the chip's whole job is: sit on the shared SPI bus behind `NFC_CS`, power the antenna, and report tag UIDs and data that the firmware polls for.

## Key specs (NXP MFRC522 datasheet)

| Spec | Value | Source |
|------|-------|--------|
| AVDD, DVDD, TVDD | 2.5 / 3.3 / 3.6 V (min/typ/max); **all three must be the same voltage** | `tables/page-74-table-151-operating-conditions.yaml`, `pages/page-74.md` note [2] |
| PVDD (digital I/O supply) | 1.6 / 1.8 / 3.6 V; **must be ≤ DVDD** | same, note [3] |
| SVDD (MFIN/MFOUT supply) | 1.6–3.6 V | same |
| Supply < 3 V | works, but reading distance drops | `pages/page-74.md` note [1] |
| Absolute max, all supplies | −0.5 to +4.0 V | `tables/page-74-table-150-limiting-values…yaml` |
| Input pins | VSS(PVSS) − 0.5 to VDD(PVDD) + 0.5 V | same |
| IDDD (DVDD) | 6.5 typ / 9 max mA | `tables/page-77-table-153-characteristics-continued.yaml` |
| IDDA (AVDD) | 7 / 10 mA receiver on; 3 / 5 mA with RcvOff | same |
| IDD(TVDD) | 60 typ / 100 max mA, continuous wave, antenna matched to 40 Ω between TX1 and TX2 | same, `pages/page-75.md` notes [4]–[6] |
| IDD(PVDD), IDD(SVDD) | ≤ 40 mA (depends on pin load), ≤ 4 mA | same |
| Total in operation | "below 100 mA" typical | `pages/page-75.md` note [5] |
| Power-down current | ≤ 5 µA hard (NRSTPD low), ≤ 10 µA soft | same table |
| Host interfaces | SPI ≤ 10 Mbit/s; I²C ≤ 400 kBd (3400 kBd HS); UART ≤ 1228.8 kBd. Selected by pin straps at reset | `pages/page-02.md`, `tables/page-09-…table-5-connection-protocol…yaml` |
| Clock | 27.12 MHz crystal, CL 10 pF, ESR ≤ 100 Ω; external clock 40–60 % duty, ≤ 10 ps RMS jitter | `tables/page-77-…`, `tables/page-78-table-153-characteristics-continued.yaml` |
| RF | ISO/IEC 14443 A, 106–848 kBd, subcarrier 13.56 MHz / 16 (847.5 kHz) | `tables/page-08-…table-4-communication-overview…yaml` |
| Reading distance | "up to 50 mm depending on antenna size and tuning" | `pages/page-02.md` |
| Tamb | −25 to +85 °C | `tables/page-74-table-151-…yaml` |
| Rth(j-a) | 40 K/W (exposed pad soldered, 4-layer JEDEC) | `tables/page-75-table-152-thermal-characteristics.yaml` |
| ESD | HBM 2 kV, MM 200 V, CDM 200 V (500 V except SVDD) | `tables/page-74-table-150-…yaml` |
| VersionReg (37h) | NXP: 91h (v1.0), 92h (v2.0). **The clone may report something else**: firmware must not refuse to start on an unexpected value | `pages/page-66.md` |

## Where it sits

```text
central board (ESP32-P4 SPI2)                     ic-pdn-1 / ic-pdn-2 (JST PH 14P, 15–25 cm)       pdn-interface (×2)
  GPIO9  SCK  ─100 Ω─┐                             pin 9  SPI_SCK  ─────────────────────────────► D5/SCK  (29)
  GPIO8  MOSI ─100 Ω─┤ shared by both ports        pin 10 SPI_MOSI ─────────────────────────────► D6/MOSI (30)
  GPIO10 MISO ◄──────┘                             pin 11 SPI_MISO ◄──100 Ω────────────────── D7/MISO (31)
  GPIO7 / GPIO11 PDN1/PDN2_NFC_CS ─100 Ω─────────► pin 12 NFC_CS   ──┬──────────────────────────► SDA/NSS (24)
                                                                     └ 10 kΩ pull-up to V3V3
  V3V3 (central buck) ─────────────────────────────► pin 2 V3V3  ─► AVDD/DVDD/TVDD/PVDD/SVDD
  GND ─────────────────────────────────────────────► pins 3, 8 GND
                                                    MFRC522B TX1/TX2 ─► EMC filter (L0/C0) ─► C1/C2 match ─► Ra/Rq ─► PCB loop
                                                    RX ◄─ R2 + CRx ◄─ TX1 filter node;  R1 to VMID;  Cvmid to GND
```

- **Rails in:** `V3V3` only (cable pin 2, budget 0.25 A for backlight + NFC + LED driver). The board's `V5V` (pin 1) is unused (`q-pdn-v5v`).
- **Rails out:** none.
- **Control signals:** `NFC_CS` (active low) from the cable. **IRQ and NRSTPD are not routed** (`design.yaml` block `pdn-interface.nfc`): firmware polls ComIrqReg/DivIrqReg, and NRSTPD is held high on the board (see `pins.md`).

## Reference design

- **Figure:** NXP Figure 27, "Typical application diagram" (`images/MFRC522_NXP.pdf-0081-06.png`, page 81): complementary (differential) antenna drive, two-pole EMC filter L0/C0 per side, series C1 + parallel C2 matching, damping resistor Ra per side, RX taken through R2 + CRx from the TX1 filter node with R1 to VMID and Cvmid to ground, 27.12 MHz crystal with two load caps. **The figure has no component values.** NXP defers them to application notes Ref. 1 *"MFRC52x Reader IC Family Directly Matched Antenna Design"* and Ref. 2 *"MIFARE (ISO/IEC 14443 A) 13.56 MHz RFID Proximity Antennas"* (`pages/page-90.md`). Neither note is in `datasheets/`.
- **Deviations:**
  - Host interface: SPI (NSS, SCK, MOSI, MISO) on a **shared bus over a 25 cm cable**, not a local microprocessor.
  - NRSTPD: not driven by the host. Held high by a pull-up (+ optional RC) on this board.
  - IRQ: left unconnected (open-drain at reset, see `interfaces.md`).
  - Antenna: DIY PCB loop, so L0/C0, C1/C2, Ra and the RX divider are calculated here from equations and then **finished by measurement** (`q-nfc-antenna-tune`).

## Open items

- [ ] **Clone datasheets unreadable.** Strap pins, MISO behaviour and VersionReg are assumed NXP-compatible (`q-mfrc522b-extract`).
- [ ] **MISO on a shared bus.** NXP does not say that MISO goes high-Z while NSS is high. Two MFRC522B on one MISO line is unproven. User 2026-12-20: no buffer on the test boards; the user bench-tests and decides for the final boards (`q-nfc-spi`).
- [ ] **Antenna matching values depend on the measured loop inductance and resistance** (`q-nfc-antenna-tune`).
- [ ] **Crystal drive level.** NXP gives Pxtal 50 typ / 100 max (unit "mW" in the extraction, which can only mean µW). The SJK 7U27120E10UCG lists 10 µW typical drive and no maximum (`q-nfc-xtal-drive`).
- [ ] **Current budget:** typical < 100 mA (NXP note [5]). The per-pin maxima add up to ≈ 125 mA (9 + 10 + 100 + a few mA of PVDD/SVDD). The architecture's 0.1 A per reader is the typical figure. Cable pin 2 (0.25 A) still has room.
