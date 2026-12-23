# ESP32-P4-Module — power

- Supply: **3.3 V only** on ESP_3V3 (pads 85, 86) and VBAT (pad 84; Waveshare recommends 3.3 V). The module's datasheet and wiki give **no current, voltage range, decoupling or sequencing**. Waveshare publishes a 2-page schematic only (`datasheets/ESP32-P4-Module-schematic-V1.1.pdf`).
- Planning: **1 A** from V3V3 for the module (P4 + C6 Wi-Fi 6 bursts), placeholder until measured or until the Espressif datasheet current figures are extracted. The central 12→3.3 V buck is a 3 A part.
- On-module: 3.3 V → 1.2 V buck (MP1605GTF, 1 µH) for ESP_VDD_HP; LDO channels inside the P4 (VO1–VO4). `ESP_LDO_VO4` (pad 66) is an output, not an input.
- ESP_EN (pad 87) is pulled high on the module; reset button and RC are on the carrier.
- Place ≥10 µF + 100 nF at pads 84/85/86 on the central board; the P4 data on required decoupling goes to `/datasheet-research`.
- A 3.3 V rail that rises slowly with the 12 V input (buck soft start) is fine; ESP_EN is released by the module's pull-up. Check sequencing against the PHY and USB (`/datasheet-research`).
