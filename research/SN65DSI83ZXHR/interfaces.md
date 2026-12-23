# SN65DSI83ZXHR — interfaces

## Bus: local I²C (configuration)

| Property | Value | Source |
|----------|-------|--------|
| Interface | I²C target, 2-wire, I²C spec v2.1; 8-bit subaddress; auto-increment on reads and writes | §7.5.1 (`pages/page-22.md`, `page-23.md`) |
| Address | 7-bit `0101 10x`, x = ADDR. **ADDR = GND → 0x2C (chosen)** (0x58 W / 0x59 R); ADDR = V1V8 → 0x2D (0x5A / 0x5B) | Table 7-3 (`tables/page-23-…yaml`) |
| Max clock | 400 kHz | `tables/page-08-3-…timing.yaml` |
| Logic levels | VIL ≤ 0.3 × VCC (0.54 V), VIH ≥ 0.7 × VCC (1.26 V), VOL ≤ 0.4 V at 4 mA; **abs max 2.175 V** | `page-07-…yaml`, `page-06-6-1-…yaml` |
| Internal pull-ups? | None on SCL/SDA. Inputs are failsafe (no clamp to VCC when unpowered) | pin table |
| Active when | EN high only (also accessible in ULPS) | §7.5.1 |
| Identity | CSR 0x00…0x08 = 0x35, 0x38, 0x49, 0x53, 0x44, 0x20, 0x20, 0x20, 0x01 (read 0x04 down to 0x00 as ASCII "DSI85"; this is the value this DSI83 datasheet gives) | `tables/page-24-be-modified…yaml` |

**Address collisions** (shared host bus GPIO12/13, `design-log/open-questions.md` `q-i2c-addresses`): 0x48 TMP102, 0x53 LTR-390, 0x3C/0x3D/0x3F IS31FL3236A. 0x2C is free (0x2D would be too).

**Level / topology (schematic-affecting):** the host bus is pulled up to **V3V3** on central. SCL/SDA here are 1.8 V parts with a 2.175 V abs max, so a **3.3 V ↔ 1.8 V I²C translator on display-board** is mandatory, with 4.7 kΩ pull-ups to V1V8 on the bridge side (`passives-required.md`). Pick a translator that goes Hi-Z on both sides when either supply is off, so an unplugged or unpowered display-board cannot clamp the shared bus that runs to six other cables (`q-i2c-bus-load`). The bus needs two pins on a display cable (`q-bridge-i2c`).

## Power sequencing

Display-board power comes from the same central V5V that runs the host, over `ic-display-power`. So the bridge powers up together with the host, long before the host's DSI is configured.

```text
Cold start (hardware-enforced)
1. V5V → TPS62933 → V3V3 → AP2112K-1.8 → V1V8 reaches ≥ 1.65 V        (Fig. 7-1: t_VCC)
2. EN held low by 220 nF + internal 200 kΩ; EN crosses VIH ≈ 53 ms later (33–76 ms)
   → satisfies "EN low→high after VCC reaches minimum" (§7.4.1)
   DSI inputs are failsafe, so the P4 may drive them before or after this.

Compliant initialization (firmware, Table 7-2, `tables/page-16-…yaml`)
1. Power on (above).
2. Host DSI: clock lane in HS (continuous), data lanes driven to LP11.
3. Assert DSI83_RST (FET on → EN low).                              wait ≥ 10 ms  (t_reset)
4. Release DSI83_RST (EN rises through the RC: ≈ 53 ms, ≤ 76 ms).    wait ≥ 10 ms after EN high
   (in practice wait ≥ 90 ms after release, or poll the ID at 0x2C, then wait 10 ms)
5. Write all CSRs (list below). The device does nothing until this is done.
6. Set PLL_EN (0x0D = 0x01).                                         wait ≥ 10 ms  (PLL lock ≥ 3 ms, 0x0A.7)
7. Set SOFT_RESET (0x09 = 0x01).                                     wait ≥ 10 ms
8. Host: data lanes to HS, start the video stream.                    wait ≥ 5 ms
9. (optional) Read back all CSRs and compare.
10. (optional) Write 0xFF to 0xE5 (clear errors).                     wait ≥ 1 ms
11. (optional) Read 0xE5: ≠ 0x00 → go back to step 2.
```

