# TMP102AIDRLR — overview

- **Role in this design:** `cooling` — enclosure ambient temperature for the fan curve. The chip is on a remote board, reached by the 4-pin JST (`J_AMBIENT`: V3V3, GND, SDA, SCL). Not placed on the shield.
- **Package:** SOT-563 (DRL), 6 pins
- **Datasheet:** `datasheets/TMP102AIDRLR.pdf` → `datasheets/extracted/TMP102AIDRLR/`
- **Locked in:** `design-log/ic-selection.md` 2026-11-24

## What it does

A digital temperature sensor with a two-wire (I²C/SMBus) interface. It measures its own die temperature at 12 bits (0.0625 °C steps), converts four times a second by default, and keeps the result in a read-only register. An optional ALERT output pulls low when the temperature crosses programmable limits. The address is chosen by tying ADD0 to GND, V+, SDA or SCL. The datasheet says it measures the PCB it sits on, so for air temperature the package must be thermally isolated from the board.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Supply V+ | 1.4–3.6 V (3.3 V nominal) | `tables/page-04-6-3recommended-operating-conditions…yaml` |
| Abs max supply | 4 V | `tables/page-03-6-1absolute-maximum-ratings…yaml` |
| Abs max input voltage | −0.5 to 3.6 V on all pins | same, note (2) |
| Accuracy | ±0.5 °C typ, ±2 °C max (−25…85 °C); ±1 typ / ±3 max (−40…125 °C) | `tables/page-04-6-5electrical-characteristics…yaml` |
| Resolution | 0.0625 °C (12 bit) | same |
| Conversion | 26–35 ms; default 4 Hz | same, `tables/page-13-…conversion-rate-settings.yaml` |
| Logic levels | VIH ≥ 0.7 × V+, VIL ≤ 0.3 × V+ | page-04 electrical |
| SDA/ALERT VOL | ≤ 0.4 V at 3 mA (V+ > 2 V) | page-04 electrical |
| I²C speed | Fast 0.001–0.4 MHz, high-speed to 2.85 MHz | `tables/page-05-6-6timing-requirements…yaml` |
| Bus timeout | 30–40 ms (SCL held low) | page-04 electrical |
| Time constant on a small board | 0.8 s (oil-bath step, §8.2.3) | `pages/page-21.md` |
| Address (ADD0) | GND = 0x48, V+ = 0x49, SDA = 0x4A, SCL = 0x4B | `tables/page-10-…address-pin-and-slave-addresses.yaml` |

## Where it sits

```text
host GPIO12/13 (I²C, 3.3 V) ── central-board pull-ups + ~100 Ω series ── JST 4P ── cable ── TMP102 (remote)
V3V3 ───────────────────────────────────────────────────────────────────────────── V+ (100 nF)
```

- **Rails in:** V3V3 (from host pins 1/17)
- **Rails out:** none
- **Control signals:** SDA, SCL on the shared host bus. ALERT is not on the 4-pin connector.

## Reference design

- **Figure:** Figure 14, "Typical Connections" (`images/TMP102AIDRLR.pdf-0020-08.png`, page 20).
- **Deviations:**
  - The datasheet shows 5 kΩ pull-ups on SCL, SDA and ALERT and a 0.01 µF supply bypass. We pull up SDA/SCL once on the shield (shared bus) and use 100 nF (project rule). ALERT stays unconnected because the cable has no pin for it.
  - Datasheet §8.2.2 assumes the chip sits next to the heat source. Ours is meant to read air, so the remote board should be thermally isolated from anything warm.

## Open items

- [ ] Whether the host DEV-KIT already pulls up GPIO7/8 and with what value. `q-i2c-pullups`. Not yet in `research/ESP32-P4-Module-DEV-KIT/`.
- [ ] ALERT unused: the datasheet lists a pull-up for ALERT but says nothing about leaving it open when unused. An open-drain output with nothing connected is harmless, but this is an inference, not a datasheet statement.
