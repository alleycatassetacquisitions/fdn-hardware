# LTR-390UV-01 — interfaces

## I²C

- Address 0x53, 7-bit (write 0xA6, read 0xA7). Fixed, with no address pin (`tables/page-11-…0x53….yaml`).
- 100 kHz or 400 kHz (`pages/page-01.md`).
- Address map on this bus: ES8311 0x18, TMP102 0x48, LTR-390UV 0x53. No collision (`design-log/architecture.md`).
- Register reads: write the register address, repeated start, read. Multi-byte data (ALS 0x0D–0x0F, UVS 0x10–0x12) is 20 bits spread over three bytes, LSB first (`pages/page-28.md`). A read that touches 0x07–0x18 locks the data registers until it finishes, so read all three bytes in one burst to get a coherent sample (`pages/page-17.md`).
- Bring-up check: PART_ID (0x06) reads 0xB2 (`tables/page-12-table-1.yaml`).

## Power-up and sequencing

| Item | Value | Source |
|------|-------|--------|
| Power-on state | Standby, all registers at defaults, MAIN_CTRL = 0x00 | `tables/page-12-table-1.yaml` |
| POR flag | MAIN_STATUS (0x07) bit 5 = 1 after power-up, cleared on read | `pages/page-16.md` |
| Standby → active | 5 ms typ, 10 ms max before the first conversion | `pages/page-05.md` §4.3 |
| Supply sequencing | none specified. V3V3 only | — |

## Measurement setup (firmware notes)

| Setting | Register | Value | Source |
|---------|----------|-------|--------|
| ALS mode, active | MAIN_CTRL 0x00 | 0x02 | `pages/page-27.md` |
| UVS mode, active | MAIN_CTRL 0x00 | 0x0A | `pages/page-27.md` |
| Resolution + rate | MEAS_RATE 0x04 | default 0x22 = 18 bit, 100 ms. 20 bit needs 400 ms per conversion | `tables/page-14-table-1.yaml` |
| Gain | GAIN 0x05 | default 0x01 = ×3. 0x04 = ×18 | `tables/page-15-table-2.yaml` |

ALS and UVS cannot run at the same time. Firmware must switch `UVS_Mode`, wait out one conversion, and read the matching channel (`tables/page-13-table-1.yaml`). Writing MAIN_CTRL stops any running measurement and starts a new one.

## Interrupt (deferred)

INT is an open-drain output (`pages/page-04.md`). It is evaluated after each completed conversion for either the ALS or the UVS channel (INT_CFG 0x19, source select bits 5:4). Two modes: threshold with persist count, or variance (`pages/page-26.md`). Power-up default has the interrupt disabled. The interrupt status is cleared by reading MAIN_STATUS (`pages/page-16.md`). The datasheet does not state the INT polarity. An open-drain output normally pulls low when asserted, but that is an inference. TBD: confirm on the bench before wiring INT to a GPIO.
