# System map (as-built)

> **Status: observation only.** This file is generated from the schematic on disk.
> It describes what is drawn, not what *should* be. See `open-questions.md` before
> treating any detail as a requirement.

- **Root schematic:** `/Users/carbs/Development/alleycat/hardware/fdn-core-hardware/fdn-core-hardware.kicad_sch`
- **Generated:** 2026-12-22 10:11 UTC
- **Components:** 208
- **Nets:** 342

## Boards

| Board | Components | Major ICs |
|-------|------------|-----------|
| central | 89 | J1, J6, J_DSI, J_ETH, J_UART, J_USB, SW_BOOT, SW_EN, U1, U2, U3, U4, U_ESD, U_PHY, Y1 |
| power-jack | 2 | J2, J_12_OUT |
| pdn-interface | 42 | J_PDN_HOST, J_PDN_JACK, U5, U6, Y_PDN_NFC |
| jack-breakout | 0 | — |
| fin-leds | 0 | — |
| noodles | 14 | J_NOD_IN, J_NOODLE1, J_NOODLE2, J_NOODLE3 |
| uv-sensor | 0 | — |
| ambient-temp | 3 | J_AMB_IN, U_AMB_TEMP |
| display-board | 32 | J_DSP_CTRL, J_DSP_DSI, J_DSP_PWR, SW1, SW2, SW3, U11, U9 |
| (unassigned) | 26 | Audio1, C55, C56, C57, C58, C59, C61, J_FIN_IN, J_JB_IN, J_UV_IN, LED10, LED11, LED12, LED13, LED14, LED15, LED5, LED6, LED7, LED8 |

See `interconnects.md` for the cross-board pin check.

## Hierarchy

- **fan_control** (`fan_control.kicad_sch`) — pins: —
- **display-board** (`display_controller.kicad_sch`) — pins: —
- **jack_breakout** (`jack_breakout.kicad_sch`) — pins: —
- **pdn-interface** (`pdn-interface.kicad_sch`) — pins: V5V, V3V3, NFC_CS, GND, JACK_TX, JACK_RX, JACK_GPIO1, JACK_GPIO2, SPI_SCK, SPI_MOSI, SPI_MISO, I2C_SDA, I2C_SCL, GND_OUT, JACK_GPIO2_OUT, GND_OUT, JACK_TX_OUT, JACK_RX_OUT, JACK_GPIO1_OUT
- **noodles** (`noodles.kicad_sch`) — pins: —
- **central** (`brain.kicad_sch`) — pins: GND, V12V_IN
- **ambient-temp** (`temperature_sensor.kicad_sch`) — pins: —
- **fin_leds** (`fin_lights.kicad_sch`) — pins: —
- **power-jack** (`power.kicad_sch`) — pins: GND, V12V_IN
- **uv_sensor** (`uv_sensor.kicad_sch`) — pins: —

## Major ICs

| Ref | Part | LCSC | Board | Sheet |
|-----|------|------|-------|-------|
| Audio1 | PJ-603-6A | C145809 | — | /jack_breakout/ |
| J1 | B2P-VH | C160315 | central | /central/ |
| J2 | DC-005-5A-2.0 | C381116 | power-jack | /power-jack/ |
| J6 | PZ254V-11-04P_C2691448 | C2691448 | central | /central/ |
| J_12_OUT | B2P-VH | C160315 | power-jack | /power-jack/ |
| J_AMB_IN | S4B-PH-K-S- | C157926 | ambient-temp | /ambient-temp/ |
| J_DSI | AFA07-S15FCC-00 | C262349 | central | /central/ |
| J_DSP_CTRL | S7B-PH-K-S- | C157917 | display-board | /display-board/ |
| J_DSP_DSI | AFA07-S15FCC-00 | C262349 | display-board | /display-board/ |
| J_DSP_PWR | S4B-PH-K-S- | C157926 | display-board | /display-board/ |
| J_ETH | HR911105A_C12074 | C12074 | central | /central/ |
| J_FIN_IN | 6B-PH-K-S- | C157920 | — | /fin_leds/ |
| J_JB_IN | S5B-PH-K-S- | C157923 | — | /jack_breakout/ |
| J_NOD_IN | B7B-XH-A | C144398 | noodles | /noodles/ |
| J_NOODLE1 | B2B-XH-A | C158012 | noodles | /noodles/ |
| J_NOODLE2 | B2B-XH-A | C158012 | noodles | /noodles/ |
| J_NOODLE3 | B2B-XH-A | C158012 | noodles | /noodles/ |
| J_PDN_HOST | S14B-PH-K-S- | C157938 | pdn-interface | /pdn-interface/ |
| J_PDN_JACK | S5B-PH-K-S- | C157923 | pdn-interface | /pdn-interface/ |
| J_UART | PZ254V-11-03P_C2937625 | C2937625 | central | /central/ |
| J_USB | TYPEC-304-ACP16 | C2982555 | central | /central/ |
| J_UV_IN | S4B-PH-K-S- | C157926 | — | /uv_sensor/ |
| SW1 | EC11J1525402 | C209762 | display-board | /display-board/ |
| SW2 | TS-1102S-C-M-B | C381050 | display-board | /display-board/ |
| SW3 | TS-1102S-C-M-B | C381050 | display-board | /display-board/ |
| SW_BOOT | TS-1187A-B-A-B | C318884 | central | /central/ |
| SW_EN | TS-1187A-B-A-B | C318884 | central | /central/ |
| TV1 | SRV05-4-P-T7 | C85364 | — | /jack_breakout/ |
| U1 | TPS62933DRLR | C3200405 | central | /central/ |
| U11 | AP2112K-1.8TRG1 | C176944 | display-board | /display-board/ |
| U2 | TPS62933DRLR | C3200405 | central | /central/ |
| U3 | ESP32-P4-Module-32MB-U | — | central | /central/ |
| U4 | J_NOODLES | C144398 | central | /central/ |
| U5 | MFRC522B | C41361613 | pdn-interface | /pdn-interface/ |
| U6 | IS31FL3236A-QFLS2-TR | C246443 | pdn-interface | /pdn-interface/ |
| U7 | LTR-390UV-01 | C492374 | — | /uv_sensor/ |
| U8 | IS31FL3236A-QFLS2-TR | C246443 | — | /fin_leds/ |
| U9 | SN65DSI83ZXHR | C2871688 | display-board | /display-board/ |
| U_AMB_TEMP | TMP102AIDRLR | C99269 | ambient-temp | /ambient-temp/ |
| U_ESD | SBLC6-2SC6_C2827654 | C2827654 | central | /central/ |
| U_PHY | IP101GRI | C703537 | central | /central/ |
| Y1 | 7U25000E20UCG | C251615 | central | /central/ |
| Y_PDN_NFC | 7U27120E10UCG | C251622 | pdn-interface | /pdn-interface/ |

