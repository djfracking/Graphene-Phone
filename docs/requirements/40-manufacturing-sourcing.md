# 40 - Manufacturing and Sourcing Requirements

This project is open source. The hardware must be buildable by anyone, from
commonly available suppliers, without NDAs or vendor lock-in.

## Requirements

| ID | Pri | Requirement |
|----|-----|-------------|
| MFG-01 | M | Every component on the carrier board SHALL be sourced from at least two independent, publicly listed suppliers (e.g. Digi-Key, Mouser, LCSC) with no NDA required. |
| MFG-02 | M | No vendor-locked or single-source-only parts. Where a part is single-source in practice, a documented alternate SHALL be listed in the BOM. |
| MFG-03 | M | PCB fabrication and assembly SHALL use standard commercial services (e.g. JLCPCB, PCBWay, AllPCB) using standard processes; no proprietary fab-only process is required. |
| MFG-04 | M | All carrier-board parts SHALL be active-lifecycle or have a stated replacement; EOL risk SHALL be reviewed at each board revision. |
| MFG-05 | M | The design SHALL avoid carrier-locked or region-locked SKUs anywhere in the BOM. |
| MFG-06 | M | Full BOM (with manufacturer part numbers and alternates), schematics, layout, and assembly files SHALL be published in this repository under an open license. |
| MFG-07 | M | The trusted compute module is sourced as a retail, factory-unlocked Google Pixel (8/9/10 series) mainboard — the only hardware meeting the GrapheneOS security bar. This is a documented exception to MFG-01: it is a finished consumer device, not a component, and is repurposed, not redesigned. Carrier-locked Pixel SKUs SHALL NOT be used (OEM unlocking disabled). |
| MFG-08 | S | Enclosure and mechanical parts SHOULD be 3D-printable or machinable from stock material with no custom tooling for v1. |
| MFG-09 | S | Soldering and hand-assembly SHALL be feasible with standard hobbyist/prosumer tools for at least the debug-critical sections. |
