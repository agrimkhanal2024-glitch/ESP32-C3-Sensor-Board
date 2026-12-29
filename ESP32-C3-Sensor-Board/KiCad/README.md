# KiCad project

Open `esp 32 pcb board.kicad_pro` in KiCad 10 with the standard KiCad symbol and footprint libraries installed. Keep the four schematic files together so KiCad can load the hierarchy.

| Sheet | Circuit |
| --- | --- |
| [1](esp%2032%20pcb%20board.kicad_sch) | USB-C input, battery charger and 3.3 V regulator |
| [2](ESP32-C3-02.kicad_sch) | ESP32-C3, USB-to-UART bridge, flash, SD socket and test points |
| [3](sensors.kicad_sch) | BME280, ambient light sensor and microphone amplifier |
| [4](userinterface.kicad_sch) | BOOT and RESET buttons, GPIO and OLED headers |

## Libraries and 3D view

The project library tables point to [16 custom symbols](Libraries/Symbols/) and [15 footprints](Libraries/ESP32-Project.pretty/) extracted from the schematic and PCB.

The [saved 3D view](../docs/board-3d.webp) shows the assembled layout. For a local 3D view, install the standard KiCad 3D models and copy the tutorial’s [3D models folder](https://github.com/futureshocked/KLP-5e-ESP32-sensor-board/tree/main/KiCad%20project/Libraries/3D%20models) into `KiCad/Libraries/`. The STEP files are optional for schematic and layout editing. The original label uses Brush Script MT, so its appearance may vary if the font is missing.

## Design history

- **August 2026** — Adapted [Peter Dalmaris’s ESP32 sensor board](https://github.com/futureshocked/KLP-5e-ESP32-sensor-board) in KiCad with the component placement, routing, and silkscreen shown in this project.
- **December 29, 2026** — Added local library tables, extracted the custom symbols and footprints, and replaced absolute desktop paths with project-relative 3D model paths. The circuitry and routing are unchanged.

The hardware design follows the original [CERN-OHL-S v2.0 license](../LICENSE). Original design copyright © 2025 Peter Dalmaris.
