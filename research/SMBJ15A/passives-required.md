# SMBJ15A — required passives

Values and nominals only. **LCSC = TBD** until `/component-select` passive mode runs after review.

This part has no required external passives. The TVS itself is the protection element.

| Role | Pin / node | Value | Tolerance | Rating | Critical? | Source |
|------|-----------|-------|-----------|--------|-----------|--------|
| (none) | — | — | — | — | — | — |

## Calculated values

```text
Headroom to the load: VC at rated IPP = 24.4 V (pages/page-02.md) vs TPS62933 VIN abs max 32 V → 7.6 V margin.
  The clamp at real surge currents below 24.6 A is lower than 24.4 V.
Standoff vs supply: VR = 15.0 V vs brick 12 V ±10 % (10.8–13.2 V) → 1.8 V margin. Leakage ≤ 1 µA at 15 V.
  Breakdown drops with temperature: VBR min at 85 °C ≈ 16.7 × (1 + 0.00083 × 60) = 17.5 V, so it rises when hot and falls when cold.
  At −40 °C: 16.7 × (1 − 0.00083 × 65) = 15.8 V, still above 15 V.
Continuous dissipation if a 24 V adapter is plugged in: current is limited only by the supply and the fuse.
  Limit: 5.0 W steady (pages/page-01.md, on an infinite heat sink; far less on a PCB at RθJA 100 °C/W).
  Example: 24.4 V × 2 A = 49 W, about ten times the steady rating. A fuse or PPTC opens in time only if it trips fast at that current; otherwise the TVS fails (typically shorted, per the datasheet feature list "typical failure mode is short"), which then blows the fuse.
  So a continuous overvoltage is destructive to the TVS. Protection against a wrong adapter is the supply spec (`q-barrel-spec`) plus the fuse, not the TVS.
```

## Subcircuits

None.

## Not required

| Component | Why omitted |
|-----------|-------------|
| Series resistor / PTC with the TVS | The input fuse already sits after it |
| Second (bidirectional) TVS | The P-FET blocks reverse polarity ahead of this part |
