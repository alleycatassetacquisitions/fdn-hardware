# SN74AHCT1G125DBVR — pins

Source: pinout figure and function table in `datasheets/extracted/SN74AHCT1G125DBVR/pages/page-01.md` (no pin YAML was produced for this older datasheet). Five pins, so every pin gets a row.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | OE | digital in | Output enable, **active low** | none (tie to GND) | **Must not float.** Low = Y follows A, high = Y high-Z |
| 2 | A | digital in | Data input | pulldown to GND (recommended) | **Must not float** (Note 3: unused/idle inputs held at VCC or GND) |
| 3 | GND | ground | Ground | — | — |
| 4 | Y | digital out | Data output, 5 V swing | series damping R toward the connector | — |
| 5 | VCC | power in | 4.5–5.5 V supply | 100 nF decoupling | — |

Function table (`pages/page-01.md`): OE = L, A = H → Y = H. OE = L, A = L → Y = L. OE = H → Y = Z.

## Groups

### Power pins

VCC (5) from V5V, GND (3) to GND. One 100 nF within 3 mm of pin 5 (project rule, `constraints.md`). The datasheet has no layout section.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| OE (1) | Low for always-on | direct tie to GND | Floating → output may be enabled or Z at random. High → no data reaches the LEDs |
| A (2) | Defined at all times, including host boot | host GPIO plus a pulldown | Floating while the host GPIO is still high-Z → Y can pick up noise and the LEDs flash on power-up |

**`q-din-idle`:** V5V comes up first, then the host's 3.3 V buck (the host is fed from V5V), then firmware configures the GPIO. During that window A has no driver. The datasheet's own advice for the OE pin is a pull-up so the output is Z during power-up. Our "OE low" intent skips that, so the replacement protection is a pulldown on A. Value is a design choice, 10 kΩ to 100 kΩ, not specified by the datasheet. Alternative: tie OE to VCC through a pull-up and have a GPIO pull it low. That costs a GPIO per buffer and was not planned.

### Output

Y drives the WS2812 DIN through a series resistor. 33 Ω comes from `blocks/lighting.yaml` (33–100 Ω acceptable). Drive limit is ±8 mA, so a series R above ~100 Ω is pointless and below ~22 Ω barely limits anything.

## Application circuit decoded

No figure in the datasheet. Intent circuit from `blocks/lighting.yaml` and `blocks/pdn-io.yaml`:

| Component | Pin | Why |
|-----------|-----|-----|
| 100 nF | VCC (5) | Local decoupling of the fast output edges |
| ~33 Ω | Y (4) | Damps ringing on the 10–25 cm cable and limits peak current |
| pulldown (value TBD, see above) | A (2) | Defined input while the host is booting |
| tie to GND | OE (1) | Always enabled |

## Path to the next IC

- **In:** host GPIO (`NEOPIXEL_DIN_3V3` for the fin board, one per PDN port). GPIO numbers are not assigned (pin-map pass).
- **Out:** `NEOPIXEL_DIN_5V` through the series R to the JST pin (JST-3P pin 2 on the NeoPixel connector, pin 8 on each PDN 10P). The first WS2812 on the satellite receives it.
- **Power:** VCC takes V5V after the star PPTC, so a tripped PPTC also removes the buffer supply. Keep A low in that state: the pulldown does this.

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
