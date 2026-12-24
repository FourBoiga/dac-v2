# DAC V2

A USB-C headphone DAC designed in KiCad. It uses an STM32F446 for USB audio, two CS43131 DACs, and OPA1622 amplifiers for a 4.4 mm balanced headphone output. A separate 3.5 mm output supports standard headphones and IEMs.

## Changes from V1

Compared with the [original DAC in my engineering portfolio](https://github.com/FourBoiga/engineering-portfolio/tree/main/dac-system), V2 includes

- An STM32F446 in place of the CP2615 USB-to-I²S bridge.
- A second CS43131 and two OPA1622 amplifiers for 4.4 mm balanced output.
- Jack detection circuitry for automatic balanced-path selection, with a switchable ±5 V amplifier supply.
- Power, DAC, and MCU debug indicators, including a red heartbeat LED.
- Updated USB-C current sensing, power circuitry, and component footprint assignments.

## Architecture and design decisions

### USB-C input and control

The USB-C receptacle feeds the STM32F446 over USB 2.0. A TPD2EUSB30A protects the data pair, and a ferrite bead filters the incoming 5 V supply. Both CC pins have sink pull-downs and feed separate STM32 ADC inputs through resistor dividers. This lets the controller read the source's Type-C current advertisement in either plug orientation and use it when deciding whether to enable the balanced stage.

The STM32 takes over USB audio and DAC control from V1's fixed-function CP2615. The main sheet carries the MCU, its clock and reset circuitry, and debug access. USB, power, level translation, the two DACs, the balanced amplifier, and indicators each have dedicated schematic sheets. Global labels connect the shared buses, rails, and control signals across sheets.

### Audio clocks and control buses

Both CS43131s receive the same stereo audio stream. An SN74AVC4T245 shifts the STM32's 3.3 V I²S clock and data signals to the DACs' 1.8 V logic domain. A separate TCA9517A translates the bidirectional I²C control bus. The DACs share a dedicated 24.576 MHz master clock and an MCU-controlled reset so the controller can hold them in reset during power-up.

### Separate 3.5 mm and balanced 4.4 mm outputs

The first CS43131 drives the ground-referenced 3.5 mm jack directly. The second stays in stereo mode and supplies one single-ended signal per channel to the balanced stage. This preserves a dedicated 3.5 mm path while using only two DACs.

The balanced stage uses one dual OPA1622 per stereo channel. Each DAC signal is AC-coupled into the amplifier stage, which uses non-inverting and inverting paths to produce equal and opposite signals. Each headphone driver connects across its own pair of outputs. This doubles the voltage across the driver for a given swing per amplifier, within the supply and current limits. Precision resistors set the gain and help match the two legs.

### Power domains and jack detection

Separate LP5907 regulators provide the 3.3 V logic rail and 1.8 V DAC logic rail. An LT3045 provides the 3.6 V DAC supply. The balanced amplifier has its own power chain. A slew-limited TPS22917 load switch controls inrush, an AP63203 steps the switched USB supply down to 3.3 V, and a TPS65133 generates the ±5 V amplifier rails needed for ground-centered output swing.

The 4.4 mm Pentaconn jack has an independent detect contact wired to the STM32. Inserting a plug is intended to trigger automatic enable. Separate controls for the load switch, rail converter, and amplifiers give the controller a way to sequence startup and shutdown. The balanced stage can stay off when it is unused, conserving USB power.

### Bring-up indicators

Two hardware LEDs show filtered USB power and the 3.3 V rail. Three STM32-driven LEDs are assigned to the red heartbeat, DAC initialization, and USB configuration so each stage can be checked separately during bring-up.

## Current stage

The V2 schematic is complete and passes KiCad electrical rules checks. The checked-in PCB predates the balanced-output revision and still needs to be updated, placed, and routed. Hardware testing remains pending.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FFourBoiga%2Fdac-v2%2Fblob%2Fmain%2Ftest.kicad_pcb)
