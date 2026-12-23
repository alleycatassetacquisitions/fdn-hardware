# AP2112K-1.8TRG1 — interfaces

No bus, no timing registers, no status pins. This file only records power sequencing, because the downstream bridge has a VCC-before-EN rule.

## Bus

n/a. The AP2112 has no digital interface.

## Power sequencing

```text
1. central V5V reaches display-board (ic-display-power)
2. TPS62933 (display-board) ramps V3V3, soft-start ≈ 4.8 ms with the 33 nF CSS of the shared design
3. AP2112K-1.8 EN is tied to V3V3 → turns on once V3V3 > 1.5 V (VIH) and VIN is high enough to regulate;
   its output tracks V3V3 up and settles at 1.8 V (tS = 20 µs typ once enabled, page-05 table)
4. SN65DSI83 EN must rise only after VCC > 1.65 V (SN65DSI83ZXHR pages/page-15.md, Figure 7-1).
   Set by the bridge's EN network (≈ 200 nF to GND, or a controller GPIO with 200 kΩ), not by this LDO
5. Host configures the bridge over I²C; only then does it draw its 77–112 mA active current
```

What enforces it in the schematic: step 3 is a wire (EN → VIN). Step 4 is the bridge pack's EN RC. The LDO's 50 mA foldback limit is not reached during start-up because the bridge is held in reset (step 4) until the 1.8 V rail is up.

## Timing

| Parameter | Min | Typ | Max | Source |
|-----------|-----|-----|-----|--------|
| Start-up time (no load) | — | 20 µs | — | `tables/page-05-ap2112-1-8-…yaml` |
| Output discharge resistance (EN low) | — | 60 Ω | — | `tables/page-05-ap2112-1-8-…yaml` |

## Interrupts and status pins

n/a. No power-good or fault output.

## Firmware notes

None. The LDO is always on with the display-board 3.3 V. Firmware resets the bridge through the bridge's EN, not through this LDO.
