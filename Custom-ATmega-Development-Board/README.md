# Custom ATmega328P Development Board

A custom Arduino-compatible development board designed from scratch in KiCad around the ATmega328P microcontroller. The project explores microcontroller hardware design, USB-to-UART interfacing, power distribution, clock and reset circuitry, and two-layer PCB layout.

> **Project status:** Hardware design in progress. Manufacturing, firmware upload and physical testing have not been verified. The current layout requires further design-rule cleanup before fabrication.

![3D preview of the bare PCB](images/pcb-3d.png)

## Hardware features

| Block | Design |
| --- | --- |
| Microcontroller | ATmega328P, 28-pin DIP |
| Clock | 16 MHz crystal with 22 pF load capacitors |
| USB interface | USB Type-C receptacle and CH340C USB-to-UART bridge |
| Power | USB 5 V rail, AMS1117-3.3 regulator and decoupling capacitors |
| Reset | Manual reset push button, 10 kΩ pull-up and DTR-coupled reset circuit |
| I/O | Digital D0–D13 and analog A0–A5 breakout headers |
| PCB | Two copper layers, 1.6 mm nominal thickness, approximately 69 × 62 mm outline |
| Indicator | Power LED |

The intended programming workflow is serial bootloader upload using the Arduino IDE once the board has been assembled, an appropriate bootloader installed, and the hardware validated.

## Schematic

![KiCad schematic](images/schematic.svg)

The schematic includes the microcontroller, clock, reset, USB-to-UART interface, supply regulation, power indicator and expansion headers.

## PCB layout

![Front and back copper routing and silkscreen](images/pcb-routing.svg)

The layout uses through-hole and surface-mount footprints, front and back copper routing, and a ground zone. The images are exported from the supplied KiCad design; the 3D preview shows the bare board rather than an assembled prototype.

## Design files

- `hardware/custem_arduino.kicad_pro` — KiCad project
- `hardware/custem_arduino.kicad_sch` — circuit schematic
- `hardware/custem_arduino.kicad_pcb` — PCB layout
- `images/` — schematic, routing and 3D previews
- `docs/` — electrical and design rule check reports

Open the project using KiCad 10 with the standard KiCad symbol and footprint libraries installed.

## Validation and next steps

Checks were run on the supplied revision using KiCad 10.0.8 and its standard libraries:

- ERC: 0 errors and 4 warnings (power-label naming and isolated VIN/3V3 labels).
- DRC after temporary zone refill: 4 unconnected ground-related items and 15 warnings (silkscreen clearance and dangling tracks).
- Schematic/PCB comparison: no parity issues reported.

Resolve the outstanding grounding, power-header and silkscreen issues, refill the copper zones, and repeat ERC/DRC before generating Gerber and drill files. Next, fabricate and assemble the board, verify the power rails, install the bootloader, and test USB serial communication and GPIO operation.

## Tools and skills

KiCad · Schematic Design · PCB Layout · AVR Microcontrollers · USB-to-UART Interfacing · Power Regulation · ERC/DRC

## Author

Aman Kumar Sharma — B.Tech Electronics and Communication Engineering
