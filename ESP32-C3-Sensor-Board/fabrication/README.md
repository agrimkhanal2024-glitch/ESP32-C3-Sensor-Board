# Fabrication files

**Draft exports from September 9, 2026.** The [Gerber folder](gerbers/) contains the four copper layers, mask, paste, silkscreen, outline, and Gerber job file. The [drill folder](drill/) contains separate plated and non-plated hole files.

## Open design checks

KiCad 10.0.8 reported the following issues with the saved project rules after refilling the copper zones.

| Check | Location | Finding |
| --- | --- | --- |
| Via diameter | VBUS and J1 CC1 | One 0.45 mm via and two 0.30 mm vias are below the 0.50 mm project minimum. |
| Thermal relief | USB-C connector J1, pads G1 and G2 | Each ground pad connects to the inner ground plane through one spoke. The project requires two. |
| Electrical rules | Charger U1, pins 1 and 20 | KiCad flags both OUT pins because they share a net with the power output flag `#FLG05`. |

KiCad also flagged pin types at U6, J3, and U8, silkscreen spacing near the charging indicator, R9, and PWR, and a 2.5 mm mounting hole that appears only on the PCB.

The saved rules skip some checks, including copper clearance, annular width, and drill size. Review the settings against the fabricator’s limits, resolve the open issues, and rerun ERC and DRC before generating new outputs.

[Back to the project](../README.md)
