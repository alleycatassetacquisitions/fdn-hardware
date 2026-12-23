# SN74AHCT1G125DBVR — overview

- **Role in this design:** `lighting` ×1 (fin NeoPixel DIN) and `pdn-io` ×2 (PDN1 / PDN2 NeoPixel DIN). Three identical copies on the shield.
- **Package:** SOT-23-5 (DBV), 5 pins
- **Datasheet:** `datasheets/SN74AHCT1G125DBVR.pdf` → `datasheets/extracted/SN74AHCT1G125DBVR/`
- **Locked in:** `design-log/ic-selection.md` 2026-11-24

## What it does

A single non-inverting buffer with a 3-state output, powered from 5 V. Its inputs are TTL-compatible, so a 3.3 V GPIO counts as a valid high, and its output swings to the 5 V rail. That makes it the 3.3 V → 5 V level shifter for the WS2812-class data line. When OE is low the output follows A. When OE is high the output goes high-impedance.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VCC | 4.5–5.5 V | `tables/page-02-recommended-operating-conditions-see-note-3.yaml` |
| VIH min / VIL max | 2.0 V / 0.8 V | same |
| Input voltage | 0–5.5 V | same |
| Output current | ±8 mA | same |
| VOH | ≥ 4.4 V at −50 µA; ≥ 3.8 V at −8 mA (VCC 4.5 V, −40…85 °C) | `tables/page-02-electrical-characteristics-…yaml` (row text mangled; read from MIN column) |
| VOL | ≤ 0.1 V at 50 µA; ≤ 0.44 V at 8 mA | same |
| ICC | ≤ 10 µA static (5.5 V); +1.5 mA max per input at 3.4 V | same |
| tpd | "max 6 ns at 5 V" (feature list); 3.8–5.5 ns at 15 pF | `pages/page-01.md`, `tables/page-03-switching-characteristics-…yaml` |
| Operating temp | −40 to 85 °C | `page-02-recommended-…yaml` |
| Absolute maximum | **TBD** — the abs-max table did not extract | open item |

## Where it sits

```text
host GPIO (3.3 V) ─> [pulldown] ─> A ──[SN74AHCT1G125]── Y ─> ~33 Ω ─> NEOPIXEL_DIN_5V ─> JST DIN
                                  OE ─> GND                VCC ─< V5V (100 nF)
```

- **Rails in:** V5V (VCC), V3V3 domain signal on A
- **Rails out:** none; the output is the 5 V data line
- **Control signals:** A = `NEOPIXEL_DIN_3V3` (or the PDN `NEOPIXEL_DIN`), OE strapped

## Reference design

- **Figure:** none. This is an older TI datasheet with no typical-application section. The circuit is the design-log intent in `blocks/lighting.yaml`: VCC = V5V, OE low, 33 Ω in series with Y, 100 nF on VCC.
- **Deviation worth deciding:** the datasheet says OE *should be tied to VCC through a pull-up* to guarantee high-impedance during power-up and power-down. Our intent ties OE low (always enabled). See the control-pin table in `pins.md`.

## Open items

- [ ] Absolute-max table did not extract. Re-extract or read the PDF page 2 before sign-off. Not blocking drawing.
- [ ] WS2812 input-high threshold is not in `datasheets/`. Confirm VOH ≥ 3.8 V at 8 mA is enough for the chosen LED part (satellite side).
- [ ] Idle level of A while the host is still booting. See `q-din-idle` in `pins.md`.
