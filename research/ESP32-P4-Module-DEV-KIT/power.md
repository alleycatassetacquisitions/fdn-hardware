> **SUPERSEDED 2026-12-20.** The project moved from this dev board plus a shield to the bare ESP32-P4-Module on a central board. Kept as history and as the source of the Ethernet/USB/boot circuits the dev kit used. Current plan: `research/ESP32-P4-Module/`.

# DEV-KIT power tree (read visually from schematic page 1, "POWER" + USB-C blocks)

Source: datasheets/ESP32-P4-Module-DEV-KIT-Schematic.pdf (rendered at 600 dpi). Docs wiki states none of this.

- Net `VCC_5V` is the host's single 5 V rail. Silkscreen on H5 (SH1.0 2-pin): **"5V OUT / GND"**; 40-pin P6 pins 2 and 4 are also 5 V (silk). All the same net.
- Two USB-C inputs (H1 UART, H2 USB1.1) each go: VBUS → **LTVS16H5.0ET5G TVS** → **AO3401 P-FET + LMBT3906DW1T1G pair** (ideal-diode style OR) → `VCC_5V`. `VCC_5V` has a **D1 SMF5.0CA bidirectional 5 V TVS** at the 40-pin; no reverse-polarity protection.
- `VCC_5V` → **MP1658GTF-Z** sync buck (U4) → `ESP_3V3`, labelled **"3A MAX"** (L1 4.7 µH, FB 0.8 V, 40.2k/13k).
- `VCC_5V` also feeds: DIO7003 USB-A host switch (VBUS_OUT), NS4150B speaker amp, RT9193-33 (A3V3 audio), status LED.
- Bulk on `VCC_5V`: C11 10 µF **10 V** X5R, C12 100 nF 10 V.
- Not found: any stated input voltage range for H5 / PoE connector H4 (4-pin, unpopulated).

Implications: input must be a clean, regulated ~5.0 V (≤ ~5.25 V; caps are 10 V, MP1658 abs-max is ~6 V, to verify in its datasheet). Shield should still add its own TVS at the buck output.
