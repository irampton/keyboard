# RP2040 GPIO assignments

Proposed pin map for the [keyboard electrical design](README.md#electrical-design).
GPIO numbers refer to the RP2040 GPIOs, and directions are relative to the MCU.
**12 assigned, 18 open.** A dash (—) means unassigned and available.

| GPIO | Signal | Direction | Panel |
|---|---|---|---|
| GP0 | — | — | — |
| GP1 | — | — | — |
| GP2 | — | — | — |
| GP3 | — | — | — |
| GP4 | `SCAN_CLK` | Output | Left |
| GP5 | `SCAN_CLK` | Output | Right |
| GP6 | `SCAN_CLK` | Output | Control |
| GP7 | `SCAN_LOAD_N` | Output | Left |
| GP8 | `SCAN_LOAD_N` | Output | Right |
| GP9 | `SCAN_LOAD_N` | Output | Control |
| GP10 | `SCAN_DATA` | Input | Left |
| GP11 | `SCAN_DATA` | Input | Right |
| GP12 | `SCAN_DATA` | Input | Control |
| GP13 | — | — | — |
| GP14 | — | — | — |
| GP15 | — | — | — |
| GP16 | `RGB_DATA` | Output | Left |
| GP17 | `RGB_DATA` | Output | Right |
| GP18 | `RGB_DATA` | Output | Control |
| GP19 | — | — | — |
| GP20 | — | — | — |
| GP21 | — | — | — |
| GP22 | — | — | — |
| GP23 | — | — | — |
| GP24 | — | — | — |
| GP25 | — | — | — |
| GP26 | — | — | — |
| GP27 | — | — | — |
| GP28 | — | — | — |
| GP29 | — | — | — |

Each group of three consecutive GPIOs follows the same order (Left, Right, Control).
Repeated signal names identify separate wires on each panel. `SCAN_LOAD_N` is active low.
Only the RGB outputs pass through the 74AHCT125.

The interface aliases in [RP2040_Base.schrune](PCBs/Control/RP2040_Base.schrune)
overlap this proposal on GP4 (SPI0), GP10–GP12 (SPI1) and GP12 (UART0).
Remap those interfaces before using them alongside keyboard scanning.
