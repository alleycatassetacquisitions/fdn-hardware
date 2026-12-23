# LTR-390UV-01 — overview

- **Role in this design:** `uv-sensor-io` — UVA index and ambient light for the cumulative UV-dose counter (firmware). The chip is on a remote satellite board, reached by the 4-pin JST (V3V3, GND, SDA, SCL). Not placed on the shield.
- **Package:** 6-pin ChipLED, 2.00 × 2.00 × 0.70 mm, no thermal pad (`pages/page-02.md`, outline figure `images/LTR-390UV-01.pdf-0002-03.png`)
- **Datasheet:** `datasheets/LTR-390UV-01.pdf` → `datasheets/extracted/LTR-390UV-01/`. Rev 1.1, 6-Apr-2015 (`pages/page-34.md`). The figures carry a "Preliminary" watermark, so treat the dimensions and the I²C timing table as soft.
- **Locked in:** `design-log/ic-selection.md` 2026-12-15 (JLC stock 0; source off-JLC or consign)

## What it does

A light sensor with an I²C interface. Four photodiodes feed ADCs: an ALS channel and its compensation channel, and a UVS channel and its compensation channel (`pages/page-03.md`). One register bit (`UVS_Mode`) picks the pair that runs. **The chip measures ALS or UV, not both at once**, so firmware has to alternate modes to get both (`tables/page-13-table-1.yaml`). Resolution is 13–20 bits and the gain range is ×1 to ×18. An optional open-drain INT pin fires on a threshold or a variance condition for whichever channel is selected. Standby current is about 1 µA, so the design can leave the sensor powered and put it to sleep through the register.

## Key specs

| Spec | Value | Source |
|------|-------|--------|
| Supply VDD | 1.7–3.6 V | `pages/page-05.md` §4.2 |
| Abs max VDD | 4.0 V | `pages/page-05.md` §4.1 |
| Abs max SCL/SDA/INT | −0.5 to 4.0 V | `pages/page-05.md` §4.1 |
| ESD (HBM) | 2000 V | `pages/page-05.md` §4.1 |
| I²C input high / low | VIH ≥ 1.5 V, VIL ≤ 0.4 V (absolute, not a fraction of VDD) | `pages/page-05.md` §4.2 |
| I²C speed | Standard 100 kHz, Fast 400 kHz; "1.8 V logic compatible" | `pages/page-01.md`, `pages/page-08.md` |
| I²C address | 0x53 only (write 0xA6, read 0xA7). No address pin | `tables/page-11-…0x53….yaml` |
| Active current | ALS 110 µA (VDD 2.8 V, gain 3), UVS 100 µA | `pages/page-05.md` §4.3 |
| Standby current | 1 µA typ | `pages/page-05.md` §4.3 |
| Wake time from standby | 5 ms typ, 10 ms max | `pages/page-05.md` §4.3 |
| Operating temperature | −40 to +85 °C | `pages/page-05.md` §4.2 |
| UV sensitivity | 1810 counts/UVI at gain 18, 20-bit (310 nm LED, 70 µW/cm²) | `pages/page-06.md` §4.5 |
| Resolution / conversion time | 20 bit 400 ms … 13 bit 12.5 ms; default 18 bit, 100 ms | `tables/page-14-table-1.yaml` |
| PART_ID (reg 0x06) | default 0xB2 (use as a bus-alive check) | `tables/page-12-table-1.yaml` |
| Moisture / reflow | MSL 3, 7-day floor life, ≤ 2 reflows, 260 °C peak | `pages/page-29.md`, `pages/page-30.md` |

## Where it sits

```text
host GPIO12/13 (I²C, 3.3 V) ── central-board pull-ups + ~100 Ω series ── JST 4P ── cable ── LTR-390UV (remote)
V3V3 ─────────────────────────────────────────────────────────────────────────────── VDD (0.1 µF + 4.7 µF)
```

- **Rails in:** V3V3 (host pins 1/17), 1.7–3.6 V, so 3.3 V is inside the range with 0.3 V of margin to the 3.6 V limit.
- **Rails out:** none
- **Control signals:** SDA, SCL on the shared host bus (with TMP102 at 0x48 and the host codec ES8311 at 0x18). INT is deferred and is not on the connector.

## Reference design

- **Figure:** Section 3 "Application Circuit" (`images/LTR-390UV-01.pdf-0004-03.png`, page 4) and its component table.
- **Deviations:**
  - The figure shows three pull-ups (SDA, SCL, INT). We pull up SDA and SCL once on the shield (shared bus, `design.yaml` uv-sensor-io). INT is not routed, so it gets no pull-up.
  - The figure's decoupling (0.1 µF + 4.7 µF) goes on the remote board next to VDD. Both values are kept because the cable can add noise.
  - The 10 pF noise caps on SCL/SDA/INT are marked "for noisy environment" only. See `passives-required.md`.

## Open items

- [ ] The datasheet says nothing about the window over the sensor. UV-A passes through quartz or a UV-grade window, but common acrylic or polycarbonate cuts it. That is general optics knowledge, not a datasheet statement. Window material and diffuser belong to `q-uv-location`.
- [ ] UVI conversion: the datasheet gives only the sensitivity at gain 18, 20-bit (1810 counts/UVI). The scaling for other gain or resolution settings, and any window-transmission factor, is not in this datasheet. Firmware needs the vendor application note. TBD.
- [ ] Sensor VOL (SDA low level when the sensor drives) is not specified. See `passives-required.md`.
- [ ] Host pull-ups on GPIO12/13 (closed: central board carries them).
