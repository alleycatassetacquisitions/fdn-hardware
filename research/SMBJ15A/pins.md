# SMBJ15A — pins

Source: `datasheets/extracted/SMBJ15A/pages/page-01.md` (functional diagram) and `page-05.md` (polarity). Two terminals.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| A | Anode | passive | Toward ground | — | Unmarked end |
| K | Cathode | passive | Toward the +12 V rail | — | End with the cathode band |

The part is unidirectional. The datasheet table lists the unidirectional part as SMBJ15A and the bidirectional one as SMBJ15**C**A (`pages/page-02.md`), so the "A" is not "anode". Use the symbol's pin names and confirm the cathode against the footprint's band marking.

## Groups

### Polarity

| Terminal | Connects to | Why |
|----------|-------------|-----|
| Cathode (band) | protected +12 V (after the P-FET) | In breakdown the diode clamps the + rail to GND |
| Anode | GND | |

Reversed, the diode would conduct forward (≈ 0.7 V up to 3.5 V at 50 A) and short the 12 V rail on every normal power-up.

## Application circuit decoded

None in the datasheet. Single component across the rail, no external parts of its own.

## Path to the next IC

- Placed between the AO4407A source and the fuse. A surge on the jack passes through the P-FET's channel (or body diode) and is clamped here. A short in the TVS after its failure shorts the rail, which the fuse (not chosen yet) must open.
- Keep the loop from jack → FET → TVS → GND short; layout detail for later.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
