# AP2112K-1.8TRG1 — pins

Source: `datasheets/extracted/AP2112K-1.8TRG1/tables/page-02-pin-descriptions.yaml` (SOT25 column) and the SOT25 pin drawing in `pages/page-01.md` (`images/AP2112K-1.8TRG1.pdf-0001-26.png`). Five pins, so every pin gets a row. The imported symbol (`global:AP2112K-1.8TRG1`) uses the same numbers: 1 VIN, 2 GND, 3 EN, 4 NC, 5 VOUT. All symbol pins are typed `unspecified`, so ERC will not flag a missing power source on them; the review must check the nets by eye.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | VIN | power in | Supply input, 2.5–6.0 V | 1 µF VIN cap (X5R/X7R) to GND | Tied to display-board `V3V3` |
| 2 | GND | ground | Ground and the main heat path (no exposed pad) | return for CIN and COUT | Wide copper (layout) |
| 3 | EN | digital in | Chip enable, high = on, low = off with 60 Ω output discharge | none: direct tie to VIN | **Must not float.** Internal 3 MΩ pull-down → floating = output off. Tie to `V3V3` (VIH 1.5–6.0 V) |
| 4 | NC | NC | No connection (SOT25 has no pin-4 function in the pin table) | none | Leave unconnected; place a no-connect flag |
| 5 | VOUT | power out | 1.8 V output | 1 µF COUT (X5R/X7R) to GND; bridge decoupling further out | → 1.8 V bridge rail |

Types: `power in`, `power out`, `digital in`, `ground`, `NC`.

## Groups

### Power pins

- **VIN (1):** one 1 µF X5R/X7R ceramic from pin 1 to pin 2, close to the part (`pages/page-02.md` typical app circuit and Note 4). The buck's output caps are on the same `V3V3` net, but keep a local CIN anyway: the datasheet circuit has one, and the LDO may sit away from the buck.
- **VOUT (5):** one 1 µF X5R/X7R ceramic from pin 5 to pin 2, at the LDO. The SN65DSI83's own 100 nF per VCC ball, 0.01 µF caps and 1–10 µF bulk belong to the bridge pack and sit at the BGA, not here.
- **GND (2):** the only ground pin and the thermal path. θJA 184 °C/W is for no heatsink; extra copper on pin 2 lowers it.

### Control / strapping pins

| Pin | Required state | Set by | Consequence if wrong |
|-----|----------------|--------|----------------------|
| EN (3) | High (≥ 1.5 V, ≤ 6.0 V) whenever 3.3 V is present | direct wire to `V3V3` | Floating: the internal 3 MΩ pull-down holds it low → no 1.8 V, bridge dead. A 3 MΩ pull-down is also too weak to be a reliable "off" against coupled noise, so never leave it open even if "off" was intended |

**Must not float:** EN (3). **May be left open:** NC (4) only.

EN goes straight to VIN with no series resistor. 3.3 V is inside the 1.5–6.0 V VIH window, and the EN pin's 6.0 V max is above any VIN the part can see. A series resistor is harmless but not needed (pull-down current is ≈ 1.1 µA at 3.3 V).

### Protection behaviour (no pins, affects the schematic)

- **Foldback current limit, 50 mA into a short** (`page-05-…yaml`). The datasheet Application Note (`pages/page-11.md`) warns that a load already drawing current before enable may stop the part from starting. Here the SN65DSI83 is held in reset by its own EN until VCC passes 1.65 V, and in reset it draws only its shutdown current (`SN65DSI83ZXHR/tables/page-07-6-5-…yaml`, IRST row). Its 77–112 mA active current only starts after EN and I²C configuration. So start-up is safe **as long as the bridge's EN delay is drawn** (RC or controller, see `interfaces.md`).
- **Output discharge (60 Ω) when EN is low.** With EN tied to VIN this only matters while VIN is collapsing.

## Application circuit decoded

Datasheet "Typical Applications Circuit", page 2 (`images/AP2112K-1.8TRG1.pdf-0002-03.png`):

| Component in figure | Pin | Why |
|---------------------|-----|-----|
| CIN 1 µF | VIN (1) – GND (2) | Input decoupling; keeps VIN low-impedance for the loop. X5R/X7R if ceramic (Note 4) |
| COUT 1 µF | VOUT (5) – GND (2) | Output stability cap. The part is specified "stable with 1.0 µF" of ceramic, tantalum or aluminium. X5R/X7R if ceramic |
| VEN ON/OFF switch | EN (3) | Enable. We replace the switch with a direct tie to VIN |
| (pin 4 not shown) | NC (4) | Not used |

## Path to the next IC

- **1.8 V out (pin 5 / COUT)** → SN65DSI83ZXHR VCC balls A9, B8, D6, E5, E6, F6, J2 (`SN65DSI83ZXHR/tables/page-05-…pin-functions-c.yaml`). TI asks for a solid power plane or pour for VCC (`SN65DSI83ZXHR/pages/page-37.md` §9.1), so treat the 1.8 V net as a short pour from COUT to the BGA.
- **ADDR strap:** if the bridge's ADDR is strapped high, it must go to the same 1.8 V rail as VCC, not to 3.3 V (`SN65DSI83ZXHR/tables/page-04-…pin-functions.yaml`). Any other 1.8 V-level pull-ups on the bridge (EN, IRQ) also come from this rail. That is the bridge pack's call; this LDO just has to be on the same net.
- **Not here:** VCORE (ball J8) is the bridge's internal 1.1 V regulator output with its own 1 µF. It is **not** fed from this LDO.
- **Upstream:** VIN comes from the display-board's third TPS62933 (3.3 V, 0.5 A planned). That buck's 4.8 ms soft-start ramps VIN; with EN tied to VIN the LDO output follows it up (tS 20 µs once VIN is high enough).
- **Do not add other loads** to this rail without redoing the thermal check: the SOT25 is limited to about 134 mA at 85 °C ambient (`passives-required.md`).

## Do not

- Assign LCSC numbers here (`/component-select`)
- Recommend placement coordinates or wiring order (`/schematic-draw` gives the user a brief)
