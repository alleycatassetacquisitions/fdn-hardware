# IS31FL3236A-QFLS2-TR — interfaces

## Bus

| Property | Value | Source |
|----------|-------|--------|
| Interface | I²C, **write-only** (A0 = R/W must be 0; no register read-back, only ACK) | `pages/page-07.md` |
| Address | 8-bit write byte `0111 1 A2 A1 0`, A2:A1 set by AD | `tables/page-07-…slave-address…yaml` |
| Max clock | 400 kHz | `tables/page-06-…switching-characteristics…yaml` |
| tR / tF | ≤ 300 ns (receiving) | same |
| Logic levels | VIL ≤ 0.4 V, VIH ≥ 1.4 V (VCC 2.7–5.5 V) | `page-05-electrical-…yaml` |
| Pin limits | SDA/SCL ≤ VCC + 0.3 V | `page-05-…absolute-maximum-ratings.yaml` |
| Internal pull-ups? | none stated; datasheet shows 4.7 kΩ external at the MCU | Figure 1 |
| Auto-increment | yes, register pointer +1 per data byte | `pages/page-07.md` |

### AD strap → address

| AD tied to | A2:A1 | 8-bit write | 7-bit | Used by |
|------------|-------|-------------|-------|---------|
| GND | 00 | 0x78 | **0x3C** | pdn-interface build PDN1 (PDN U5 does the same) |
| SCL | 01 | 0x7A | **0x3D** | fin-leds |
| SDA | 10 | 0x7C | 0x3E | spare |
| VCC | 11 | 0x7E | **0x3F** | pdn-interface build PDN2 (PDN U7 does the same) |

`q-led-address` verified against the datasheet table: the three addresses in `design.yaml` are correct and distinct.

**Shared bus check:** all three drivers sit on one bus (central GPIO12/13, ic-pdn-1/2 pins 13/14, ic-fin-leds pins 4/5, the two sensor ports). Other devices: TMP102 0x48, LTR-390UV-01 0x53 (`design-log/architecture.md`). No collision. Only 0x3E is left for a fourth IS31 on this bus. Bus loading over six cables is `q-i2c-bus-load` (tR ≤ 300 ns limit above applies at this end too).

## Power sequencing

```text
1. V3V3 rises (VCC and LED anodes together; same net, so OUTx ≤ VCC + 0.3 V always holds)
2. Chip POR: all registers default (pages/page-09.md "On initial power-up ... reset to their default values for a blank display")
3. SDB follows V3V3 through its 10 kΩ pull-up → hardware shutdown released; rising edge resets the I²C block only
4. Outputs stay dark: SSD = 0 (software shutdown), every OUT bit = 0, every PWM = 0
5. Firmware runs the init sequence below
```

**`q-led-sdb` verified.** Power-up defaults (`tables/page-08-table-3-00h-shutdown-register.yaml`, `…table-4-…pwm-register…yaml`, `tables/page-09-table-5-…led-control-register…yaml`, `…table-6-4ah-global-control-register.yaml`): 00h SSD = 0 = software shutdown; 01h–24h PWM = 0x00; 26h–49h OUT = 0 (LED off), SL = 00; 4Ah G_EN = 0 (= normal, not shutdown); 4Bh OFS = 0 (3 kHz). Three separate gates hold the LEDs off until firmware writes them, so tying SDB high is safe. Brown-out behaviour below 2.7 V is not specified (TBD); a partial reset could leave old values latched, so firmware should re-run the init after any host reset.

Differences from the PDN: the PDN keeps SDB low (100 kΩ pull-down) until its firmware has written SL and PWM, then drives `LED_OFF` high (`pdn-interface-hardware/constraints.md`). FDN cannot hard-disable the drivers; the soft equivalent is SSD = 0 or G_EN = 1.

## Register init sequence (essentials)

All writes: START, 0x78/0x7A/0x7E, register address, data… (auto-increment), STOP.

| Step | Register | Write | Effect | Source |
|------|----------|-------|--------|--------|
| 1 | 4Fh Reset | 0x00 | all registers to default (optional, makes re-init after a host reset deterministic) | `pages/page-09.md` |
| 2 | 4Bh Output frequency | 0x01 | 22 kHz PWM: no audible MLCC hum (default 0x00 = 3 kHz) | `table-7`, `pages/page-12.md` |
| 3 | 26h–49h LED control (OUT1–36, reg = 0x25 + OUT#) | used channels 0x03 (OUT = 1, SL = 01 = IMAX/2 = 11.5 mA); unused 0x00 | channel on + peak current. Other codes: 0x01 SL = 00 (23 mA), 0x05 IMAX/3, 0x07 IMAX/4 | `table-5`, `pages/page-09.md` |
| 4 | 01h–24h PWM (OUT1–36, reg = 0x00 + OUT#) | 0x00 to start; ≤ 222 at SL = 01 for the 10 mA cap | 256-step duty | `table-4`, Formula 1 |
| 5 | 25h PWM Update | 0x00 | **latches** 01h–24h and 26h–49h from the temporary registers. Nothing changes on the outputs without it | `pages/page-09.md` |
| 6 | 4Ah Global control | 0x00 | G_EN = 0 = all LEDs enabled (default; write 0x01 to blank all) | `table-6` |
| 7 | 00h Shutdown | 0x01 | SSD = 1 = normal operation (0 = software shutdown) | `table-3` |

Each frame after init: write PWM 01h… (one burst with auto-increment: 12 bytes on pdn-interface, 33 on fin-leds), then 25h = 0x00. LED control registers only need rewriting when the current scale changes, and also need the 25h update.

Gamma: datasheet gives 32- and 64-step tables (`pages/page-11.md`, Tables 8/9) for breathing effects.

## Timing

| Parameter | Min | Typ | Max | Source |
|-----------|-----|-----|-----|--------|
| fSCL | — | — | 400 kHz | `page-06-…switching…yaml` |
| tBUF (STOP→START) | 1.3 µs | — | — | same |
| tHD,STA / tSU,STA / tSU,STO | 0.6 µs | — | — | same |
| tSU,DAT | 100 ns | — | — | same |
| tLOW / tHIGH | 1.3 µs / 0.7 µs | — | — | same |
| tR, tF | — | 20 + 0.1·Cb | 300 ns | same |
| PWM frequency | — | 2.9 / 21.6 kHz | — | `page-05-electrical-…yaml` (Figure 8 shows the spread vs VCC and temperature, image) |

## Interrupts and status pins

| Pin | Direction | Idle state | Needs pull-up? | Consumer |
|-----|-----------|-----------|----------------|----------|
| SDB | in | high | yes, 10 kΩ to V3V3 (no host line) | — |
| AD | in | strap | hard tie / jumper | — |

No interrupt, fault or open/short-detect output on this part.

## Firmware notes

- Write-only part: detect presence by the address ACK only. A missing ACK at 0x3C/0x3D/0x3F = cable unplugged or AD jumper left open.
- Enforce the per-channel cap (SL = IMAX/2 + PWM ≤ 222, or SL = IMAX/3) in the driver layer, as on the PDN. SL defaults to 00 = full 23 mA, so code that sets OUT = 1 without SL runs at the hardware max (0.77 A on fin-leds).
- The power governor in `architecture.md` assumes the cap; the uncapped case is the "LED cap fails" row (V3V3 2.6 A).
- Channel map: OUT(3k−2)/OUT(3k−1)/OUT(3k) = R/G/B of LED k (decided 2026-12-20, PDN convention, `q-led-channel-map`).