## Cross-sheet signals

- **GND** → pdn-interface, central, power-jack
- **GND_OUT** → pdn-interface, pdn-interface
- **V12V_IN** → central, power-jack

## ESP32 GPIO map (from netlist)

| GPIO | Net | Pin |
|------|-----|-----|
| C6_U0RXD_4 | `/central/C6_U0RXD` | 4 |
| C6_U0TXD_5 | `/central/C6_U0TXD` | 5 |
| CSI_CLKN_44 | `unconnected-(U3-CSI_CLKN-Pad44)` | 44 |
| CSI_CLKP_43 | `unconnected-(U3-CSI_CLKP-Pad43)` | 43 |
| CSI_DATAN0_41 | `unconnected-(U3-CSI_DATAN0-Pad41)` | 41 |
| CSI_DATAN1_45 | `unconnected-(U3-CSI_DATAN1-Pad45)` | 45 |
| CSI_DATAP0_42 | `unconnected-(U3-CSI_DATAP0-Pad42)` | 42 |
| CSI_DATAP1_46 | `unconnected-(U3-CSI_DATAP1-Pad46)` | 46 |
| DSI_CLKN_36 | `/central/DSI_CLK_N` | 36 |
| DSI_CLKP_37 | `/central/DSI_CLK_P` | 37 |
| DSI_DATAN0_39 | `/central/DSI_D0_N` | 39 |
| DSI_DATAN1_35 | `/central/DSI_D1_N` | 35 |
| DSI_DATAP0_38 | `/central/DSI_D0_P` | 38 |
| DSI_DATAP1_34 | `/central/DSI_D1_P` | 34 |
| ESP_3V3_85 | `/central/V3V3` | 85 |
| ESP_3V3_86 | `/central/V3V3` | 86 |
| ESP_EN_87 | `/central/ESP_EN` | 87 |
| ESP_LDO_VO4_66 | `unconnected-(U3-ESP_LDO_VO4-Pad66)` | 66 |
| GND_1 | `/central/GND` | 1 |
| GND_15 | `/central/GND` | 15 |
| GND_3 | `/central/GND` | 3 |
| GND_33 | `/central/GND` | 33 |
| GND_40 | `/central/GND` | 40 |
| GND_47 | `/central/GND` | 47 |
| GND_52 | `/central/GND` | 52 |
| GND_83 | `/central/GND` | 83 |
| IO0 | `unconnected-(U3-GPIO0-Pad88)` | 88 |
| IO1 | `unconnected-(U3-GPIO1-Pad16)` | 16 |
| IO10 | `/central/SPI_MISO` | 25 |
| IO11 | `unconnected-(U3-GPIO11-Pad26)` | 26 |
| IO12 | `/central/I2C_SDA` | 27 |
| IO13 | `/central/I2C_SCL` | 28 |
| IO13 | `unconnected-(U3-C6_IO13-Pad8)` | 8 |
| IO14 | `/central/PDN1_NFC_CS` | 7 |
| IO15 | `unconnected-(U3-C6_IO15-Pad6)` | 6 |
| IO2 | `/central/ENC_A` | 17 |
| IO20 | `/central/PDN1_JACK_TX` | 29 |
| IO21 | `/central/PDN1_JACK_RX` | 30 |
| IO22 | `/central/PDN1_JACK_GPIO1` | 31 |
| IO23 | `/central/PDN1_JACK_GPIO2` | 32 |
| IO24 | `/central/USB_DN` | 50 |
| IO25 | `/central/USB_DP` | 51 |
| IO26 | `/central/PDN2_JACK_TX` | 53 |
| IO27 | `/central/PDN2_JACK_RX` | 54 |
| IO28 | `/central/RMII_CRS_DV` | 55 |
| IO29 | `/central/RMII_RXD0` | 56 |
| IO3 | `/central/ENC_B` | 18 |
| IO30 | `/central/RMII_RXD1` | 57 |
| IO31 | `/central/ETH_MDC` | 58 |
| IO32 | `/central/PDN2_JACK_GPIO1` | 59 |
| IO33 | `/central/PDN2_JACK_GPIO2` | 60 |
| IO34 | `/central/RMII_TXD0` | 61 |
| IO35 | `/central/BOOT_TXD1` | 62 |
| IO36 | `/central/BOOT_EN` | 63 |
| IO37 | `/central/UART0_TX` | 64 |
| IO38 | `/central/UART0_RX` | 65 |
| IO39 | `/central/FAN_PWM` | 67 |
| IO4 | `/central/ENC_SW` | 19 |
| IO4 | `unconnected-(U3-C6_IO4-Pad14)` | 14 |
| IO40 | `/central/NOODLE_PWM1` | 68 |
| IO41 | `/central/NOODLE_PWM2` | 69 |
| IO42 | `/central/NOODLE_PWM3` | 70 |
| IO43 | `/central/DSI83_RST` | 71 |
| IO44 | `/central/BL_PWM` | 72 |
| IO45 | `unconnected-(U3-GPIO45-Pad73)` | 73 |
| IO46 | `unconnected-(U3-GPIO46-Pad74)` | 74 |
| IO47 | `unconnected-(U3-GPIO47-Pad75)` | 75 |
| IO48 | `unconnected-(U3-GPIO48-Pad76)` | 76 |
| IO49 | `/central/RMII_TX_EN` | 77 |
| IO5 | `/central/BTN1` | 20 |
| IO5 | `unconnected-(U3-C6_IO5-Pad13)` | 13 |
| IO50 | `/central/RMII_REF_CLK` | 78 |
| IO51 | `/central/ETH_PHY_RST` | 79 |
| IO52 | `/central/ETH_MDIO` | 80 |
| IO53 | `/central/BTN2` | 81 |
| IO54 | `unconnected-(U3-GPIO54-Pad82)` | 82 |
| IO6 | `unconnected-(U3-C6_IO6-Pad12)` | 12 |
| IO6 | `unconnected-(U3-GPIO6-Pad21)` | 21 |
| IO7 | `/central/PDN2_NFC_CS` | 11 |
| IO7 | `unconnected-(U3-GPIO7-Pad22)` | 22 |
| IO8 | `/central/C6_IO8` | 10 |
| IO8 | `/central/SPI_MOSI` | 23 |
| IO9 | `/central/C6_IO9` | 9 |
| IO9 | `/central/SPI_SCK` | 24 |
| LNA_OUT_2 | `unconnected-(U3-LNA_OUT-Pad2)` | 2 |
| USB_DM_48 | `unconnected-(U3-USB_DM-Pad48)` | 48 |
| USB_DP_49 | `unconnected-(U3-USB_DP-Pad49)` | 49 |
| VBAT_84 | `/central/V3V3` | 84 |

