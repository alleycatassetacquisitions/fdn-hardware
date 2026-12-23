# USBLC6-2SC6 — pins

Source: functional diagram, `datasheets/extracted/USBLC6-2SC6/pages/page-01.md` (top view: `I/O1 1 6 I/O1`, `GND 2 5 VBUS`, `I/O2 3 4 I/O2`). The ST datasheet has no pin-function table; the PSpice model (`pages/page-10.md` Fig. 15) shows the internal structure. Connector pins come from `datasheets/extracted/TYPEC-304-ACP16/images/TYPEC-304-ACP16.pdf-0001-00.png` (pin define table). Six pins, so every pin gets a row.

## Pin table

| Pin | Name | Type | Function | External parts (by role) | Strapping / config |
|-----|------|------|----------|--------------------------|--------------------|
| 1 | I/O1 | passive | D+ line, module side | trace to module pad 51 (GPIO25, D+). No series R | Same node as pin 6 |
| 2 | GND | ground | Common of the low-side diodes and the Zener | short, direct via to the GND plane | **Must connect.** Without it there is no clamp at all |
| 3 | I/O2 | passive | D− line, module side | trace to module pad 50 (GPIO24, D−). No series R | Same node as pin 4 |
| 4 | I/O2 | passive | D− line, connector side | receptacle A7 + B7 (D−) | Same node as pin 3 |
| 5 | VBUS | power in | Cathode of the high-side diodes and the 6 V Zener: the positive clamp rail | **V3V3 + 100 nF to GND at the pin** (recommended; see below) | **Must not float** (see below) |
| 6 | I/O1 | passive | D+ line, connector side | receptacle A6 + B6 (D+) | Same node as pin 1 |

Types: `passive`, `ground`, `power in`.

## Groups

### Data lines (pins 1/6 and 3/4)

- **Pairing:** 1↔6 is one line (I/O1) and 3↔4 is the other (I/O2). Inside the package, each pair is a single node with ~750 pH / 110 mΩ of lead on each side (Fig. 15, `tables/page-11-table-1.yaml`). The device does not filter or isolate in/out. The pads are there so the trace can run **through** the clamp.
- **Assignment used here (same as the PDN core D1):** D+ on I/O1, D− on I/O2. Connector side on pins 6 and 4, module side on pins 1 and 3. PDN as-built (`pdn-core-hardware/design-context/as-built.yaml`, cross-checked against the D1 instance in `pdn-core-hardware.kicad_sch`): pin 6 and 4 on nets `/USB D+` and `/USB D-` with the USB-C A6/B6 and A7/B7, pins 1 and 3 on `/D+` and `/D-` straight to the ESP32-S3 (U6 pins 14/13). No series parts on either side.
- **Flow-through:** on SOT23-6 pins 1 and 6 sit across from each other, as do 3 and 4. The D+ trace enters pin 6 and leaves pin 1 (the same for D− from pin 4 to pin 3), passing under the body. Do not tee a stub from the line to one pad. Fig. 6 ("optimized layout", `pages/page-06.md`) and Fig. 17 (`pages/page-11.md`) show this. Keep the pair as a 90 Ω differential pair as far as a 2-layer board allows. At 12 Mbit/s full speed the 3.5 pF max per line (`tables/page-02-table-2-…yaml`) has no effect on signal integrity.
- **Which side is the connector?** Electrically either way works because the pin pairs are one node. Use the PDN orientation so both products read the same.
- **Placement** (for `/pcb-layout`): as close as possible to the receptacle, "the disturbance source (generally the connector)" (`pages/page-06.md` note). Every mm of trace from connector to I/O pin and from GND pin to plane adds L·di/dt. The datasheet example is 6 nH, about 144 V extra per leg at 24 A/ns (`pages/page-04.md` §2.2).

### GND (pin 2)

The only ground. The datasheet wants the GND pin to plane path as short as possible (§2.3). One or two vias right at the pad. The receptacle's four GND pins and shell go to the same plane.

### VBUS pin 5: the decision