Cold start alone (EN released by the RC before the DSI clock runs) does **not** meet step 2-before-4. That is why EN needs host control (`DSI83_RST`) and not just the RC. Without a reset line, firmware could not re-run the sequence after a DSI fault either.

Panel side: the HD101IA-01U's own VCC → LVDS → backlight timing (and the reverse at power-off) is unknown (`q-panel-datasheet`). The bridge's LVDS outputs are Hi-Z while EN is low and carry zero-pixel data with syncs once configured (§7.4.3).

**Video stop / restart** (§8.1.1): stop = clear PLL_EN → stop the stream → data lanes LP11, clock stays HS. Restart = start the stream → PLL_EN = 1 → wait ≥ 3 ms → SOFT_RESET. **ULPS** (§7.3.2): host ULPS entry on all lanes; on exit wait for PLL lock (0x0A.7), then SOFT_RESET.

## Timing

| Parameter | Min | Typ | Max | Source |
|-----------|-----|-----|-----|--------|
| EN low for reset (VCC up) | 10 ms | | | `page-10-6-7-…yaml`, §7.4.1 |
| t_en (EN or ULPS exit → active) | | 1 ms | | `page-10-6-7-…yaml` |
| t_dis (to standby) | | 0.1 ms | | same |
| EN RC delay (220 nF × 200 kΩ, to 0.7 VCC) | ≈ 33 ms | 53 ms | ≈ 76 ms | calc in `passives-required.md` (R_EN tolerance assumed) |
| Init waits (steps 3, 4, 6, 7 / 8 / 10) | 10 ms / 5 ms / 1 ms | | | Table 7-2 ("minimum recommended") |
| PLL lock after PLL_EN_STAT = 1 | 3 ms | | | CSR 0x0A.7 (`page-24-1-r-o…yaml`) |
| DSI HS clock | 40 MHz | | 500 MHz | `page-08-3-…timing.yaml` |
| DSI data rate per lane | | | 1 Gbps | `page-01.md` |
| DSI setup / hold | 0.15 UI / 0.15 UI | | | same |
| LVDS pixel clock | 25 MHz | | 154 MHz | `page-10-6-7-…yaml` (t_c 6.49–40 ns) |
| I²C clock | | | 400 kHz | `page-08-3-…timing.yaml` |
| SSC on the input clock (optional) | 0.5 % | 1 % | 2 % center, 30–60 kHz | `page-10-6-7-…yaml` |

## Interrupts and status pins

| Pin | Direction | Idle state | Needs pull-up? | Consumer |
|-----|-----------|-----------|----------------|----------|
| IRQ (J9) | out, push-pull **active high** when IRQ_EN = 1; Hi-Z when IRQ_EN = 0 (default) | Hi-Z | No (a pull-down would be needed only if routed) | **None: NC.** Firmware polls CSR 0xE5 (CHA_SYNCH/CRC/UNC_ECC/COR_ECC/LLP/SOT_BIT errors, PLL_UNLOCK; write-1-to-clear) |

## Firmware notes

### DSI host (ESP32-P4) requirements

- **2 data lanes + clock**, DSI video mode (burst or non-burst with sync pulses or sync events), virtual channel 0 only, **no reverse-direction traffic** (no BTA, no DCS reads) (§7.4.6, note on page 22).
- **Clock lane continuous HS** for the whole stream (DSI-clock-derived pixel clock, §7.3.1, note on page 21). LP transitions apply to the data lanes only: at least once per frame, ideally every line.
- Pixel format: RGB888 24 bpp packed (DT 0x3E) for the 8-bit panel. RGB666 (0x1E packed / 0x2E loose) is also accepted.
- One whole scan line per pixel-stream packet (recommended). A line that ends mid-pixel is not allowed. The LVDS rate must be ≤ the DSI input rate.
- Pixel clock relation: **f_DSI_clk = N × pclk, N = 6** for 24 bpp on 2 lanes (`overview.md`). The P4's DSI PLL must hit that exactly, because the LVDS clock comes straight from it.

### CSR setup (step 5); final values wait on the panel timing (`q-panel-datasheet`)

Use read-modify-write wherever a register holds "reserved, must remain at default" bits (0x10.7:5, 0x18.4).

