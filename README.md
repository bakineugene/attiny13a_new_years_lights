# Description

This repository contains driver for WS2812 LEDs, running on ATtiny13A (9.6 MHz internal RC).

# Wiring

[Download the schematic and both layouts as a three-page A4 PDF](docs/layout.pdf) (Russian labels).

## Schematic

![ATtiny13A schematic with 5 V supply, mode button and WS2812 strip](docs/schematic.svg)

Power the controller and the WS2812 strip with separate pairs of wires from the same 5 V supply.
Connect the electrolytic capacitor across the strip input power leads, negative terminal to GND.
Keep the wire to the first LED’s DIN short. If you omit power switch S1, connect the 5 V supply directly.

## Solderless breadboard

Place the ATtiny13A across the centre gap with pin 1 in f8. Each numbered column has two separate
groups of five connected holes, a–e and f–j. The diagram uses columns 1–16 and leaves the power rails unused.

![Solderless breadboard with the ATtiny13A, two ground jumpers, 100 nF capacitor, 330 Ω resistor and mode button](docs/breadboard.svg)

## Perfboard

Use a 14 × 8 grid of isolated pads at 2.54 mm pitch. Place pin 1 at G3.
Flip the board left to right with row 1 at the top to match the solder view.

![Perfboard component placement on the left and mirrored solder connections on the right](docs/layout.svg)

# Pinout

PB3 (DIP pin 2) - data output to WS2812 DIN through 330 Ω.

PB4 (DIP pin 3) - normally open mode button to GND with internal pull-up. Debounce is implemented using the watchdog timer.

# Modes

The firmware supports 9 LED modes using wave-like brightness patterns:
- 3 modes: single-color waves (Red, Green, Blue)
- 6 modes: dual-color waves, combining a main color with a secondary shade

# Dependencies

Using tinyLED C++ header only [library](https://github.com/GyverLibs/microLED/) from AlexGyver