## Power rails (selected)

- **/ambient-temp/GND** (4 nodes) — ICs: U_AMB_TEMP.GND_2, U_AMB_TEMP.ADD0_4
- **/central/GND** (87 nodes) — ICs: U1.GND_4, U2.GND_4, U3.GND_1, U3.GND_15, U3.GND_3, U3.GND_33, U3.GND_40, U3.GND_47, U3.GND_52, U3.GND_83, U4.3_3, U4.4_4
- **/display-board/GND** (54 nodes) — ICs: U11.GND_2, U9.ADDR_A1, U9.GND_A2, U9.GND_A8, U9.GND_B9, U9.GND_D5, U9.GND_E4, U9.GND_F4, U9.GND_F5, U9.GND_H9
- **/fin_leds/GND** (10 nodes) — ICs: U8.GND_17, U8.GND_39, U8.EPAD_45
- **/jack_breakout/GND** (4 nodes) — ICs: —
- **/noodles/GND** (9 nodes) — ICs: —
- **/pdn-interface/GND** (33 nodes) — ICs: U5.TVSS_10, U5.TVSS_14, U5.AVSS_18, U5.EP_33, U5.DVSS_4, U5.PVSS_5, U5.SIGIN_7, U6.GND_17, U6.GND_39, U6.EPAD_45
- **/uv_sensor/GND** (4 nodes) — ICs: U7.GND_3

## Placeholders / generics

1 components still use generic or non-LCSC symbols (connectors, switches, passives without C-numbers, etc.).

## Open questions

See `open-questions.md` (47 items, including process reminders).
