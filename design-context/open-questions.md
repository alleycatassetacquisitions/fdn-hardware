# Open questions

> Generated from the as-built dump. Each item is a *candidate* review task.
> Resolve against datasheets, ERC, and system intent before closing.

## Bom

- [ ] **missing-lcsc-U3** — U3 (ESP32-P4-Module-32MB-U) has no LCSC part number in schematic fields.
  - Source: `brain.kicad_sch:U3`
- [ ] **passive-bom-incomplete** — 135 resistors/capacitors have no LCSC part (brain.kicad_sch: 66, display_controller.kicad_sch: 23, fin_lights.kicad_sch: 6, noodles.kicad_sch: 7, pdn-interface.kicad_sch: 30, temperature_sensor.kicad_sch: 1, uv_sensor.kicad_sch: 2). Fill BOM before PCB.
  - Source: `netlist`

## Connectivity

- [ ] **explicit-nc-pins** — 101 pins are explicitly marked unconnected — verify these are intentional NC, not missing wiring.
  - Source: `netlist`

## Interconnect

- [ ] **interconnect-ic-power-in-—** — [blocker] ic-power-in —: from connector J_12V_OUT not found on the schematic; to connector J_12V_IN not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-pdn-1-—** — [blocker] ic-pdn-1 —: from connector J_PDN1 not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-pdn-2-—** — [blocker] ic-pdn-2 —: from connector J_PDN2 not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-jack-breakout-J_PDN_JACK.1→J_JB_IN.1** — [warning] ic-jack-breakout J_PDN_JACK.1 → J_JB_IN.1: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-jack-breakout-J_PDN_JACK.2→J_JB_IN.2** — [warning] ic-jack-breakout J_PDN_JACK.2 → J_JB_IN.2: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-jack-breakout-J_PDN_JACK.3→J_JB_IN.3** — [warning] ic-jack-breakout J_PDN_JACK.3 → J_JB_IN.3: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-jack-breakout-J_PDN_JACK.4→J_JB_IN.4** — [warning] ic-jack-breakout J_PDN_JACK.4 → J_JB_IN.4: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-jack-breakout-J_PDN_JACK.5→J_JB_IN.5** — [warning] ic-jack-breakout J_PDN_JACK.5 → J_JB_IN.5: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.1→J_DSP_DSI.1** — [warning] ic-dsi J_DSI.1 → J_DSP_DSI.1: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.2→J_DSP_DSI.2** — [warning] ic-dsi J_DSI.2 → J_DSP_DSI.2: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.3→J_DSP_DSI.3** — [warning] ic-dsi J_DSI.3 → J_DSP_DSI.3: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.4→J_DSP_DSI.4** — [warning] ic-dsi J_DSI.4 → J_DSP_DSI.4: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.5→J_DSP_DSI.5** — [warning] ic-dsi J_DSI.5 → J_DSP_DSI.5: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.6→J_DSP_DSI.6** — [warning] ic-dsi J_DSI.6 → J_DSP_DSI.6: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.7→J_DSP_DSI.7** — [warning] ic-dsi J_DSI.7 → J_DSP_DSI.7: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.8→J_DSP_DSI.8** — [warning] ic-dsi J_DSI.8 → J_DSP_DSI.8: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.9→J_DSP_DSI.9** — [warning] ic-dsi J_DSI.9 → J_DSP_DSI.9: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.10→J_DSP_DSI.10** — [warning] ic-dsi J_DSI.10 → J_DSP_DSI.10: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.11→J_DSP_DSI.11** — [warning] ic-dsi J_DSI.11 → J_DSP_DSI.11: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.12→J_DSP_DSI.12** — [warning] ic-dsi J_DSI.12 → J_DSP_DSI.12: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.13→J_DSP_DSI.13** — [warning] ic-dsi J_DSI.13 → J_DSP_DSI.13: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.14→J_DSP_DSI.14** — [warning] ic-dsi J_DSI.14 → J_DSP_DSI.14: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-dsi-J_DSI.15→J_DSP_DSI.15** — [warning] ic-dsi J_DSI.15 → J_DSP_DSI.15: names match but the two ends are not joined at the root sheet
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-screen-—** — [blocker] ic-screen —: from connector J_SCREEN not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-fin-leds-—** — [blocker] ic-fin-leds —: from connector J_FINLED not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-noodles-—** — [blocker] ic-noodles —: from connector J_NOODLES not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-display-power-—** — [blocker] ic-display-power —: from connector J_DISP not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-ambient-—** — [blocker] ic-ambient —: from connector J_AMBIENT not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **interconnect-ic-uv-—** — [blocker] ic-uv —: from connector J_UV not found on the schematic
  - Source: `design.yaml interconnects vs netlist`
