# MFRC522B — interfaces

All facts from NXP `datasheets/extracted/MFRC522_NXP/` (the clone datasheets are image-only). Clone behaviour is **assumed** to match.

## Bus

| Property | Value | Source |
|----------|-------|--------|
| Interface | SPI slave. Selected at power-on / hard reset by **pin 1 (I2C) = 0 and pin 32 (EA) = 1**. Pins: NSS = pin 24, SCK = pin 29 (D5), MOSI = pin 30 (D6), MISO = pin 31 (D7) | NXP Table 5 (`tables/page-09-…table-5-connection-protocol…yaml`), §8.1.1 (`pages/page-09.md`) |
| Strap alternatives (for reference) | I2C = 0, EA = 0 → UART; I2C = 1 → I²C (EA then picks the address mode) | NXP Table 5 |
| SPI mode | **Mode 0** (CPOL 0, CPHA 0): data stable on the rising SCK edge, changed on the falling edge; SCK idles low (Fig. 25); MSB first | NXP §8.1.2 (`pages/page-10.md`), Fig. 25 (`images/MFRC522_NXP.pdf-0080-03.png`) |
| Frame | Address byte: bit 7 = 1 read / 0 write, bits 6–1 = register address, bit 0 = 0. Read: MISO byte 0 is don't-care, data follows; one address byte per data byte read, `00h` to end. Write: one address byte then n data bytes | NXP Tables 6–8 (`tables/page-10-…`, `page-11-…`) |
| NSS framing | NSS must stay LOW for a multi-byte stream and go HIGH between streams; NSS HIGH ≥ 50 ns before the next transfer | NXP Fig. 25 remark (`pages/page-80.md`), Table 154 tNHNL |
| Max clock | **10 Mbit/s** (tWL, tWH ≥ 50 ns) | NXP §8.1.2, Table 154 (`tables/page-78-…table-154…yaml`) |
| Design clock | ≤ 5 MHz over the 15–25 cm PH cable (`design.yaml`) | see timing budget below |
| Logic levels | VIH ≥ 0.7 × PVDD = 2.31 V, VIL ≤ 0.3 × PVDD = 0.99 V; VOH ≥ PVDD − 0.4 V, VOL ≤ 0.4 V at 4 mA; IOH/IOL ≤ 4 mA (PVDD = 3.3 V) | NXP Table 153, pins D1–D7 and SDA (`tables/page-75-…`, `page-76-…`) |
| Internal pull-ups? | None stated for the SPI pins. Input leakage ±1 µA | NXP Table 153 |
| MISO high-Z when NSS high? | **Not specified.** No text, no enable/disable time parameter. Fig. 25 draws MISO as a single mid-level line before NSS falls and after it rises, which is the usual notation for high-Z, but that is a drawing, not a specification | NXP §8.1.2, Table 154, Fig. 25 |
| Address collisions | None: SPI, chip select per port (`PDN1_NFC_CS` GPIO7, `PDN2_NFC_CS` GPIO11). The only other device on SPI2 is the second MFRC522B | `design-log/architecture.md` bus table |

### q-nfc-spi: what the datasheets answer

| Question | Answer | Status |
|----------|--------|--------|
| SPI-mode interface straps | **Pin 1 (I2C) → GND, pin 32 (EA) → V3V3 (PVDD).** Hard ties (or 0 Ω) so they are valid during the power-on sense. The clone symbol names these pins A1/A0, so fit 0 Ω/jumper options for both levels | **Answered from NXP**; clone unconfirmed (`q-mfrc522b-extract`) |
| MISO tri-state with NFC_CS high | NXP does not specify it. Fig. 25 hints at high-Z. **Unproven for the NXP part and unknown for the clone.** User decision 2026-12-20: **no buffer on the test boards**; bench-test (option 2 below) and decide for the final boards | **Open until bench test** |
| 5 MHz over 25 cm | Chip limit is 10 MHz. Read-path budget below leaves ≈ 60 ns of the 100 ns half-period at 5 MHz before the host's input set-up time | **Answered** (datasheet side; host input delay is in the ESP32-P4 pack) |
| IRQ / NRSTPD not routed | Fine. IRQ is open-drain and released at reset, so it can be left NC. NRSTPD must be held HIGH on the board (pull-up + RC). Hard power-down and host hard-reset are lost, SoftReset over SPI replaces the reset | **Answered** |

