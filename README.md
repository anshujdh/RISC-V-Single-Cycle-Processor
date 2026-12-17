# RISC-V Single-Cycle Processor

A Verilog-based 32-bit RISC-V-inspired single-cycle processor developed and verified using simulation testbenches and Xilinx Vivado.

## Architecture

The processor integrates the following hardware components:

- Program Counter and instruction fetch logic
- Instruction memory
- 32 × 32-bit register file
- ALU and ALU decoder
- Main control decoder
- Data memory
- Immediate generator
- Control and Status Registers (CSR)
- Trap controller
- External interrupt synchronization and handling

### Vivado RTL Schematic

![CPU RTL Schematic](docs/architecture/cpu_rtl_schematic.png)

[View the full RTL schematic (PDF)](docs/architecture/cpu_rtl_schematic.pdf)

## Simulation and Verification

The design was verified using individual Verilog testbenches.

| Testbench | Verification focus |
|---|---|
| `tb_Single_Cycle_top` | Processor-level integration |
| `tb_CSR` | CSR operations |
| `tb_Trap_Controller` | Trap handling |
| `tb_Interrupt_Integration` | External interrupt integration |
| `tb_reg_file` | Register-file read/write behavior |
| `tb_ALU` | Arithmetic and logical operations |

### Simulation Waveforms

**Processor-level simulation**

![CPU execution](docs/waveforms/cpu_execution.png)

**CSR operations**

![CSR waveform](docs/waveforms/csr_operations.png)

**Trap controller**

![Trap controller waveform](docs/waveforms/trap_controller.png)

**Interrupt integration**

![Interrupt integration waveform](docs/waveforms/interrupt_integration.png)

**Register file**

![Register file waveform](docs/waveforms/register_file.png)

**ALU operations**

![ALU waveform](docs/waveforms/alu_operations.png)

## FPGA Implementation and Timing Analysis

The design was synthesized and implemented in Vivado targeting:

- FPGA: Xilinx Kintex-7
- Device: `xc7k70tfbv676-1`
- Clock constraint: 10 ns (100 MHz)
- Tool: Vivado 2025.2

### Post-route timing results

| Metric | Result |
|---|---:|
| Worst Negative Slack (WNS) | +0.718 ns |
| Worst Hold Slack (WHS) | +0.191 ns |
| Total Negative Slack (TNS) | 0 ns |
| Critical path delay | 9.176 ns |

### Resource utilization

| Resource | Utilization |
|---|---:|
| Slice LUTs | 883 |
| Flip-flops | 192 |
| Slices | 269 |
| Block RAM | 0 |
| DSP | 0 |

Detailed reports are available in the `reports/` directory.

*These are Vivado implementation results against the specified timing constraint, not measurements from a physical FPGA board.*

## Repository Structure

```text
├── rtl/              # Verilog design modules
├── testbench/        # Simulation testbenches
├── programs/         # Test programs
├── constraints/      # Timing constraints
├── reports/          # Vivado implementation reports
└── docs/
    ├── architecture/ # RTL schematic
    └── waveforms/    # Simulation evidence
```

## Tools Used

- Verilog HDL
- Xilinx Vivado 2025.2
- Icarus Verilog
- GTKWave

## Scope

This repository contains the base processor implementation. UART integration is maintained separately.

The processor implements a subset of RISC-V functionality; it should not be interpreted as a fully compliant implementation of the complete RV32I or privileged architecture specifications.
