# TPS62933DRLR — pins

Source: `datasheets/extracted/TPS62933/tables/page-03-8-pin-sot583-…pin-func.yaml` and `page-04-…pin-functions-continue.yaml`. Eight pins, so every pin gets a row.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | RT | analog in | Frequency select, read when the device first enables | none (float) | **Floating = 500 kHz.** GND = 1.2 MHz. Resistor to GND = 200–2200 kHz |
| 2 | EN | analog in | Enable | optional UVLO divider R1 (VIN→EN), R2 (EN→GND) | Floating enables. Do not tie to VIN directly (see Control pins) |
| 3 | VIN | power in | Supply for internal LDO and high-side FET | 2 × 10 µF bulk + 100 nF high-frequency | — |
| 4 | GND | ground | Source of low-side FET and controller ground | return for CIN, COUT, divider, CSS | Only ground pin, no exposed pad |
| 5 | SW | power out | Switching node, high-side source / low-side drain | inductor | Never connect to anything else |
| 6 | BST | power in | High-side gate-drive supply | 100 nF BST→SW, optional series R | Cap is mandatory |
| 7 | SS | analog | Soft-start (this variant; the P and O variants use this pin for PG) | CSS to GND | **Must not float. Min 6.8 nF** |
| 8 | FB | analog in | Feedback, 0.8 V reference | divider from V5V to GND | Must not float or output runs away to OVP |

Types: `power in`, `power out`, `analog in`, `ground`.

## Groups

### Power pins

- **VIN (3):** one pin. Input caps go directly across pin 3 and pin 4. Datasheet: 10 µF decoupling plus a 100 nF "directly connected to the VIN and GND pins" (§10.2.2.9, §10.3). Reference design uses 2 × 10 µF + 100 nF.
- **GND (4):** one pin, doubles as the thermal path since the package has no pad. The datasheet layout section asks for wide GND copper and vias on it (§12.1).
- **SW (5) and BST (6):** the BST cap goes from pin 6 to pin 5. Rating ≥ 16 V, X5R or better.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| RT (1) | Float for 500 kHz | nothing connected | Tied to GND → 1.2 MHz, and then the inductor and COUT recommendations change (Table 10-2). A stray resistor → unplanned frequency |
| EN (2) | Floating, or a divider that sits between 1.21 V and 5.5 V at any VIN | internal 0.7 µA pull-up, or R1/R2 | EN above 5.5 V exceeds the recommended range (abs max also ≈ 6 V, mangled row). Direct tie to a 12 V rail would do that |
| SS (7) | CSS to GND, ≥ 6.8 nF | CSS | Floating → undefined start-up (datasheet "do not float") |
| FB (8) | Divider midpoint | R_FBT, R_FBB | Open → no regulation. Shorted to GND → output rises until OVP |

**Must not float:** SS, FB. **May float by design:** EN, RT.

### Switching node group

SW, BST and the inductor form the fast-edge loop. That is a layout item for `/pcb-layout`, but the schematic must give each of these nets a clear name (`SW_BUCK`, `BST_BUCK`) so ERC and later layout can find them.

## Application circuit decoded

Datasheet Figure 10-1 (`images/TPS62933.pdf-0028-10.png`) walked against the pin table:

| Component in figure | Pin | Why |
|---------------------|-----|-----|
| C1, C2 = 10 µF, C3 = 100 nF | VIN (3) / GND (4) | Input decoupling. C3 is the high-frequency one, keep it closest |
| R1 = 511 kΩ, R2 = 88.7 kΩ, JP1 | EN (2) | UVLO divider so the part starts at ~8 V and stops at ~7 V. JP1 lets the board bypass the divider (EN floating or grounded) |
| C4 = 33 nF | SS (7) | Soft-start about 5 ms |
| R3 = 0 Ω, JP2 | RT (1) | Jumper picks floating (500 kHz) or RT to GND via 0 Ω (1.2 MHz). We want 500 kHz so none of this is drawn |
| R4 = 0 Ω, C5 = 100 nF | BST (6) → SW (5) | Bootstrap supply. R4 can be raised up to 10 Ω to slow the SW edge |
| L1 = 6.8 µH | SW (5) → V5V | Output inductor |
| C6, C7 = 22 µF, C8 = 100 nF | V5V → GND | Output bulk and a small HF cap against spikes |
| R6 = 53.6 kΩ, R7 = 10.2 kΩ | FB (8) | Sets VOUT = 5.0 V |
| R5 = 49.9 Ω, C9 = 10 pF DNP | FB (8) | R5 is a loop-measurement injection resistor. C9 is a feedforward cap that is only needed for RFBT > 100 kΩ |

## Path to the next IC

- **V5V (output of L1 / COUT)** leaves this block three ways:
  1. host SH1.0 5 V header and 40-pin pins 2 and 4 (`research/ESP32-P4-Module-DEV-KIT/power.md` says feed clean regulated 5.0 V ±5 %),
  2. the V5V star PPTC (`MF-MSMF200L-2`) into display, NeoPixel, fans, PDN,
  3. the FB divider top, taken from a **separate trace at the COUT terminal**, not from the far end of the star (datasheet §12.1: "Connect a separate VOUT trace to the upper feedback resistor").
- **Back-feed:** `q-5v-backfeed` is closed as "P-FET-OR on the USB-C side". The buck output must not be pulled above VIN. Datasheet §10.3: "Do not allow the output voltage to exceed the input voltage." If the host USB-C 5 V can ever back-drive V5V while 12 V is off, that is a violation. Confirm when drawing the host 5 V entry.
- **12 V side:** VIN comes after the AO4407A and SMBJ15A. The TVS clamp (24.4 V at 24.6 A) is below VIN abs max (32 V), so the buck is protected as designed.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
