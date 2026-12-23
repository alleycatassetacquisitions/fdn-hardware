# IS31FL3236A-QFLS2-TR — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review. The PDN's locked 0402 groups (`pdn-interface-hardware/bom-targets.yaml`: 3.3k, 10k, 100 nF, 10 µF, 1 µF) are the reuse candidates then (constraints rule "reuse exact PDN parts").

This file is what `/schematic-review` diffs the as-built schematic against.

Operating point: VCC = LED anode rail = V3V3 (3.3 V nominal, 3.2–3.4 V assumed), REXT 3.3 kΩ, IMAX 23 mA, firmware cap ≈ 10 mA average per channel.

## pdn-interface (`pdn-interface.leds`, one IC per board, built twice)

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| REXT, sets IMAX | R_EXT (40) – GND | 3.3 kΩ | **1 %** | 0402, any | **yes** (sets every channel's current) | Formula 2 `pages/page-11.md`; PDN R24/R26 |
| SDB pull-up | SDB (36) – V3V3 | 10 kΩ | 5 % ok | — | **yes** (strap: must not float) | `design.yaml` q-led-sdb; input current 5 nA `page-05-electrical-…yaml` |
| AD strap | AD (37) | 3-pad solder jumper: GND (PDN1, 0x3C) / V3V3 (PDN2, 0x3F) | — | — | **yes** (address strap; unbridged = floating) | `design.yaml`; `tables/page-07-…slave-address…yaml`; PDN U5 AD = GND, U7 AD = VCC |
| VCC bulk (×2) | VCC/anode node – GND | 10 µF | 20 % | ≥ 6.3 V (10 V preferred for DC bias), X5R+ | no | PDN C18/C20; `design.yaml` |
| VCC HF decoupling (×2) | VCC (38) – GND, one at the pin | 100 nF | 10 % | ≥ 6.3 V, X7R | no (placement matters) | Figure 1; PDN C19/C21 |
| VCC mid decoupling | VCC (38) – GND | 1 µF | 10–20 % | ≥ 6.3 V | no | Figure 1; PDN C26 |

The PDN set (2 × 10 µF, 2 × 100 nF, 1 µF) was shared by **two** drivers there; here it serves one. Kept as `design.yaml` states (cheap, and the 4 LEDs share the node).

## fin-leds (`fin-leds.leds`)

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| REXT, sets IMAX | R_EXT (40) – GND | 3.3 kΩ | **1 %** | 0402 | **yes** | Formula 2; `design.yaml` |
| SDB pull-up | SDB (36) – V3V3 | 10 kΩ | 5 % ok | — | **yes** (must not float) | q-led-sdb |
| AD strap | AD (37) | **direct trace to SCL** (0x3D), no part | — | — | **yes** (strap) | `design.yaml` q-led-address; `pages/page-07.md` "AD connected to SCL, AD = 01" |
| Input bulk | J1 V3V3 – GND | **TBD**: 2 × 10 µF proposed (PDN value) | 20 % | ≥ 6.3 V (10 V preferred), X5R+ | no | `design.yaml` "bulk at the input connector" (value not given) |
| VCC HF decoupling | VCC (38) – GND | 100 nF | 10 % | ≥ 6.3 V | no | `design.yaml` "100 nF per driver supply pin" (one VCC pin → one cap); Figure 1 |
| VCC mid decoupling | VCC (38) – GND | 1 µF | 10–20 % | ≥ 6.3 V | no | Figure 1 (not in `design.yaml`; add) |

fin-leds switches up to 33 × 11.5 mA ≈ 0.38 A (0.76 A at IMAX) in one synchronous edge at the PWM frequency, so the bulk sits where the anode current enters (J1) and the LED anodes fan out from there. 22 kHz PWM (4Bh = 0x01) moves the MLCC hum out of the audible band (`pages/page-12.md`).

**Critical = yes** for anything that sets a voltage, current limit, timing, or strapping state.

## Calculated values

```text
IMAX = x × VEXT / REXT                          (Formula 2, pages/page-11.md; x = 58.5, VEXT = 1.3 V)
     = 58.5 × 1.3 V / 3.3 kΩ = 23.05 mA          → matches the IOUT row: 23 mA typ at REXT 3.3 kΩ, VOUT 0.6 V
  REXT ±1 %:  22.8–23.3 mA (resistor only; x and VEXT spread are not specified → total tolerance TBD)
  REXT min 2 kΩ → 38 mA (page-11)

Peak per channel  I_peak = IMAX / k,  k = 1, 2, 3, 4 for SL = 00, 01, 10, 11 (26h–49h bits D2:D1)
                  = 23.0 / 11.5 / 7.7 / 5.8 mA
Average           I_avg  = I_peak × PWM / 256       (Formula 1, pages/page-08/09)

Firmware cap 10 mA average (PDN practice, pdn-interface-hardware/constraints.md):
  SL = 01 (11.5 mA peak), PWM ≤ 222  → 11.5 × 222/256 = 9.97 mA
  or SL = 10 (7.7 mA peak), any PWM
  LED die abs max IF = 25 mA DC (NH-Z1921RGBA-SG abs-max table): SL = 00 at 23 mA is still inside it.

Alternative hardware cap (q-led-rext — **not taken**; user chose 3.3 kΩ as on the PDN, 2026-12-20):
  REXT for IMAX ≈ 11 mA: 58.5 × 1.3 / 0.011 = 6.9 kΩ → 6.8 kΩ (E12) gives 11.2 mA
  Effect: no firmware path can exceed ~11 mA, lower VHR need (helps G/B headroom), fin-leds worst case 0.38 A instead of 0.77 A.
  Cost: deviates from the PDN's 3.3 kΩ; full brightness = today's SL = 01.
```

Thermal and headroom equations with numbers: `pins.md` ("Per-channel power and thermal", "LED headroom").

## Subcircuits

### Address strap (pdn-interface)

| Role | Value | Note |
|------|-------|------|
| 3-pad jumper, centre = AD | GND side / V3V3 side | one side must be bridged on every board. Prefer GND side pre-bridged by a thin trace (cut for PDN2), or pull-down + 2-pad jumper to V3V3 (`q-led-ad-jumper`) |

## Not required

| Component | Why omitted |
|-----------|-------------|
| I²C pull-ups (SDA/SCL) | One set on central for the whole bus (`design.yaml` central.sensors-io, decisions 2026-12-20); PDN interface board has none either |
| LED series resistors | Constant-current sinks; a resistor only steals headroom, which is already short for G/B |
| SDB RC / GPIO | No cable pin; register defaults keep outputs off (`interfaces.md`) |
| Pull-downs on unused OUTx | Unused outputs left NC with OUT bit = 0 (PDN U7 practice) |
| Series R on SDA/SCL at the satellite | Not in `design.yaml` for these blocks (central.sensors-io puts ~100 Ω series + ESD at its own I²C connectors) |