- [ ] **cross-board-net-V12V_IN** — Net /central/V12V_IN joins boards central, power-jack without passing through an interconnect connector — a global label or power symbol is probably bridging boards.
  - Source: `netlist`
- [ ] **kikit-global-brain.kicad_sch** — brain.kicad_sch uses 0 global labels and 30 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `brain.kicad_sch`
- [ ] **kikit-global-display_controller.kicad_sch** — display_controller.kicad_sch uses 0 global labels and 11 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `display_controller.kicad_sch`
- [ ] **kikit-global-fin_lights.kicad_sch** — fin_lights.kicad_sch uses 0 global labels and 4 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `fin_lights.kicad_sch`
- [ ] **kikit-global-jack_breakout.kicad_sch** — jack_breakout.kicad_sch uses 0 global labels and 2 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `jack_breakout.kicad_sch`
- [ ] **kikit-global-noodles.kicad_sch** — noodles.kicad_sch uses 0 global labels and 4 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `noodles.kicad_sch`
- [ ] **kikit-global-pdn-interface.kicad_sch** — pdn-interface.kicad_sch uses 0 global labels and 12 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `pdn-interface.kicad_sch`
- [ ] **kikit-global-power.kicad_sch** — power.kicad_sch uses 0 global labels and 1 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `power.kicad_sch`
- [ ] **kikit-global-temperature_sensor.kicad_sch** — temperature_sensor.kicad_sch uses 0 global labels and 4 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `temperature_sensor.kicad_sch`
- [ ] **kikit-global-uv_sensor.kicad_sch** — uv_sensor.kicad_sch uses 0 global labels and 4 power symbols. KiKit multi-board projects should use local labels only so each board keeps its own nets.
  - Source: `uv_sensor.kicad_sch`
- [ ] **components-without-board** — 26 components are not under any board's sheet (Audio1, C55, C56, C57, C58, C59, C61, J_FIN_IN) — check boards[].sheet in design.yaml.
  - Source: `hierarchy`

## Net Naming

- [ ] **auto-net-names** — 109 nets still use KiCad auto-names (Net-(ANT_PDN-Pin_1), Net-(ANT_PDN-Pin_2), Net-(C6-Pad2), Net-(C7-Pad1), Net-(C14-Pad1), Net-(C15-Pad1), Net-(C27-Pad1), Net-(C34-Pad1) (+101 more)). Review before treating netlist as documentation.
  - Source: `netlist`

## Part Selection

- [ ] **placeholder-ANT_PDN** — ANT_PDN (Conn_01x02_Pin) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface.kicad_sch:ANT_PDN`

## System Integration

- [ ] **cross-sheet-interfaces** — 3 signals cross hierarchical sheets (GND, GND_OUT, V12V_IN) — verify pull-ups, levels, and firmware pin map.
  - Source: `hierarchy`

## Process

- [ ] Re-run ERC and resolve errors/warnings
- [ ] Cross-check IC passives against datasheet typical application circuits
- [ ] Promote validated items from `design-rules-draft.yaml` to Konnect only after explicit review
