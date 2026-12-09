# Advanced VLSI Engineering Portfolio 2027

**Author:** Rahul R (`rahul-6266`)  
**Focus:** ASIC RTL Design, SystemVerilog Verification, CDC, NoC, DFT/MBIST, Low-Power RTL, Accelerators, and Open-Source RTL-to-GDSII Flow.

## Complete Project Index (All 10 Repositories CI-Verified)

| # | Project | Domain | Verification & CI Evidence | Repository |
| :---: | :--- | :--- | :--- | :--- |
| **01** | `axi4-verification-platform` | Bus Protocol & DV | Verilator 0 warn + AXI4-Lite (133 txns) + AXI4-Full + 3/3 mutation kills | [GitHub](https://github.com/rahul-6266/axi4-verification-platform) |
| **02** | `riscv32i-pipelined-core` | Processor Architecture | Verilator 0 warn + 49-instr Golden ISS comparison | [GitHub](https://github.com/rahul-6266/riscv32i-pipelined-core) |
| **03** | `async-fifo-cdc-verification` | Clock Domain Crossing | Verilator 0 warn + 240 cross-domain transfers across 3 clock regimes | [GitHub](https://github.com/rahul-6266/async-fifo-cdc-verification) |
| **04** | `noc-router-4port` | On-Chip Interconnect | Verilator 0 warn + 120/120 packets routed across N/E/S/W & 2 VCs | [GitHub](https://github.com/rahul-6266/noc-router-4port) |
| **05** | `multi-channel-dma-controller` | SoC Peripherals | Verilator 0 warn + priority arbitration, wait-states & error IRQ | [GitHub](https://github.com/rahul-6266/multi-channel-dma-controller) |
| **06** | `sram-controller-mbist` | Memory & DFT | Verilator 0 warn + March C- MBIST + SA0/SA1/TF fault injection | [GitHub](https://github.com/rahul-6266/sram-controller-mbist) |
| **07** | `low-power-rtl-design` | Low-Power RTL | Verilator 0 warn + gated/ungated equivalence (29 vs 53 clk edges) | [GitHub](https://github.com/rahul-6266/low-power-rtl-design) |
| **08** | `systolic-array-accelerator` | AI / ML Hardware | Verilator 0 warn + Python ref model (20 checks) + 11 4x4 matmuls | [GitHub](https://github.com/rahul-6266/systolic-array-accelerator) |
| **09** | `rtl-to-gdsii-asic-flow` | ASIC Synthesis & PD | Verilator 0 warn + RTL sim + Yosys 0.52 synthesis (1,580 cells) + OpenLane config | [GitHub](https://github.com/rahul-6266/rtl-to-gdsii-asic-flow) |
| **10** | `ddr3-memory-controller` | Memory Controller | Verilator 0 warn + 24 multi-bank R/W + 15 auto-refreshes | [GitHub](https://github.com/rahul-6266/ddr3-memory-controller) |

## Toolchain & Verification Standards
- **Lint:** `Verilator 5.032 --lint-only -Wall` (0 warnings across all 10 projects)
- **Simulation:** `Icarus Verilog (-g2012 -Wall)` + self-checking scoreboards & reference models
- **Synthesis:** `Yosys 0.52` + `ABC` (`rtl-to-gdsii-asic-flow`)
- **License:** MIT across all 10 repositories
