# SMBJ15A — overview


- **Role in this design:** `power-input` — 12 V input TVS, clamps hot-plug and supply transients before they reach the buck
- **Package:** DO-214AA (SMB), 2 terminals, unidirectional (cathode band)
- **Datasheet:** `datasheets/SMBJ15A.pdf` → `datasheets/extracted/SMBJ15A/` (no table YAML; values come from pages 1–3)
- **Locked in:** `design-log/ic-selection.md` 2026-12-14 (symbol `global:SMBJ15A_C83846`)

## What it does

A 600 W transient-voltage-suppressor diode. Below its 15 V stand-off voltage it looks like an open circuit. A surge above about 16.7 V drives it into breakdown and it clamps the line near 24.4 V at the rated surge current, diverting the energy to ground. Placed across the protected 12 V rail it keeps the TPS62933 (VIN abs max 32 V) safe.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Stand-off voltage VR | 15.0 V | `pages/page-02.md`, row SMBJ15A |
| Breakdown VBR | 16.70 V min, 18.50 V max at 1 mA | same |
| Clamping voltage VC | 24.4 V at IPP = 24.6 A | same |
| Reverse leakage IR | 1 µA max at 15 V | same |
| Temperature coefficient of VBR | 0.083 %/°C | same |
| Peak pulse power | 600 W (10/1000 µs) | `pages/page-01.md` |
| Peak forward surge | 100 A (8.3 ms half sine) | same |
| Forward voltage (uni) | 3.5 V max at 50 A | same |
| Steady dissipation | 5.0 W on an infinite heat sink at 50 °C lead | same |
| Thermal | RθJL 20 °C/W, RθJA 100 °C/W | same |
| Junction temp | −65 to 150 °C | same |

## Where it sits

```text
AO4407A source ──┬──> fuse / PPTC ──> bulk ──> TPS62933 VIN
                 │
           SMBJ15A (cathode band to +12 V, anode to GND)
                 │
                GND
```

- **Rails in/out:** protected 12 V node (`V12V` after the P-FET)
- **Control signals:** none

## Reference design

- **Figure:** none in the datasheet for this use. The pad layout and polarity marking are on `pages/page-05.md`.
- **Deviations:** none.

## Open items

- [ ] **The supply must be a regulated 12 V that never exceeds ~15 V.** At 15 V it begins to conduct 1 µA; above VBR min (16.7 V) it conducts hard. An unregulated brick can float well above 12 V at light load, which would cook the TVS. `q-barrel-spec` is still open.
- [ ] **Sustained overvoltage.** If someone plugs in a 24 V adapter the TVS conducts continuously and relies on the input fuse to open. The fuse is not chosen yet (`ic-selection.md` "Still open"). Size it to open before the 5 W steady-state rating is exceeded.
- [ ] **Clamp vs AO4407A gate rating.** See `q-pfet-vgs`.