### Shared MISO: options

1. **Tri-state buffer on each pdn-interface board (not fitted on the test boards, user 2026-12-20; revisit for the final boards if the bench test fails):** a single-gate 3-state buffer with an active-low output enable (74LVC1G125-class, 3.3 V), A = MFRC522B MISO, /OE = `NFC_CS` (pin 24 net), Y → 100 Ω → cable `SPI_MISO`. MISO is then guaranteed high-Z whenever the board is deselected, whatever the die does. Cost: one SOT-23-5/SC-70 IC + 100 nF per board, ≈ 4 ns extra delay. It is an IC, so `/component-select` picks it if the user agrees. A 0 Ω bypass footprint lets it be depopulated if the bench test passes.
2. **Bench-test first, no buffer (CHOSEN for the test boards, user 2026-12-20):** with one board powered, NSS held HIGH, pull MISO to V3V3 and then to GND through 10 kΩ. If the pin follows both ways, it is high-Z. Repeat with SPI traffic to the other port. Risky as the only plan: the clone could change between lots.
3. **Dedicated MISO per port:** the 14-pin cable has no spare signal except pin 1 (V5V, unused: `q-pdn-v5v`), and SPI2 has one MISO input, so this needs GPIO-matrix re-mapping per transaction. Not recommended.

Whatever the choice, enable the ESP32-P4 internal pull-up on GPIO10 (MISO) so the line has a level when both boards are deselected.

## Power sequencing

```text
1. V3V3 arrives on cable pin 2 (central buck). AVDD = DVDD = TVDD = PVDD = SVDD rise together (one net).
2. Internal power-on detect resets the chip; the interface straps (pin 1 LOW, pin 32 HIGH) are sensed after the
   reset phase, so they must already be at their levels: hard ties do that.
3. NRSTPD rises through 10 kΩ / 100 nF (crosses 0.7 × PVDD ≈ 1.2 ms after V3V3), giving a second clean reset edge.
4. Crystal starts (tstartup, crystal-dependent), then td = 37.74 µs before the chip can be addressed (NXP Eq. 8).
5. Firmware: read any register until it answers, then SoftReset (CommandReg = 0Fh), then configure.
```

- PVDD must never exceed DVDD (NXP note [3]): satisfied by one net.
- Input pins are rated to PVDD + 0.5 V (NXP Table 150). Both boards share the same V3V3 through the cable, so the host cannot drive SCK/MOSI/NSS into an unpowered reader in normal use. The 100 Ω series resistors at the central end limit the current if a cable is partly inserted.

## Timing

| Parameter | Min | Typ | Max | Source |
|-----------|-----|-----|-----|--------|
| SCK LOW pulse width tWL | 50 ns | — | — | NXP Table 154 |
| SCK HIGH pulse width tWH | 50 ns | — | — | NXP Table 154 |
| MOSI set-up to SCK rising tsu(D-SCKH) | 25 ns | — | — | NXP Table 154 |
| MOSI hold after SCK rising th(SCKH-D) | 25 ns | — | — | NXP Table 154 |
| SCK falling to MISO valid th(SCKL-Q) | — | — | 25 ns | NXP Table 154 |
| SCK LOW to NSS HIGH t(SCKL-NSSH) | 0 ns | — | — | NXP Table 154 |
| NSS HIGH before communication tNHNL | 50 ns | — | — | NXP Table 154 |
| Reset LOW pulse (NRSTPD) | 100 ns | — | — | NXP §8.8.1 |
| Spike filter on NRSTPD | rejects < 10 ns | | | NXP §8.8.1 |
| Clock-ready delay td | — | 37.74 µs | — | NXP §8.8.2 Eq. 8 |
| Soft power-down exit | — | 1024 clocks | — | NXP §8.6.2 |

