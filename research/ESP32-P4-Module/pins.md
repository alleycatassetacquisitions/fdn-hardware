# ESP32-P4-Module — castellated pad map and GPIO plan

Sources: Waveshare wiki pin description (https://docs.waveshare.com/ESP32-P4-Module, transcribed by a web-fetch subagent) cross-checked against the module schematic `datasheets/ESP32-P4-Module-schematic-V1.1.pdf` (image-only, see `datasheets/extracted/ESP32-P4-Module-schematic-V1.1/images/`). The Espressif ESP32-P4 datasheet (`datasheets/Esp32-p4_datasheet_en.pdf`) is not extracted yet. Items marked *(verify)* need that.

Module: 25 × 25 mm, 88 castellated pads, 1 mm pitch, 3.3 V only. Variant used: ESP32-P4-Module-32MB-U (IPEX antenna), `q-module-variant`.

## Pads

| Pads | Function |
|------|----------|
| 1, 3, 15, 33, 40, 47, 52, 83 | GND |
| 2 | LNA_OUT — C6 antenna pad. On the -U variant it goes to the on-module IPEX (reserved 0 Ω); leave open |
| 4, 5 | C6_U0RXD, C6_U0TXD — flash/debug the ESP32-C6 |
| 6–8, 11–14 | C6_IO15, C6_IO14, C6_IO13, C6_IO7 (MTDO), C6_IO6 (MTCK), C6_IO5 (MTDI), C6_IO4 (MTMS) |
| 9 | C6_IO9 = C6 BOOT (low before power-up for C6 download) |
| 10 | C6_IO8 (10 kΩ pull-up to 3.3 V recommended) |
| 16 | GPIO1 — XTAL_32K_P |
| 17–28 | GPIO2…GPIO13 (touch 0–11) |
| 29–32 | GPIO20…GPIO23 (ADC1) |
| 34–39 | DSI_DATAP1, DSI_DATAN1, DSI_CLKN, DSI_CLKP, DSI_DATAP0, DSI_DATAN0 |
| 41–46 | CSI_DATAN0, CSI_DATAP0, CSI_CLKP, CSI_CLKN, CSI_DATAN1, CSI_DATAP1 (unused here) |
| 48, 49 | USB_DM, USB_DP (USB 2.0 HS, unused here) |
| 50, 51 | GPIO24 (USB1P1_N0), GPIO25 (USB1P1_P0) — full-speed USB / USB Serial-JTAG |
| 53–61 | GPIO26…GPIO34 |
| 62 | GPIO35 — BOOT (low before power-up = download mode) |
| 63 | GPIO36 — BOOT_EN (10 kΩ pull-up to 3.3 V recommended) |
| 64, 65 | GPIO37, GPIO38 (UART0 TX/RX) |
| 66 | ESP_LDO_VO4 — internal LDO out, 1.8 V default, programmable; **sets the voltage domain of GPIO39–48** |
| 67–76 | GPIO39…GPIO48 |
| 77–82 | GPIO49…GPIO54 (ADC2) |
| 84 | VBAT (LP supply, 3.3 V recommended) |
| 85, 86 | ESP_3V3 |
| 87 | ESP_EN (pulled high on the module) |
| 88 | GPIO0 — XTAL_32K_N |

GPIO14–19 are **not** on the pads: they are the internal SDIO link to the C6.

## What the module already contains

P4 + 32 MB PSRAM in package, flash (GD25Q128-class on the V1.1 schematic, 16 MB; the 32 MB SKU differs), ESP32-C6FH8, **MP1605 1.2 V buck for the P4 core**, 40 MHz crystals for P4 and C6, **a 32.768 kHz crystal on GPIO0/GPIO1**, C6 antenna matching with an IPEX option. No 3.3 V regulator, no USB connector or USB-UART, no Ethernet PHY, no boot/reset buttons, no DSI/CSI connectors.

## Pads we do NOT use as GPIO

| GPIO / pad | Reason |
|------------|--------|
| 0, 1 | 32.768 kHz crystal on the module |
| 6, 54 | Module schematic ties GPIO6 to C6_IO2 and GPIO54 to C6_CHIP_PU (C6 handshake/reset) — *(verify, q-c6-tie)* |
| 24, 25 | USB-C (USB Serial/JTAG) on the central board |
| 28–31, 34, 35, 49–52 | RMII to the Ethernet PHY (map below) |
| 35, 36 | BOOT strap + button, BOOT_EN pull-up. 35 is also RMII TXD1 (as on the dev kit) |
| 37, 38 | UART0 console header |
| 41–46 (pads) / 48, 49 (pads) | CSI and USB HS: left open |

Strapping-class pins on the P4 are GPIO34–38 (confirmed in the Espressif datasheet, see below).

## Espressif datasheet cross-check (v0.7, chip rev v3.x, read 2026-12-20)

| Item | Datasheet says | Effect here |
|------|----------------|-------------|
| Strapping pins | GPIO34–38. GPIO35 weak pull-up (1 = SPI boot); download boot needs GPIO35 = 0 and GPIO36 = 1 | BOOT button on 35 + 10 kΩ pull-up on 36 as planned. 34/35 are RMII TXD0/TXD1: keep the PHY outputs high-Z at reset. 37/38 are strap-class too (UART0 header only, nothing driven at reset) |
| Download methods | USB Serial/JTAG, USB 2.0 OTG HS, UART0, SPI slave | USB-C on GPIO24/25 flashes; UART0 header 37/38 is the fallback (`q-usb-programming`) |
| USB Serial/JTAG | Full speed, default pins GPIO24/25 (alternate 26/27), CDC-ACM + JTAG; GPIO25 has an internal pull-up after reset | No external D+ pull-up. 26/27 stay a PDN2 UART pair (alternate USB pins are unused) |
| JTAG pins | GPIO2–5 (GPIO2 IE + weak pull-up after reset, 3/4 IE) | Used here as encoder/button inputs (pull-ups on the central board); debugging goes over USB Serial/JTAG |
| Supply | VDD_LDO / VDD_ANA / VDD_LP 3.0–3.6 V, VDD_BAT 2.5–3.6 V, VDD_IO_x 1.65–3.6 V | Module takes 3.3 V on pads 85/86 + VBAT 84 |
| CHIP_PU | VIL ≤ 0.25 VDD_BAT, VIH ≥ 0.75 VDD_BAT; low ≥ 1 ms; rails stable ≥ 50 µs before it rises; must not float | Reset button + RC on EN, never left floating |
| IO levels at 3.3 V | VIH 0.75 VDD, VIL 0.25 VDD, weak pull-up/down 45 kΩ, IOH 40 mA, IOL 28 mA | 3.3 V satellites need no level shifting; closes `q-p4-input-levels` |
| Domains | GPIO0–15 VDD_LP; 16–23 VDD_IO_0; 24–38 VDD_IO_4; 39–48 VDD_IO_5 (= ESP_LDO_VO4 on the module); 49–54 VDD_IO_6 | Rule below for 39–48 |
| VO4 LDO | Output 0.5–2.7 V / 3.3 V, configurable; domain rated 1.65–3.6 V; power-up level **not stated** | 3.3 V is reachable. Keep outputs-only + pull-down until firmware sets it |
| RMII | Group 1 GPIO28–36, group 2 GPIO40–48, group 3 GPIO49–54; each signal mappable; MDC/MDIO through the GPIO matrix | The dev-kit mapping (28–31, 34, 35, 49–52) is valid; groups 2 and part of 1 stay free |
| SPI2 IO MUX | HOLD 6, CS 7, D (MOSI) 8, CK 9, Q (MISO) 10, WP 11; master up to 80 MHz; CS0–CS5 | NFC bus on 7–11, see below |
| I²C / UART / LEDC | 2 controllers + LP I²C on any GPIO (matrix); 5 UARTs + LP UART; UART0 fixed 37/38; LEDC 8 channels, 4 timers | I²C moved off the SPI2 pins; PWM: 1 fan + 3 noodle channels (4 of 8) |

## Voltage domain of GPIO39–48 (q-vo4-domain)

The P4 supplies the GPIO39–48 pad group from `ESP_LDO_VO4` (pad 66). The datasheet rates the domain 1.65–3.6 V and lists the VO4 LDO output as configurable up to 3.3 V, but gives no power-up default (ESP-IDF's P4 SD-card examples run it at 3.3 V). Rules for this group: **outputs only, with a pull-down at the load, and never a pull-up to 3.3 V**, so nothing is overdriven while the domain is low. Firmware enables LDO4 at 3.3 V early in boot. The AO3400A gates on this group (fan, noodles) stay off through the 10 kΩ pull-downs; firmware must set LDO4 to 3.3 V *before* enabling any PWM, because a 1.8 V gate drive is only partly on (V_GS(th) 0.65–1.45 V).

## Assignment v3 (2026-12-20, supersedes v2)

| Function | GPIO |
|----------|------|
| SPI2 (NFC bus, both PDN ports): CS0 = PDN1 NFC_CS / MOSI / SCK / MISO | 7 / 8 / 9 / 10 |
| PDN2 NFC_CS (SPI2 CS routed through the matrix) | 11 |
| I²C SDA / SCL (shared bus, matrix) | 12 / 13 |
| PDN1 JACK_TX / RX / GPIO1 / GPIO2 | 20 / 21 / 22 / 23 |
| PDN2 JACK_TX / RX / GPIO1 / GPIO2 | 26 / 27 / 32 / 33 |
| ENC_A / ENC_B / ENC_SW | 2 / 3 / 4 |
| BTN1 / BTN2 | 5 / 53 |
| FAN_PWM *(VO4 group, output)* | 39 |
| NOODLE_PWM1 / NOODLE_PWM2 / NOODLE_PWM3 *(VO4 group, outputs; three 12 V noodles on one board)* | 40 / 41 / 42 |
| Display bridge reset-enable / backlight PWM *(VO4 group, reserved)* | 43 / 44 |
| Spare *(VO4 group, outputs only)* | 45, 46, 47, 48 |
| Ethernet RMII | CRS_DV 28, RXD0 29, RXD1 30, MDC 31, TXD0 34, TXD1 35, TX_EN 49, REF_CLK 50, MDIO 52, PHY_RST 51 |
| USB Serial/JTAG | 24 / 25 |
| UART0 console | 37 / 38 |
| BOOT / BOOT_EN | 35 / 36 |
| Not used | 0, 1 (32 kHz crystal), 6, 54 (C6 ties, `q-c6-tie`) |

Notes:
- **SPI:** one shared bus (SCK/MOSI/MISO) with a chip select per port. CS0 and the data pins are the SPI2 IO MUX pins (7–10); the second CS goes through the GPIO matrix. The MFRC522B must release MISO while its CS is high (`q-nfc-spi`); if it does not, give each port its own MISO pin (the PDN cable has none free) or add a buffer at the satellite. Run ≤ 5 MHz with 100 Ω series on SCK/MOSI/CS at the central end.
- **Clean-pin check:** every input (encoder, buttons, jack RX/GPIO, SPI MISO) is on VDD_LP or VDD_IO_0/4 pins, never on 39–48. GPIO2 has a weak pull-up at reset; the encoder/button pull-ups on the central board are 4.7 kΩ (stronger), so nothing changes.
- **Demand:** 5 SPI + 2 I²C + 8 jack + 3 encoder + 2 buttons = 20 clean pins, Ethernet 10, USB 2, boot 2, UART0 2; VO4 group: 1 fan + 3 noodle + 2 display = 6 of 10. Only GPIO39–48 spares (4) remain.
- The Ethernet RMII pins are from the dev kit schematic (`datasheets/ESP32-P4-Module-DEV-KIT-Schematic.pdf`, page 1) and agree with the datasheet's RMII groups.