**What the datasheet says.** Pin 5 is the common cathode of both high-side diodes and of the 6 V (min) Zener to GND (Fig. 15; `VBR … between VBUS and GND`, `tables/page-02-table-2-…yaml`). The text treats it as connected to a supply. §2.2 assumes "connections from the pin VBUS to VCC". §2.3 asks for a short track "from VCC to VBUS pin". The clamp example uses VBUS = +5 V (`pages/page-04.md`). The ESD test board (Fig. 7) puts +5 V on pin 5, and the layout figure shows **CBUS = 100 nF** on it (Fig. 17, `pages/page-11.md`). The extracted datasheet has **no explicit statement** about leaving pin 5 open. The points below about a floating pin 5 come from the circuit, not from ST text.

**Why it must not float (circuit reasoning).**
- A positive strike on D+/D− lands on the pin 5 node through a high-side diode. With pin 5 tied to a rail plus 100 nF, the charge goes into a low-impedance node and the Zener only has to handle the rest. With pin 5 open, the only things holding that node down are the Zener and its ~40 pF (`tables/page-11-table-1.yaml`). The clamp then follows the Zener's dynamic resistance alone, and the datasheet's 12 V / 17 V VCL numbers (measured with +5 V on pin 5) no longer apply.
- Biasing pin 5 above the signal keeps the high-side diodes reverse-biased, which gives the low capacitance quoted at VR = 1.65 V. An open pin 5 sits wherever the data lines last charged it.

**The three options.**

| Option | Pin 5 to | For | Against |
|--------|----------|-----|---------|
| A (**recommended**) | **V3V3**, 100 nF at the pin | The datasheet's "VCC" wording. Rail is always present when the P4 runs. D+/D− (≤ 3.6 V FS high) never forward-bias the high-side diodes, so nothing back-feeds the connector. The 6 V Zener never conducts on 3.3 V. Strike energy goes into the large V3V3 bulk | Positive strike charge goes into V3V3, the P4's supply. That is the same as on any rail-to-rail clamp and the 100 nF at the pin absorbs it locally. Bias of 3.3 V instead of 5 V: high-side capacitance slightly above the 5 V characterization, irrelevant at 12 Mbit/s |
| B | Connector VBUS (isolated net `USB_VBUS`), 100 nF at the pin | ST Fig. 13. The PDN does this. It also clamps the connector's VBUS contacts ("Protects VBUS", `pages/page-01.md`) | **Back-feed.** This board is self-powered. When no host is attached, `USB_VBUS` is dead, and the P4's internal D+ pull-up on GPIO25 (on by default, `research/ESP32-P4-Module/pins.md`) charges `USB_VBUS` through the I/O1 high-side diode to about 3 V. A Type-C source waits for VBUS to read vSafe0V before turning VBUS on, so a C-to-C host may refuse to attach. Bleeding it below 0.8 V against a ~1.5 kΩ pull-up would take a resistor under about 600 Ω, which then wastes about 8 mA from the host's 5 V |
| C | Open | No parts | Clamp undefined (see above). ST never shows it. Rejected |

**How the references did it.**
- **PDN core** (`pdn-core-hardware`, read-only): D1 pin 5 is on net `VBUS` with the receptacle A4B9/B4A9, the charger input (U1 VAC/VBUS), PRTR5V0U2X D3 pin 4, C1 1 µF and C22 100 nF, plus TP5 (`design-context/as-built.yaml`, net code 56). The PDN is a USB-powered, charging device, so connector VBUS is a loaded power net there. That case differs from ours.
- **ESP32-P4-Module-DEV-KIT** (`datasheets/extracted/ESP32-P4-Module-DEV-KIT-Schematic/pages/page-01.md`): its USB1.1 Type-C (H2) on GPIO24/25 has 5.1 kΩ CC pull-downs (R2, R5) and an LTVS16H5.0ET5G TVS on VBUS, and VBUS powers the board through an AO3401 ideal-diode OR (`research/ESP32-P4-Module-DEV-KIT/power.md`). The extracted text shows no USBLC6 and no data-line ESD array or series resistor on the H2 D+/D− path. That was not verified against a render, so treat it as a lead only.

