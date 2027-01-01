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

# Build

Install Git, GNU Make, AVR GCC with C++ support, AVR binutils and avr-libc.
Clone with submodules so the Makefile symlink resolves to `lib/Makefile`.

```sh
git clone --recurse-submodules https://github.com/bakineugene/attiny13a_new_years_lights.git
cd attiny13a_new_years_lights
make build
```

For an existing checkout, run `git submodule update --init` before building.
The build produces `build/main.elf`, `build/main.hex` (flash) and `build/main.eep` (EEPROM).

The [ATtiny13A library](https://github.com/bakineugene/attiny13a_library) provides the GPIO,
interrupt and watchdog macros, the flash read helper and the 9.6 MHz WS2812B transmitter.
The transmitter is based on [AlexGyver's tinyLED](https://github.com/GyverLibs/microLED/blob/470f4f5a1aabb362cd584b7be62b6afc44fae37f/src/tinyLED.h).
The firmware keeps the original `setBrightness(200)` scaling and sends colors in GRB order.
