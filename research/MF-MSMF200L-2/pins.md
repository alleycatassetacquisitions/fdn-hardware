# MF-MSMF200L-2 — pins

Source: `datasheets/extracted/MF-MSMF200L-2/pages/page-02.md` (dimensions, pad layout). Two terminals, symmetric.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | — | passive | Series terminal, source side | — | Not polarized |
| 2 | — | passive | Series terminal, load side | — | Not polarized |

## Groups

### Series element

Either end can face the supply. The part carries the full satellite current, so the copper to and from each pad must be wide enough for ≥ 2 A. Resistance of 0.020–0.080 Ω drops 0.04–0.16 V at 2 A, so the satellites see up to 0.16 V less than V5V (at the 3 A budget the buck output would be 5.0 V; they see ~4.84 V worst case). The WS2812-class LEDs and the 74AHCT1G125 (VCC ≥ 4.5 V) still have margin.

### Pins that must not float

None. Both terminals are in the power path.

## Application circuit decoded

None in the datasheet. Series insertion only.

## Path to the next IC

- **Out:** V5V_SAT feeds the 2-pin display connector, the 3-pin NeoPixel connector, the 10-pin PDN connectors, the fan positive wires, and the 74AHCT1G125 VCC pins (the buffers are inside the fused branch).
- **Not through it:** the host 5 V feed on 40-pin pins 2/4. A satellite short trips this part while the host stays up.
- **Trip interaction:** the TPS62933 current limit (4.2–5.8 A high-side) is above the trip current (4.0 A at 23 °C), so a hard short trips the PPTC, not the buck. Between 2 A and 4 A the PPTC may or may not trip depending on temperature.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