```text
Read-path budget at 5 MHz (half period = 100 ns; host samples MISO on the next rising edge)
  SCK out → 100 Ω → 25 cm cable → pin 29:  cable delay ≈ 1.3 ns (≈ 5 ns/m, assumed)
      RC: 100 Ω × (≈ 25 pF cable [≈ 100 pF/m, assumed] + ≈ 5 pF input) = 3 ns τ → 0.7τ ≈ 2 ns to 50 %
  MFRC522 th(SCKL-Q):                       25 ns max (NXP Table 154)
  Optional MISO buffer:                     ≈ 4 ns
  MISO → 100 Ω → cable → GPIO10:            ≈ 2 ns RC + 1.3 ns cable
  Total ≈ 36 ns  →  ≈ 64 ns left for the ESP32-P4 input path and set-up time.
  At 10 MHz (50 ns half period) only ≈ 14 ns would be left: do not go above 5 MHz on this cable without measuring.
Write path: the host changes MOSI on the falling edge, and SCK and MOSI travel the same cable, so skew is small
compared with the 25 ns set-up/hold.
```

## Interrupts and status pins

| Pin | Direction | Idle state | Needs pull-up? | Consumer |
|-----|-----------|-----------|----------------|----------|
| IRQ (23) | out | At reset ComIEnReg = 80h (IRqInv = 1) and DivIEnReg = 00h (IRQPushPull = 0), so IRQ is **open-drain, inverted: released (high-Z) when idle, pulled LOW on an interrupt**. NXP: the default "ensures that the output level on pin IRQ is 3-state" | Only if ever routed (10 kΩ to V3V3). Not routed here: leave NC, optional test pad | none (firmware polls ComIrqReg 04h / DivIrqReg 05h) |
| NRSTPD (6) | in | HIGH (pull-up) | yes, 10 kΩ on this board | — |
| NSS (24) | in | HIGH (deselected) | yes, 10 kΩ on this board | host `NFC_CS` |

Sources: `tables/page-38-…table-25-co…yaml` (ComIEnReg reset 80h), `tables/page-39-table-26-comienreg-register-bit-descriptions.yaml`, `tables/page-39-…table-27-di…yaml` (DivIEnReg reset 00h), `tables/page-39-table-28-divienreg-register-bit-descriptions.yaml`.

## Firmware notes

- SPI mode 0, MSB first, ≤ 5 MHz. Assert `NFC_CS` for the whole multi-byte transfer. Keep it HIGH ≥ 50 ns between transfers.
- No hardware reset line: use **SoftReset** (CommandReg 01h ← command 1111b) at start-up and as recovery (NXP Table 149, `tables/page-70-…`). No hard power-down either. Soft power-down (CommandReg PowerDown bit) gives ≤ 10 µA, or turn only the field off with TxControlReg Tx1RFEn/Tx2RFEn = 0 (transmitter power-down, NXP §8.6.3).
- Poll ComIrqReg (04h) / DivIrqReg (05h) instead of using IRQ.
- **VersionReg (37h):** NXP returns 91h or 92h. A clone may return another value. Log it, do not refuse to run.
- Antenna bring-up: set the receiver gain with RFCfgReg RxGain (18–48 dB) and limit the driver strength with CWGsPReg while tuning. Check the TVDD current stays ≤ 100 mA (NXP Table 153) with the final matching.
- Enable the internal pull-up on GPIO10 (MISO) so the line is defined when both readers are deselected.
- Both readers share SCK/MOSI: only one `NFC_CS` may be LOW at a time (one SPI2 device per CS in the driver).
