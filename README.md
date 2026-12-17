# RISC-V Single-Cycle Processor

A Verilog implementation of a 32-bit RISC-V single-cycle processor.

## Project contents

- `rtl/` - Processor RTL modules.
- `testbench/` - Verilog simulation testbenches.
- `programs/` - Instruction memory initialization.
- `constraints/` - Vivado timing constraints.
- `reports/` - Simulation, synthesis and implementation evidence.
- `docs/` - Architecture documentation.

## Hardware target

- FPGA family: Xilinx Kintex-7
- Part: xc7k70tfbv676-1
- Vivado: 2025.2
- Timing constraint: 10 ns (100 MHz target)

## Implementation results

The retained post-route reports record:

- WNS: +0.718 ns
- WHS: +0.191 ns
- TNS: 0 ns
- LUTs: 883
- Flip-flops: 192

These are FPGA implementation tool results, not measurements from a physical board.

## Scope

This project documents the base processor. UART integration is maintained separately.

Refer to the RTL and testbenches for the implemented instruction subset and verified behavior.

## Tools

- Verilog HDL
- Icarus Verilog
- GTKWave
- Xilinx Vivado
