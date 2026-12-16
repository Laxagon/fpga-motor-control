# FPGA Projects: Digital Design and Motor Control in VHDL

Course IN3160/IN4160, University of Oslo

| Skjermbilde | Demonstrasjon |
|:---:|:---:|
| <img src="extras/fpga%207seg%20motor.jpg" alt="Skjermbilde av oppsettet" width="400"> | <img src="extras/fpga%20motorstyring.gif" alt="Motorstyringen i bruk" width="400"> |

## Situation

Through a series of lab projects, I developed digital systems on FPGA (Xilinx Zynq-7000, ZedBoard), progressing from basic logic to an integrated System-on-Chip (SoC) in which an ARM processor and custom FPGA logic work together to regulate the speed of a motor.

## Task

I was to design, verify and implement synthesizable VHDL modules and connect them to software over the AXI bus. The solution required correct timing and safe hardware control, since the H-bridge could be damaged if the motor direction changed while the output was enabled.

## Action

- Developed RTL designs in VHDL: decoders, generic shift registers, functions and packages.
- Implemented the seven-segment display behavior: binary-to-segment decoding and counter-based multiplexing of two digits without visible flicker, tested with a ROM-based self-test on the ZedBoard and later reused to show motor speed.
- Verified designs with self-checking Python testbenches (Cocotb), simulated in GHDL with waveform analysis.
- Designed finite state machines (FSMs) and documented architecture with ASMD, block and datapath diagrams.
- Built PDM/PWM modules with safe direction switching, a quadrature decoder, input synchronization against metastability and output registers against glitches.
- Pipelined an RGB-to-grayscale converter in two stages, handling bit widths and overflow.
- Packaged the FPGA system as reusable IP in Vivado and created a block design with the Zynq processor and AXI GPIO (IP Integrator).
- Assigned pins (XDC), ran synthesis and implementation, generated the bitstream and exported the hardware platform to Vitis.
- Built the C application with a provided PID controller on the ARM Cortex-A9, with serial (UART) communication to a PC.

## Result

The projects produced a complete system in which software PID control drives the motor through custom FPGA logic, with feedback from a quadrature sensor and the measured speed shown on a seven-segment display. I gained hands-on experience with the full development flow, from specification and simulation to integration and hardware testing. The teachers were happy with the result and I made use of the experience to score good grades on my exams!

## Key Skills

FPGA, VHDL (VHDL-2008), RTL design, digital design, SoC, Xilinx Zynq-7000, ZedBoard, Vivado, IP Integrator, IP packaging, AXI, AXI GPIO, Vitis, C, ARM Cortex-A9, UART, GHDL, Cocotb, Python, GTKWave, XDC constraints, verification, simulation, synthesis, implementation, FSM, pipelining, PWM, PDM, PID control, embedded systems, hardware/software integration
