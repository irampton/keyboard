# Keyboard

The goal of this project is to re-create the Microsoft Natural Keyboard Elite as a modern mechanical keyboard.

# Internals

* RP2040
* MX-style hot swappable switches
* SK6812MINI-E for RGB LEDs
* 74HC165 for reading keyboard input
* 3 PCBs (right side, left side, control side) (FR4, two layers, one side assembled)

# Electrical design

## Architecture

* A single RP2040 on the Control PCB drives all three panels in a star topology.
* Left and Right connect directly to Control using identical connector types and pinouts.
* Each panel can be tested independently.

## Switch scanning

* Nexperia 74HC165D,653 shift registers operating at 3.3 V.
* 10 kΩ pull-ups with switches connecting to ground. A pressed key reads low.
* Each panel has its own register chain and dedicated clock, latch and data GPIOs.
* The RP2040 drives clock and latch directly without additional buffers.
* Ground the first register's serial input (DS) and all clock-enable inputs (CE).
* Use the non-inverting Q7 output (pin 9) to feed the next DS input or return data to the RP2040.
* Place a 100 nF decoupling capacitor at each register.

| Panel | Keys | Registers | Spare inputs |
|---|---:|---:|---:|
| Left | 36 | 5 | 4 |
| Right | 40 | 5 | 0 |
| Control | 31 | 4 | 1 |
| **Total** | **107** | **14** | **5** |

## RGB lighting

* SK6812MINI-E LEDs operating at 5 V.
* Three independent RGB chains, one per panel.
* One 74AHCT125S14-13 translates the three RGB signals from 3.3 V to 5 V.
* Reserve the fourth buffer channel for future use.

## Inter-panel connections

Both remote panels use the same seven logical connections.

| Signal | Direction |
|---|---|
| 5V | Control → Panel |
| 3V3 | Control → Panel |
| GND | Common |
| `SCAN_CLK` | Control → Panel |
| `SCAN_LOAD_N` | Control → Panel |
| `SCAN_DATA` | Panel → Control |
| `RGB_DATA` | Control → Panel |

Connector selection and the number of physical power and ground conductors remain open.

## GPIO allocation

| Function | GPIOs |
|---|---:|
| Shift register clocks | 3 |
| Shift register latches | 3 |
| Shift register data | 3 |
| RGB data | 3 |
| **Total used** | **12** |
| **Remaining** | **18** |

Group related GPIOs consecutively where practical to simplify parallel operations and PIO.
See [GPIO.md](GPIO.md) for the proposed pin assignments.

## Firmware and diagnostics

* Start with a 1 MHz shift clock and a 1 kHz keyboard scan rate.
* Operate all three chains simultaneously using GPIO register writes or PIO.
* Enable weak pull-ups on the RP2040 data inputs so disconnected panels read high.
* Read 48 bits per panel. Grounded DS inputs produce trailing zeros after the first 40 bits on Left and Right and 32 bits on Control.
* Reject scans with nonzero trailing bits. This detects open or stuck-high returns, but a stuck-low return still passes.
* Debounce valid switch readings in software. Release held keys on a panel after persistent scan failures.

## PCB layout

* Use two-layer FR4 with single-sided assembly and prioritise an uninterrupted ground plane.
* Localise 3.3 V distribution around the shift registers.
* Group nearby switches by register and handle switch and LED ordering in firmware.
* Provide series resistor footprints near the drivers of clock, latch, serial data and RGB signals. Start with 33 Ω.
* Provide local decoupling and bulk capacitance on each panel.
* Validate signal integrity on the assembled prototype. Slower scanning can improve timing margins, while ringing may require termination or slew-rate adjustments.

# Manufacturing

The case will be 3D printed and the PCBAs ordered from JLCPCB

# Features

* 104+ keys (full size w/ numpad)
  * RGB backlighting
  * Fully re-mappable/customizable
* Some form of rotary encoder(s)
* Buzzer?
* 2 Haptic motors?
* Screen?
