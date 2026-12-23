# AO4407A — overview


- **Role in this design:** `power-input` — reverse-polarity protection P-FET in the 12 V positive line, between the barrel jack and the TVS
- **Package:** SOIC-8
- **Datasheet:** `datasheets/AO4407A.pdf` → `datasheets/extracted/AO4407A/`
- **Locked in:** `design-log/ic-selection.md` 2026-12-14

## What it does

A P-channel MOSFET used as a nearly lossless diode. It sits in series with the +12 V line. With the jack wired correctly, the gate is held at ground, so the gate-to-source voltage is about −12 V and the channel is fully on with roughly 13 mΩ of resistance. If the supply is plugged in backwards, the source stays at 0 V, the gate-to-source voltage is 0 V, the channel is off, and the body diode is reverse biased, so nothing reaches the board.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VDS | −30 V | `pages/page-01.md` (feature list), `tables/page-02-electrical-characteristics…yaml` (BVDSS −30 V) |
| VGS | ±25 V ("25V gate rating") | `pages/page-01.md` description, IGSS test at ±25 V in page-02 table |
| ID | −12 A at VGS = −10 V | `pages/page-01.md` feature list |
| RDS(on) max | 11 mΩ at −20 V; 13 mΩ at −10 V; 38 mΩ at −5 V (typical 8.5 / 10 / 27 mΩ) | `tables/page-02-electrical…yaml` |
| VGS(th) | −1.7 / −2.3 / −3 V (min/typ/max) | same |
| Body diode | −0.7 V typ, −1 V max at −1 A; **−3 A continuous** | same |
| Ciss / Coss / Crss | 2060 (2600 max) / 370 / 295 pF | same |
| Qg (−10 V) | 30 / 39 nC | same |
| Turn-on / turn-off delay | 11 ns / 24 ns | same |
| Thermal | RθJA 40 °C/W max (10 s), 75 °C/W steady state | `tables/page-01-ajunction-and-storage-temperature-range…yaml` |
| Junction temp | −55 to 150 °C | same |
| Abs-max VDS/VGS/ID table | **did not extract**; values above come from the feature list and electrical tests | open item |

## Where it sits

```text
barrel jack (+) ──> D ┐
                      AO4407A   S ──> TVS / fuse / bulk ──> TPS62933 VIN
        GND <── R ──── G ┘
```

- **Rails in:** jack `V12V` (unprotected side)
- **Rails out:** protected 12 V toward the TVS, fuse and buck
- **Control signals:** none. The gate is tied to GND through a resistor.

## Reference design

- **Figure:** none; this is a discrete MOSFET. This is the standard high-side reverse-polarity circuit (drain toward the connector, source toward the load, gate to ground).
- **Deviations:** none.

## Open items

- [ ] **VGS margin against the TVS clamp.** After a surge the source is held at the TVS clamp, 24.4 V. With the gate at 0 V that is VGS = −24.4 V against a ±25 V rating, a 0.6 V margin. See `q-pfet-vgs` in `design-log/open-questions.md`.
- [ ] **Abs-max table did not extract.** Re-extract or read page 1 before sign-off. ID at higher ambient (the −9.2 A figure in `ic-selection.md`) is from that table.
- [ ] **Body diode is only rated −3 A continuous.** The input bulk charges through it until the channel turns on at hot-plug. Pulses are covered by the 60 A on-state spec, but the gate network should not hold the FET off for long.
