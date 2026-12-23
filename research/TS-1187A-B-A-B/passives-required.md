# TS-1187A-B-A-B — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

These passives live on the **shield** (`screen-control-io`); the satellite carries only the switch.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| BTN1 pull-up to V3V3 | shield, GPIO side of the series R | 4.7 kΩ | 5 % | 0.063 W | **yes** (sets the idle level) | calc below |
| BTN2 pull-up to V3V3 | same | 4.7 kΩ | 5 % | 0.063 W | **yes** | same |
| BTN1 series | JST pin → pull-up node | 100 Ω | 5 % | 0.063 W | no | `blocks/screen-control-io.yaml` |
| BTN2 series | same | 100 Ω | 5 % | 0.063 W | no | same |

Same network and rationale as the encoder lines (`research/EC11E18244A5/passives-required.md`, "Subcircuits"). Using one value everywhere keeps the BOM to two resistor lines.

## Calculated values

```text
Current when pressed: I = 3.3 V / (4700 + 100) Ω = 0.69 mA
  Limit: 50 mA at 12 V DC (PDF drawing, spec block) → 72× below
  Minimum load: not stated for this part. 0.69 mA is the same level that the EC11 push switch needs (500 µA); no datasheet requirement here.

Logic-low when pressed (contact resistance 100 mΩ max):
  V_low = 3.3 × (100 + 0.1) / (4700 + 100 + 0.1) = 0.069 V
```

## Subcircuits

None beyond the shared per-line network.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Debounce capacitor | Bounce time is not published. The capacitor would discharge through the 100 Ω series R into the contact (33 mA peak at 3.3 V); that is under the 50 mA rating, but firmware debounce is simpler and the encoder lines already omit it |
| Bypass capacitor | No supply pin |
