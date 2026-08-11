# Ring Counter using Verilog

## Project Overview
A Ring Counter is a circular shift register where only one flip-flop is set to '1' while all others remain '0'. On every clock pulse, the '1' moves to the next flip-flop, creating a repeating sequence.

## Features
- 4-bit Ring Counter
- Asynchronous Reset
- Verilog HDL Implementation
- Testbench for Simulation

## Files

| File | Description |
|------|-------------|
| ring_counter.v | Verilog design |
| ring_counter_tb.v | Testbench |
| expected_output.txt | Expected simulation output |
| simulation.png | Waveform screenshot |

## Truth Table

| Clock | Output |
|--------|--------|
| Reset | 0001 |
| 1 | 0010 |
| 2 | 0100 |
| 3 | 1000 |
| 4 | 0001 |

## Software Used
- ModelSim
- Vivado
- Icarus Verilog
- GTKWave

## Author
Your Name