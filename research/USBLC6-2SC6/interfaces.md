# USBLC6-2SC6 — interfaces

Short: the part is a passive clamp with no bus of its own. It sits in one USB 2.0 full-speed signal path.

## Signal path

| Property | Value | Source |
|----------|-------|--------|
| Interface | USB 2.0 full speed (12 Mbit/s), P4 USB Serial/JTAG (CDC-ACM + JTAG). HS not used: the module's HS pads 48/49 stay open | `datasheets/extracted/Esp32-p4_datasheet_en/pages/page-68.md`; `research/ESP32-P4-Module/pins.md` |
| Host pins | GPIO25 = D+ (pad 51), GPIO24 = D− (pad 50), default USB Serial/JTAG pins | `research/ESP32-P4-Module/pins.md` |
| Device role | Self-powered UFP/sink, data only. Rd 5.1 kΩ on CC1 and CC2 | `design.yaml` `central.mcu-support` |
| Added load per line | 2.5 pF typ / 3.5 pF max to GND; 1.2 / 1.7 pF line to line | `tables/page-02-table-2-…yaml` |
| Pair routing | 90 Ω differential where possible, flow-through the USBLC6 pads, ESD part next to the receptacle | `pins.md` |

## Power sequencing

None for the USBLC6. Under option A pin 5 follows V3V3, which is up whenever the P4 runs. While V3V3 is down, the data lines are idle (no device pull-up), so the clamp's bias is irrelevant.

## Firmware notes

- Console and flashing over USB Serial/JTAG (ROM download with GPIO35 low at reset, `q-usb-programming`). Never burn `DIS_USB_SERIAL_JTAG` / `DIS_USB_JTAG` eFuses (PDN `constraints.md` rule, same family behavior).
- The P4 enables its D+ pull-up without sensing VBUS. That is fine with option A. With option B it causes the back-feed described in `pins.md`.
