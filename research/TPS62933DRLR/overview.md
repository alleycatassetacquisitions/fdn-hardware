# TPS62933DRLR — overview


- **Role in this design:** `power-input` — 12 V → 5 V (V5V) 3 A synchronous buck
- **Package:** SOT-583 (DRL), 8 pins, 1.6 × 2.1 mm, **no exposed pad** (`tables/page-01-…device-information.yaml`)
- **Variant:** plain `TPS62933` = 3 A, PFM at light load, **SS pin (no PG pin)** (`tables/page-03-pinout-…device-comparison.yaml`). Pin 7 is soft-start, not power-good.
- **Datasheet:** `datasheets/TPS62933.pdf` → `datasheets/extracted/TPS62933/`
- **Locked in:** `design-log/ic-selection.md` 2026-12-14

## What it does

Peak-current-mode synchronous buck with both FETs inside (76 mΩ high-side, 32 mΩ low-side). It takes the protected 12 V rail (after reverse-polarity FET, TVS and fuse) and makes the shield's 5 V rail. The host board's 5 V header, the 40-pin 5 V pins and the satellite star all hang off this one output. Output voltage is set by a two-resistor divider to a 0.8 V reference. Switching frequency is chosen by the RT pin (floating = 500 kHz). Soft-start time is set by one capacitor. At light load it drops into pulse-skipping (PFM) to save power, so output ripple and switching frequency vary with load.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| VIN operating | 3.8–30 V | `tables/page-05-8-3-…recommended-operating-conditions…yaml` |
| VIN abs max | 32 V (read from a mangled row: `VIN … −0.3 / 32`) | `tables/page-05-8-1-…absolute-maximum…yaml`; also confirmed in `design-log/ic-selection.md` |
| VIN UVLO | rise 3.4 / 3.6 / 3.8 V, fall 3.1 / 3.3 / 3.5 V (min/typ/max), 300 mV hysteresis | `tables/page-06-the-electrical-…yaml` |
| VOUT range | 0.8–22 V | `page-05-8-3-…yaml` |
| IOUT | 0–3 A | `page-05-8-3-…yaml` |
| VFB reference | 0.8 V; 0.792–0.808 (25 °C), 0.784–0.816 (−40…150 °C) | `page-06-the-electrical-…yaml` |
| High-side current limit | 4.2 / 5 / 5.8 A (min/typ/max) | `page-06-the-electrical-…yaml` |
| Low-side (valley) current limit | 2.9 / 3.8 / 4.5 A | `page-07-the-electrical-…yaml` |
| Switching frequency | RT floating → 450/500/550 kHz; RT = GND → 1.2 MHz; RT resistor → 200–2200 kHz | `page-07-…yaml`, `page-20-…rt-pin-resistor-settings.yaml` |
| Min on / off time | 70 ns / 140 ns; max duty 98 % | `page-07-…yaml`, `pages/page-16.md` |
| Soft-start | charge current 5.5 µA typ; `tSS = 0.8 V × CSS / 5.5 µA`; **min CSS 6.8 nF (≈1 ms), do not float** | `page-07-…yaml`, `pages/page-04.md`, `pages/page-22.md` |
| EN threshold | rise 1.21 V typ / fall 1.17 V; internal pull-up 0.7 µA (+1.4 µA hysteresis current once enabled) | `page-06-the-electrical-…yaml` |
| Quiescent / shutdown | 12 µA nonswitching / 2 µA shutdown | `page-06-…yaml` |
| OVP / UVP | OVP 115 % (112–118); UVP 65 % → hiccup, restart after 10.5 × tSS | `page-07-…yaml` |
| Thermal shutdown | 165 °C, 30 °C hysteresis | `page-07-…yaml` |
| RθJA | 112.2 °C/W JEDEC, 60.2 °C/W on the TI EVM (datasheet says **do not use for design**, §10.2.2.11) | `tables/page-06-8-4-thermal-information.yaml` |
| ESD | HBM ±2 kV, CDM ±500 V | `page-05-2-…yaml` |

## Where it sits

```text
12V barrel jack ─> reverse-polarity P-FET (AO4407A) ─> TVS (SMBJ15A) ─> fuse/PPTC ─> bulk
                                                                                         │ protected 12 V
                                                                                         ▼
                                                                                  TPS62933DRLR
                                                                                         │ V5V
                    host SH1.0 5 V header · 40-pin pins 2/4 · V5V star ─> PPTC ─> display / NeoPixel / fans / PDN
```

- **Rails in:** protected 12 V (net name TBD; `design.yaml` lists only `V12V` at the jack)
- **Rails out:** `V5V`, budget 15 W peak ≈ 3 A in `blocks/power-input.yaml`
- **Control signals:** none required. EN may float or take a UVLO divider. No PG on this variant.

## Reference design

- **Figure:** Figure 10-1, "TPS62933 5-V Output, 3-A Reference Design" (`images/TPS62933.pdf-0028-10.png`, page 28). It is also the TPS62933EVM.
- **Deviations from the figure:**
  - The figure's input range is 5.5–30 V. Ours is about 12 V nominal with the TVS clamp at 24.4 V, so the same parts apply.
  - The figure has jumpers JP1 (EN) and JP2 + R3 (RT). We do not need jumpers. EN gets a UVLO divider or floats; RT floats.
  - R5 (49.9 Ω in series with the FB divider) and C9 (10 pF, DNP) are test and tuning options. See `passives-required.md` → Not required.

## Open items

- [ ] **15 W peak budget = 3 A = the part's rated maximum.** No headroom. See `design-log/open-questions.md` → `q-buck-margin`.
- [ ] **UVLO divider yes or no.** Floating EN starts at ~3.6 V VIN, which is a weak start for a brick supply. Recommend the datasheet's 8 V / 7 V divider. User decision.
- [ ] **Bulk capacitance downstream of V5V.** The datasheet limits total COUT but the limit is in another app report, not in this PDF. See `q-buck-cout-max`.
- [ ] **Datasheet text vs figure conflict:** §10.2.2.6 says R2 = 80.7 kΩ, Figure 10-1 shows 88.7 kΩ. See `passives-required.md`.

## Second instance (3.3 V)

`central.power-3v3` uses a second TPS62933DRLR (qty 2) from V12V → V3V3. Only the divider, inductor and output caps change: see `passives-required.md` → Instance 2. Its input is V12V (not V5V), and V3V3 feeds the module ESP_3V3 pads 85/86 and VBAT pad 84. No power-good pin, so sequencing between V5V and V3V3 is not enforced by hardware.
