# Passive BOM

Owner: `/component-select` **passive mode**. **Do not fill the mapping table before schematic review signs off.**

Entry gate (all must hold):

- [ ] Schematic reviewed; topology approved (every board)
- [ ] ERC run; errors fixed or waived with rationale
- [ ] Every passive ref has a value field
- [ ] Critical values match `research/*/passives-required.md`

## Value → LCSC mapping

One row per distinct value/package combination across **all boards**, not per ref. Rating covers the highest rail any ref sits on (12 V refs need ≥ 25 V caps; research asks 35–50 V on the buck).

| Value | Package | Voltage / rating | LCSC | Boards / refs | Notes |
|-------|---------|------------------|------|---------------|-------|
| _(none yet)_ | | | | | |

Mirror into `bom-targets.yaml` with `status: passive-locked`.

## PDN standard passive catalogue (use first)

Locked in pdn-core-hardware and pdn-interface-hardware (passive-locked there, jlcparts stock 2026-12-02). Same manufacturer order, so **when a value/package/rating here fits, use this LCSC**. Pick something else only when the rating does not cover the FDN rail (e.g. 12 V input caps, buck caps) and log why.

### Capacitors

| Value | Package | Rating | MPN | LCSC | JLC |
|-------|---------|--------|-----|------|-----|
| 1nF | 0402 | 50 V X7R ±10 % | Fenghua 0402B102K500NT | C1523 | basic |
| 100nF | 0402 | 50 V X7R ±10 % | Samsung CL05B104KB54PNC | C307331 | basic |
| 470nF | 0402 | 10 V X5R ±10 % | Samsung CL05A474KP5NNNC | C47339 | preferred |
| 1uF | 0402 | 25 V X5R ±10 % | Samsung CL05A105KA5NQNC | C52923 | basic |
| 47nF | 0603 | 50 V X7R ±10 % | Samsung CL10B473KB8NNNC | C1622 | basic |
| 4.7uF | 0805 | 25 V X5R ±10 % | Samsung CL21A475KAQNNNE | C1779 | basic |
| 10uF | 0805 | 25 V X5R ±10 % | Samsung CL21A106KAYNNNE | C15850 | basic |
| 22uF | 0805 | 25 V X5R ±20 % | Samsung CL21A226MAQNNNE | C45783 | basic |

Note for FDN: the TPS62933 research asks for CIN 10 µF **50 V** and COUT 22 µF **35 V** (DC-bias retention on 12 V); the PDN's 25 V 0805 parts do not meet that. 25 V parts are fine on V5V / V3V3.

### Resistors (0402 thick film, 1 %, unless noted)

| Value | LCSC | JLC | PDN use |
|-------|------|-----|---------|
| 470 | C25117 | basic | link-jack series R |
| 1k | C11702 | basic | |
| 1.2k | C25862 | preferred | |
| 2.2k | C25879 | basic | |
| 3.3k | C25890 | basic | LED driver REXT |
| 4.7k | C25900 | basic | I²C pull-ups |
| 5.1k | C25905 | basic | USB-C Rd |
| 10k | C25744 | basic | pull-ups / pull-downs |
| 39k | C25783 | preferred | |
| 68k | C36871 | preferred | |
| 100k | C25741 | basic | |
| 220k | C25767 | preferred | |
| 620k | C137952 | extended | |
| 5.36k | C3013176 | extended | E96 |
| 31.6k | C2998091 | extended | E96 |
| 10mΩ (0805, 0.5 W, 1 %) | C163089 | extended | current shunt |

### Inductors

| Value | Package | Rating | MPN | LCSC |
|-------|---------|--------|-----|------|
| 2.2uH | 1008 | Isat 3.6 A | Murata DFE252012F-2R2M=P2 | C576403 |
| 470nH | 0806 | Isat 5.5 A | Murata DFE201612E-R47M=P2 | C668312 |

Neither fits the FDN buck (6.8 µH, Isat ≥ 5.8 A).

## Package and rating policy

- Default passive package: 0402 unless current, voltage, or hand-assembly says otherwise.
- Capacitor voltage rating ≥ 2× rail; X7R/X5R for decoupling, no Y5V.
- Resistor tolerance: 1 % default; tighter only where research calls for it (sense, feedback, timing).

## Intentional generics

Parts left as library placeholders on purpose — record why, so review does not re-flag them.

| Ref | Value | Reason |
|-----|-------|--------|
| — | — | — |
