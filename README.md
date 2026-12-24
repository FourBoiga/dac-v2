# DAC V2

An STM32F446 USB-C headphone DAC designed in KiCad 10. One CS43131 drives the 3.5 mm stereo jack. A second CS43131 feeds two OPA1622 amplifiers for the 4.4 mm balanced output.

The balanced path has a switchable ±5 V supply, automatic jack-detection circuitry, and USB-C current sensing. The schematic includes manufacturer part numbers and footprint assignments.

## Open the project

1. Clone the repository and open `test.kicad_pro` in KiCad 10.
2. Open the schematic to browse the sheets. The custom footprints and symbols are in `DAC.pretty` and `DAC.kicad_sym`.
3. In the PCB editor, use **Update PCB from Schematic** to bring the current schematic into the layout.

## Project status

The schematic passes KiCad electrical rules checks. The checked-in PCB predates the balanced-output revision and needs layout work. Hardware performance and connector fit still need bench verification.
