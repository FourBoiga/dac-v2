# DAC V2

A USB-C headphone DAC designed in KiCad. It uses an STM32F446 for USB audio, two CS43131 DACs, and OPA1622 amplifiers for a 4.4 mm balanced headphone output. A separate 3.5 mm output supports standard headphones and IEMs.

## Changes from V1

Compared with the [original DAC in my engineering portfolio](https://github.com/FourBoiga/engineering-portfolio/tree/main/dac-system), V2 includes

- An STM32F446 in place of the CP2615 USB-to-I²S bridge.
- A second CS43131 and two OPA1622 amplifiers for 4.4 mm balanced output.
- Jack detection circuitry for automatic balanced-path selection, with a switchable ±5 V amplifier supply.
- Power, DAC, and MCU debug indicators, including a red heartbeat LED.
- Updated USB-C current sensing, power circuitry, and component footprint assignments.

## Architecture

USB-C carries digital audio to the STM32F446, which sends I²S audio to two CS43131 DACs. The output paths are independent.

- **3.5 mm stereo** — One CS43131 drives the single-ended headphone jack directly.
- **4.4 mm balanced** — The other CS43131 feeds two OPA1622s, one per stereo channel. Each amplifier produces a positive and an inverted output so the headphone driver sees the voltage difference between them.

USB-C also powers the board. The balanced amplifiers use a dedicated, switchable ±5 V supply. The STM32 can read the 4.4 mm jack detect and sense the USB-C current advertisement on the CC pins.

## Current stage

The V2 schematic is complete and passes KiCad electrical rules checks. The checked-in PCB predates the balanced-output revision and still needs to be updated, placed, and routed. Hardware testing remains pending.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FFourBoiga%2Fdac-v2%2Fblob%2Fmain%2Ftest.kicad_pcb)
