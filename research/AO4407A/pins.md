# AO4407A — pins

Source: SOIC-8 top-view figure in `datasheets/extracted/AO4407A/pages/page-01.md` (no pin YAML). The figure lists the left column S, S, S, G (pins 1–4) and the right column D, D, D, D (pins 8–5).

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | S | power | Source, toward the protected load | — | tie pins 1–3 together |
| 2 | S | power | Source | — | |
| 3 | S | power | Source | — | |
| 4 | G | analog in | Gate | gate-to-GND resistor, optional zener | **Must not float** |
| 5 | D | power | Drain, toward the barrel jack | — | tie pins 5–8 together |
| 6 | D | power | Drain | — | |
| 7 | D | power | Drain | — | |
| 8 | D | power | Drain | — | |

## Groups

### Power pins

Sources (1–3) and drains (5–8) each connect together and to a copper area. All current flows through them, so use the whole group, not one pin. At the 1.5 A expected (15 W / 12 V / 0.9 efficiency ≈ 1.4 A) the FET dissipates about 1.4² × 0.013 Ω = 26 mW.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| G (4) | Tied to GND, with a resistor | gate-to-GND resistor | Floating → FET may stay off, or turn on slowly and unpredictably. Tied to a higher rail → no turn-on |

Orientation matters: **drain to the jack, source to the load.** Reversed, the body diode would conduct the wrong way and the protection does nothing.

## Application circuit decoded

No figure in the datasheet. Standard circuit for this role:

| Component | Pin | Why |
|-----------|-----|-----|
| gate-to-GND resistor (value TBD) | G (4) | Holds the gate low so VGS ≈ −12 V once powered. A larger value slows turn-on and limits inrush |
| optional gate zener (G–S) | G (4), S | Clamps VGS under a surge. See `q-pfet-vgs` |

## Path to the next IC

- **In:** jack positive terminal, on the drain side.
- **Out:** the source side feeds the SMBJ15A TVS, then the input fuse/PPTC, bulk caps, and the TPS62933 VIN (see `research/TPS62933DRLR/`). The TVS must be on the **source** side: a unidirectional TVS on the jack side would conduct forward on a reversed plug and defeat the protection.
- **Reverse plug:** the drain goes to about −12 V relative to GND. The datasheet allows VDS −30 V, so even a 24 V reversed supply is safe for this part.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