| CSR | Field | Value for this design | Source |
|-----|-------|-----------------------|--------|
| 0x0D | PLL_EN | 0x00 first (PLL must be off while 0x0A/0x0B change) | `page-25-www-…yaml` |
| 0x0A.3:1 / .0 | LVDS_CLK_RANGE / HS_CLK_SRC | range for pclk (62.5–87.5 MHz → 010) / 1 = DSI clock → **0x05** at 62.5–87.5 MHz | `page-24-1-r-o…yaml` |
| 0x0B.7:3 / .1:0 | DSI_CLK_DIVIDER / REFCLK_MULTIPLIER | N − 1 = 00101 (÷6) / 00 → **0x28** | same |
| 0x10.4:3 | CHA_DSI_LANES | **10 = two lanes** → 0x30 with reserved 6:5 = 01. SOT_ERR_TOL_DIS stays 0 | `page-25-1-r-o…yaml` |
| 0x11 | DSI EQ | 0x00 (none). Raise only if errors appear over the 100 mm FFC | same |
| 0x12 | CHA_DSI_CLK_RANGE | floor(f_DSI / 5 MHz), e.g. 426.7 MHz → 0x55; 500 MHz → 0x64 | same |
| 0x18 | DE/HS/VS polarity, CHA_24BPP_MODE (bit 3), CHA_24BPP_FORMAT1 (bit 1) | bit 3 = 1 (24 bpp, A_Y3 on). bit 1 = 0 for **VESA** (TI "format 2": 2 MSBs on Y3) or 1 for **JEIDA** (TI "format 1": 2 LSBs on Y3). Polarities per panel. E.g. VESA, HS/VS negative, DE positive → 0x78 | `page-25-…-2.yaml`, `page-26-…yaml`, Fig. 7-5/7-6 |
| 0x19 | CHA_LVDS_VOCM (bit 6), VOD swing (3:2) | default unless the panel's receiver CM/VID range needs otherwise | `page-26-…yaml`, `page-08-sll…yaml` |
| 0x1A | CHA_REVERSE_LVDS (bit 5), CHA_LVDS_TERM (bit 1) | per layout / default 200 Ω near-end | `page-26-…yaml` |
| 0x1B.5:4 | CHA_LVDS_CM_ADJUST | 00 (01 only with 0x19.6 = 1) | same |
| 0x20 / 0x21 | CHA_ACTIVE_LINE_LENGTH | 1280 = 0x500 → 0x00 / 0x05 | `page-27-…yaml`, §8.2.2 |
| 0x24 / 0x25 | CHA_VERTICAL_DISPLAY_SIZE | 800 = 0x320 → 0x20 / 0x03 (test pattern only) | same |
| 0x28 / 0x29 | CHA_SYNC_DELAY | **≥ 32 pixel clocks** (e.g. 0x20 / 0x00; TI's script uses 0x0120) | same |
| 0x2C / 0x2D | CHA_HSYNC_PULSE_WIDTH | panel TBD | same |
| 0x30 / 0x31 | CHA_VSYNC_PULSE_WIDTH | panel TBD | `page-27`/`page-28-…yaml` |
| 0x34 | CHA_HORIZONTAL_BACK_PORCH | panel TBD | `page-28-…yaml` |
| 0x36 / 0x38 / 0x3A | V back porch / H front / V front | test pattern only | same |
| 0x3C.4 | CHA_TEST_PATTERN | 0 (set 1 to bring up the panel without DSI; useful for first power-on) | same |
| 0xE0 / 0xE1 | IRQ_EN / error enables | 0x00 (IRQ not routed) | `page-29-…yaml` |

Then PLL_EN = 1 → 10 ms → SOFT_RESET → 10 ms → start video → 5 ms → clear 0xE5 → check 0xE5 = 0x00 (Table 7-2). SOFT_RESET must also be set again after any change to the DSI clock rate or a burst/non-burst switch (CSR 0x09 description).

### Constraints that reach the schematic

- **`DSI83_RST` (host GPIO, inverted: high = reset)** must reach display-board. The reserved GPIO 43/44 (VO4 domain, pull-down at the load) suit it: the 100 kΩ gate pull-down on display-board keeps the FET off, so EN follows the RC at power-up.
- **I²C SDA/SCL** must reach display-board through the 3.3 V ↔ 1.8 V translator.
- **No** host input is needed for IRQ.