**Decision (user, 2026-12-20):** Option A, pin 5 on V3V3 (`q-usblc6-vbus` closed). If the user picks B for PDN sameness, the back-feed has to be addressed first. Either fit a VBUS-sense that holds off the P4's USB PHY when `USB_VBUS` is absent (USB 2.0 self-powered rule), or accept that some C-to-C hosts may not attach.

### Connector pins that belong to this circuit (TYPEC-304-ACP16)

Not USBLC6 pins, but this block only works if they are right.

| Connector pin | Signal | Connect to | Must not float? |
|---------------|--------|-----------|-----------------|
| A6, B6 | D+ | tie together → USBLC6 pin 6 | — |
| A7, B7 | D− | tie together → USBLC6 pin 4 | — |
| A5 | CC1 | **own 5.1 kΩ to GND** | **yes** |
| B5 | CC2 | **own 5.1 kΩ to GND** (separate resistor, never shared with CC1) | **yes** |
| A4, A9, B4, B9 | VBUS | tie together → `USB_VBUS`, no rail. Under option A: one 1 µF-class cap to GND (non-critical, see passives) | — |
| A8, B8 | SBU1, SBU2 | no connect (as the PDN) | — |
| A1, A12, B1, B12, shell | GND | GND plane | — |

**CC pull-downs (Rd = 5.1 kΩ) are critical.** They identify this port as a sink/UFP (device). A Type-C host (DFP) only reports attach and turns on VBUS and the port after it sees Rd on one CC line. Without them, a C-to-C cable from a laptop gives no connection at all. A-to-C cables carry their own 56 kΩ Rp and would hide the fault on the bench. The PDN uses 5.1 kΩ (R1, R2) and the dev kit uses 5.1 kΩ (R2, R5).

## Application circuit decoded

ST Fig. 13 (`pages/page-09.md`) and Fig. 17 (`pages/page-11.md`) against this design:

| Component in figure | Pin | Why | Here |
|---------------------|-----|-----|------|
| USB connector D+ / D− | 6 / 4 (Fig. 17 "D+in / D−in") | Strike enters at the connector side | Receptacle A6+B6 / A7+B7 |
| Transceiver D+ / D− | 1 / 3 (Fig. 17 "D+out / D−out") | Protected side | Module pads 51 / 50 (GPIO25 / GPIO24) |
| VBUS to the connector VBUS | 5 | Positive clamp rail, biased by the bus | **V3V3** instead (option A) |
| CBUS = 100 nF | 5 to GND | Low-impedance clamp rail at the pin | Kept: 100 nF at pin 5 |
| GND | 2 | Clamp return | GND plane, short |
| RS series resistors | — | Discrete transceiver termination | Not fitted: P4 PHY is internally terminated |
| RPU 1.5 kΩ pull-up via SW1/SW2 | — | Speed identification | Not fitted: P4 has an internal D+ pull-up |
| RPD | — | Host-side pull-downs | Not on a device |

## Path to the next IC

- **To the module:** `USB_DP` (pin 1) → module pad 51, GPIO25. `USB_DM` (pin 3) → pad 50, GPIO24. These are the default USB Serial/JTAG pins. ROM download over them is confirmed for the P4 (`design.yaml` `q-usb-programming`; `research/ESP32-P4-Module/pins.md`). Do not swap them: the P4 allows the D+/D− function to be swapped in software for the OTG FS PHY (`datasheets/extracted/Esp32-p4_datasheet_en/pages/page-68.md`), but ROM download expects the default assignment.
- **To the connector:** `USB_CONN_DP` / `USB_CONN_DM` to the receptacle. No cable, no board-to-board hop. The port sits on `central` at the enclosure edge.
- **Rail:** pin 5 from V3V3 (option A). The 100 nF goes right at pin 5, not at the module.

## Do not

- Join the receptacle VBUS to V3V3, V5V or any other rail (`design.yaml`, "no VBUS onto any rail"). Under option A, pin 5 goes to V3V3 and the receptacle VBUS stays on its own net. They are two different nets.
- Share one 5.1 kΩ between CC1 and CC2.
- Assign LCSC numbers here (`/component-select`).
