# FPGA iPod

Designed and implemented finite state machines (FSMs) to read audio data
stored in onboard flash memory and output it to a digital-to-analog
converter (DAC) for sound playback. The project simulates the core
functionality of an iPod, where music samples are streamed from flash
memory and controlled by a keyboard interface &mdash; on a DE1-SoC FPGA.

Built as part of UBC coursework, then cleaned up and reorganized here as a
standalone project.

## System Architecture

The functionality of this project was achieved using two FSMs that
communicate through a start-finish protocol: the **Address Handler FSM**
and the **Flash Reader FSM**. The Address Handler is responsible for
calculating the address, and the Flash Reader initiates read requests to
the flash memory and streams the resulting audio samples out.

- **`address_handling.sv`** (`handle_addr`) &mdash; Address Handler FSM:
  advances/clamps the playback address and applies keyboard commands
- **`flash_memory.sv`** &mdash; Flash Reader FSM: drives the Avalon-MM
  flash interface and unpacks each 32-bit read into two 16-bit audio samples
- **`fsm_manager.sv`** &mdash; wires the two FSMs together via the
  start/finish handshake
- **`simple_ipod_solution.v`** &mdash; top-level module integrating the FSM
  manager with keyboard input, LCD, seven-segment displays, and the audio
  codec
- **`Kbd_ctrl.v`** / **`key2ascii.v`** &mdash; PS/2 keyboard scan-code
  capture and ASCII decoding
- **`Write_Kbd_To_LCD.v`** / **`Write_Kbd_To_Scope_LCD.v`** &mdash; LCD
  status display
- **`clock_divider.sv`** / **`Generate_Arbitrary_Divided_Clk32.v`**,
  **`doublesync.v`** / **`synch.sv`** / **`trap_edge.sv`** &mdash; clock
  generation and clock-domain-crossing/edge-detection utilities

### FSM Flow Diagrams

![Address Handler FSM](docs/images/address_handler_fsm.svg)
![Flash Reader FSM](docs/images/flash_reader_fsm.svg)

## Keyboard Control

Playback is controlled over a standard PS/2 keyboard:

| Key | Action |
|---|---|
| `E` | Start the song |
| `D` | Stop it |
| `F` | Play forward |
| `B` | Play in reverse |
| `R` | Restart from the beginning (or end, depending on direction) |

`KEY0`, `KEY1`, and `KEY2` on the DE1-SoC dynamically adjust playback speed,
with `KEY2` resetting speed to normal.

## Audio Strength Meter (DSP Extension)

A continuation of the base playback system: a dynamic LED-based strength
meter, implemented on a **PacoBlaze** embedded processor (an open-source
PicoBlaze-compatible soft core by Pablo Bleyer Kocik &mdash; not included
here; see [pacoblaze.sourceforge.net](https://pacoblaze.sourceforge.net/)),
bridging the gap between hardware and software.

The LED meter visually represents audio signal intensity in real time. Each
time a new audio sample is read from flash memory, a PicoBlaze interrupt
routine computes its absolute value and accumulates 256 such samples. After
every 256 interrupts, the average is computed with a simple bit shift
(division by 256) and its highest set bit is output to `LEDR[9:2]` on the
DE1-SoC &mdash; giving a logarithmic-style visual readout of signal strength
that resets and repeats continuously.

- **`asm/pracPICO.psm`** &mdash; PicoBlaze assembly program: PS/2 keyboard
  handling plus the interrupt-driven averaging filter for the strength
  meter (adapted from a KCPSM3/PicoBlaze reference example)
- **`rtl/picoblaze_template.v`** &mdash; glue logic wiring the PacoBlaze
  core's I/O ports to the LEDs, seven-segment displays, and the 1Hz
  interrupt timer

Signal processing was implemented in PicoBlaze assembly to stay as close to
the hardware as possible and keep tight timing control.

## Design Verification

Verified with ModelSim testbenches for the Address Handler and Flash Reader
FSMs, then confirmed on real hardware with the SignalTap Logic Analyzer:

![Address Handler FSM, captured live on hardware with SignalTap](docs/images/address_handler_signal_tap.webp)
![Flash Reader FSM, captured live on hardware with SignalTap](docs/images/flash_reader_signal_tap.webp)

## Tools used in this project

Quartus Prime, ModelSim, SignalTap Logic Analyzer, DE1-SoC Board

**Design language:** SystemVerilog
