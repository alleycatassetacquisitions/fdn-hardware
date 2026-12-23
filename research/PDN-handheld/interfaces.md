# PDN handheld — the side of the link the kiosk mates with

Not a part in this project: a reference note, like `research/ESP32-P4-Module-DEV-KIT/`. The handheld is designed in two separate KiCad projects:

- `~/Development/alleycat/hardware/pdn-core-hardware` (power + ESP32-S3-WROOM-1)
- `~/Development/alleycat/hardware/pdn-interface-hardware` (OLED, LEDs, buttons, **link jacks**, motor)

Both projects point at a third repo, `pdn-kit-research`, for system rules (expansion API, stack height). It is not on this machine under `alleycat/hardware/`, so nothing below comes from it.

Source of every fact below: each project's `design-context/as-built.yaml` (dumped 2026-12-06, an observation of the drawn schematic, not a requirement) and `constraints.md`. Re-check against the live PDN schematics before locking the kiosk side.

## Link jacks on the handheld

The handheld carries **two** jacks, J1 and J2, both `Connector_Audio:AudioJack5`, a **5-pole 3.5 mm** jack (T, R1, R2, R3, S). Footprint and LCSC are not chosen yet on the PDN side.

| Pole | J1 net | ESP32-S3 pin (core board) | J2 net | ESP32-S3 pin |
|------|--------|---------------------------|--------|--------------|
| T | `J1T` | IO43 = **U0TXD** | `J2T` | IO39 |
| R1 | `J1R1` | IO44 = **U0RXD** | `J2R1` | IO40 |
| R2 | `J1R2` | IO47 | `J2R2` | IO41 |
| R3 | `J1R3` | IO48 | `J2R3` | IO42 |
| S | GND (shared with decoupling and the motor driver Q2 emitter) | — | GND | — |

- Each pole has a **470 Ω series resistor** (R37–R44) and an **SRV05-4-P-T7** ESD array (TV2, TV3, C85364) on the handheld.
- **J1 is the link:** UART0, about 2 Mbaud or less (pdn-interface-hardware constraints, decision 2026-12-02). The handheld keeps UART0 quiet at boot (eFuse `UART_PRINT_CONTROL`, ESP-IDF console on USB Serial/JTAG).
- J2's role is not stated in the PDN constraints.

## Kiosk side — decided 2026-12-19

The kiosk uses a **5-pole jack** too (on jack-breakout) carrying **TX, RX, GND and 2 GPIO**, joined by a straight-through 5-pole cable:

| Pole | Handheld | Kiosk net |
|------|----------|-----------|
| T | U0TXD | JACK_RX |
| R1 | U0RXD | JACK_TX |
| R2 | GPIO (IO47 on J1) | JACK_GPIO1 |
| R3 | GPIO (IO48 on J1) | JACK_GPIO2 |
| S | GND | GND |

GPIO roles and which handheld jack docks are open (`q-link-protocol`). SRV05-4-P-T7 covers the four signal poles at the kiosk end as it does on the handheld.

## Background (as found 2026-12-18)

- fdn-v2-hardware assumed a **4-pole TRRS** with TX, RX, GND and a spare pole used as `JACK_DETECT` (active-low, handheld grounds it). The handheld as drawn has **5 poles and no pole tied to GND except S**, and R2/R3 are GPIOs, not a ground strap. The detect scheme has to be re-agreed with the PDN design: e.g. the handheld drives R2 low as "present", or the kiosk senses S/GND continuity.
- Signal direction at the kiosk: kiosk TX → handheld R1 (U0RXD); handheld T (U0TXD) → kiosk RX.
- Both ends already have series R on the handheld side; the kiosk still needs ESD where its cable is exposed. Reusing SRV05-4-P-T7 keeps parts standard.
- Which of J1/J2 docks into the kiosk, and whether the kiosk uses a 5-pole plug on a cable or a 5-pole jack plus a male-male cable, decides the jack-breakout board's part (`q-board-split`).

## PDN parts useful here

See `design-log/ic-selection.md` → "Shared parts with PDN".
