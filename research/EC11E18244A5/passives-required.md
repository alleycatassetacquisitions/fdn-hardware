# EC11E18244A5 — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

These passives live on the **shield** (`screen-control-io`). The satellite carries only the encoder and the two buttons.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| ENC_A pull-up to V3V3 | shield, GPIO side of the series R | 4.7 kΩ | 5 % | 0.063 W | **yes** (sets idle level and contact current) | calc below; test condition R = 5 kΩ in `pages/page-07.md` |
| ENC_B pull-up to V3V3 | same | 4.7 kΩ | 5 % | 0.063 W | **yes** | same |
| ENC_SW pull-up to V3V3 | same | 4.7 kΩ | 5 % | 0.063 W | **yes** (switch has a 500 µA minimum) | calc below; `tables/page-10-…2-second2-ec11e-ec111-series.yaml` |
| ENC_A series | JST pin → pull-up node | 100 Ω | 5 % | 0.063 W | no | `blocks/screen-control-io.yaml` |
| ENC_B series | same | 100 Ω | 5 % | 0.063 W | no | same |
| ENC_SW series | same | 100 Ω | 5 % | 0.063 W | no | same |

BTN1 and BTN2 use the same values; see `research/TS-1187A-B-A-B/passives-required.md`.

## Calculated values

```text
Current when the contact closes (worst case: no cable R, contact R = 0):
  I = V3V3 / (R_pu + R_ser) = 3.3 V / (4700 + 100) Ω = 0.69 mA
  Limit, encoder A/B:   10 mA at 5 V DC   → 0.69 mA is 14× below   (tables/page-01-typical-specifications.yaml)
  Limit, push switch:   0.1 A at 5 V DC   → fine
  Minimum, push switch: 500 µA at 5 V DC  → 0.69 mA ≥ 0.5 mA, OK
  Upper bound on the pull-up to meet the switch minimum:
    R_pu ≤ 3.3 V / 0.5 mA − R_ser = 6600 − 100 = 6.5 kΩ. 4.7 kΩ leaves about 40 % margin.
  The datasheet gives no minimum for the A/B contacts; the 500 µA is the switch figure only.

Logic-low level at the GPIO when closed (contact resistance 200 mΩ max):
  V_low = 3.3 × (R_ser + R_c) / (R_pu + R_ser + R_c) = 3.3 × 100.2 / 4800.2 = 0.069 V
  P4 VIL: TBD (Esp32-p4_datasheet_en.pdf is not extracted). 69 mV is far below any usual VIL.

Pull-up dissipation when closed: P = I²R = (0.69 mA)² × 4.7 kΩ = 2.2 mW per line.

Edge rate into the pin (pin + trace C ≈ 10 pF assumed):
  τ = 4.8 kΩ × 10 pF = 48 ns, far shorter than the 3 ms chatter.
```

## Subcircuits

### Per-line input network (×5 on the shield: ENC_A, ENC_B, ENC_SW, BTN1, BTN2)

```text
V3V3 ──[4.7 kΩ]──┬──[100 Ω]── JST pin (to the contact, then GND)
                 └── GPIO
```

The pull-up sits **between the series resistor and the GPIO**, so the idle level does not depend on the series R and the 100 Ω sits next to the connector.

`blocks/screen-control-io.yaml` lists the series resistors and says "MCU internal (or board) pull-ups". This research picks **board pull-ups, 4.7 kΩ**: the push switch needs ≥ 500 µA, the datasheet chatter figure was measured at 5 kΩ, and the P4 internal pull-up value is not yet read (TBD). Internal pull-ups may stay enabled in addition without harm.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Debounce RC (capacitor to GND on each line) | Chatter is 3 ms max (`page-07.md`), too long for a small RC. A capacitor on the GPIO side also discharges through the 100 Ω series R into the contact: 3.3 V / 100 Ω = 33 mA peak, over the encoder's 10 mA rating. Debounce in firmware. If a filter is wanted later, raise R_ser to ≥ 330 Ω (3.3 V / 10 mA) |
| Bypass capacitor | The encoder has no supply pin |
| External ESD diode | Decided under `q-protection-scope`, not by this part. The 100 Ω series resistors are the planned minimum |
