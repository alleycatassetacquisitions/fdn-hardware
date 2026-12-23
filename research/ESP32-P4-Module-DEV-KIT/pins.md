> **SUPERSEDED 2026-12-20.** The project moved from this dev board plus a shield to the bare ESP32-P4-Module on a central board. Kept as history and as the source of the Ethernet/USB/boot circuits the dev kit used. Current plan: `research/ESP32-P4-Module/`.

# DEV-KIT 40-pin header (P6) — physical map

Source: datasheets/ESP32-P4-Module-DEV-KIT-Schematic.pdf, page 1 (P6 block, rendered 700 dpi) cross-checked against the page 2 silkscreen. Both agree on every net.

**Numbering = physical Pi-style (pin 1 = 3V3, pin 2 = 5V).** Caution: the schematic *symbol* for P6 labels its columns with odd/even swapped (symbol pin 1 = VCC_5V). Do not copy symbol numbers. KiCad `Conn_02x20_Odd_Even` on the shield uses physical numbers below. 28 GPIOs total (15 odd, 13 even).

| Pin | Net | | Pin | Net |
|----:|-----|-|----:|-----|
| 1 | 3V3 (ESP_3V3) | | 2 | **5V (VCC_5V)** |
| 3 | GPIO7 — I²C SDA | | 4 | **5V (VCC_5V)** |
| 5 | GPIO8 — I²C SCL | | 6 | GND |
| 7 | GPIO23 | | 8 | GPIO37 — U0TXD |
| 9 | GND | | 10 | GPIO38 — U0RXD |
| 11 | GPIO21 | | 12 | GPIO22 |
| 13 | GPIO20 | | 14 | GND |
| 15 | GPIO6 | | 16 | GPIO5 |
| 17 | 3V3 (ESP_3V3) | | 18 | GPIO4 |
| 19 | GPIO3 | | 20 | GND |
| 21 | GPIO2 | | 22 | GPIO1 |
| 23 | GPIO0 | | 24 | GPIO36 |
| 25 | GND | | 26 | GPIO32 |
| 27 | GPIO24 — USB1 D− | | 28 | GPIO25 — USB1 D+ |
| 29 | GPIO33 | | 30 | GND |
| 31 | GPIO26 | | 32 | GPIO54 — C6_EN |
| 33 | GPIO48 | | 34 | GND |
| 35 | GPIO53 — PA_CTRL | | 36 | GPIO46 |
| 37 | GPIO47 | | 38 | GPIO27 |
| 39 | GND | | 40 | GPIO45 — SD power ctrl |

## Power on the header

- Pins 2, 4 = `VCC_5V`, with a **D1 SMF5.0CA bidirectional 5 V TVS** to GND on that net (correction to earlier note that said no TVS). Pins 1, 17 = 3V3 from the host MP1658 buck (3 A max).
- Shield feeds the host here: buck 5 V → pins 2 and 4; GND on 6, 9, 14, 20, 25, 30, 34, 39. TVS standoff is 5.0 V, so keep the feed ≤ ~5.25 V.

## Avoid / reserved

| GPIO | Reason |
|------|--------|
| 37, 38 | UART0 to CH343 USB-UART console; never for PDN serial |
| 53 | NS4150B speaker amp enable |
| 54 | ESP32-C6 reset (C6_EN) |
| 24, 25 | USB1 D−/D+ (also USB-A/H2 path through mux) |
| 7, 8 | Shared I²C: codec ES8311, DSI/CSI, header I²C connectors. Use as the sensor bus (TMP102 0x48, LTR-390UV 0x53) |
| 45 | Drives SD-card power switch gate (10 k pulldown). Usable only if the SD slot is unused |
| 36 | P4 strapping-class pin (GPIO34–38 family). Verify default level in datasheets/Esp32-p4_datasheet_en.pdf before loading it |

GPIO0–5 may carry JTAG/32 kHz-crystal alternate functions on the P4: verify in the datasheet; plain GPIO use should be fine.

## Free pool (shield I/O)

0, 1, 2, 3, 4, 5, 6, 20, 21, 22, 23, 26, 27, 32, 33, 46, 47, 48 = **18 clean**, plus 36 (caution) and 45 (SD-conditional) = 20.

## Candidate assignment (proposal, user may change when drawing)

> **2026-12-19 (rev 2):** NeoPixel DIN lines are gone (LEDs are I²C now), noodle PWM added, jack GPIO2 added. Demand is **22 vs 20**, 2 short (`q-gpio-margin`). Policy: put as many signals on the header as fit; **BTN1 and BTN2 have no header pin** (the encoder switch covers select). If the budget keeps biting the user will change host. A GPIO expander on the shared I²C bus would also cover the buttons.

| Function | GPIO |
|----------|------|
| PDN1 JACK_TX / RX | 20 / 21 |
| PDN1 JACK_GPIO1 / GPIO2 | 5 / 6 |
| PDN1 NFC_TX / RX | 22 / 23 |
| PDN2 JACK_TX / RX | 26 / 27 |
| PDN2 JACK_GPIO1 / GPIO2 | 47 / 46 |
| PDN2 NFC_TX / RX | 32 / 33 |
| ENC_A / ENC_B / ENC_SW | 2 / 3 / 4 |
| FAN1_PWM / FAN2_PWM | 48 / 36 (verify strap) |
| NOODLE12_PWM1 / NOODLE12_PWM2 / NOODLE5_PWM | 45 (SD slot must stay unused) / 0 / 1 |
| BTN1 / BTN2 | **unassigned** (no pins left) |
| I²C SDA/SCL (TMP102, LTR-390UV, 3× IS31FL3236A) | 7 / 8 |

GPIOs 5 and 47 (JACK_GPIO1) are carried over from the old JACK_DETECT lock; 6 and 46 are the former NeoPixel DIN pins reused for JACK_GPIO2. GPIO0/1 carry noodle PWM: check JTAG/32 kHz alternate functions and boot behaviour (noodle gate pull-downs keep the noodles off while the host boots).
