# ESP32-C3 Sensor Board

In August 2026, I followed [Peter Dalmaris’s tutorial](https://youtu.be/LO9AO0XTX3M) to lay out this four-layer PCB in KiCad. The board combines an ESP32-C3 module with sensors for temperature, humidity, pressure, light, and sound.

![KiCad 3D view of the ESP32-C3 sensor board](docs/board-3d.webp)

[View schematic](docs/schematic.pdf) · [Explore the four copper layers](docs/copper-layers.svg) · [Bill of materials](docs/bom.csv)

## Board design

- **Sensors** — A BME280 shares the I²C bus with the OLED header. The TEMT6000 light sensor connects to GPIO1 and the MAX4466 microphone amplifier connects to GPIO5.
- **Storage** — The SD card socket and W25Q32 flash share the SPI bus and use separate chip-select lines.
- **Power and programming** — The USB-C port connects to an MCP73871 battery charger and a CP2102N USB-to-UART bridge.
- **Layout** — I routed most signals on the outer layers. Layer 2 carries power zones and a short USB D+ trace. Layer 3 is the ground plane.

## Project files

Open [the project](KiCad/esp%2032%20pcb%20board.kicad_pro) in **KiCad 10**. The [KiCad folder](KiCad/) includes all four schematic sheets, the PCB layout, and the custom symbol and footprint libraries.

The [Gerber and drill files](fabrication/) are draft exports. Review the [open design checks](fabrication/README.md) before fabrication.

## Credits

[Reference design](https://github.com/futureshocked/KLP-5e-ESP32-sensor-board) · [Tutorial libraries](https://github.com/futureshocked/KLP-5e-ESP32-sensor-board/tree/main/KiCad%20project/Libraries) · [Project write-up](https://txplo.re/kicad9-project) · [CERN-OHL-S v2.0](LICENSE)
