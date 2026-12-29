# 16-Bit RISC Processor

![CI](https://github.com/KHALEDNOAMAN/RISC-16bit-Processor/actions/workflows/ci.yml/badge.svg)
![Verilog](https://img.shields.io/badge/Language-Verilog-blue)

A single-cycle 16-bit RISC processor in Verilog, simulated with Icarus Verilog and ModelSim.

## Source

The Verilog in `src/` is the 16-bit single-cycle RISC processor published on
[fpga4student.com](https://www.fpga4student.com/), and each file keeps its original header. I use it to
study how a datapath, a control unit and memories fit together, and as the base for the
extensions planned below.

## What the design has

- **Single-cycle datapath:** one instruction finishes per clock, with no pipeline registers.
- **8 general-purpose registers**, 16 bits each.
- **ALU:** add, sub, not, shift left, shift right, and, or, set-less-than, xor.
- **Instructions:** LW, SW, register-to-register ALU operations, BEQ, BNE and J, with a 4-bit opcode.
- **Separate instruction and data memories**, loaded from `src/test/test.prog` and `src/test/test.data`.
- **Testbench** in `src/Testbench.v` that writes a waveform to `RISC_16_bit.vcd`.

## Run the simulation

```bash
cd src
iverilog -o processor_tb Testbench.v
vvp processor_tb
gtkwave RISC_16_bit.vcd
```

Run it from `src/`, because the memories read their contents from `./test/`. The CI workflow
compiles and runs the same testbench on every push.

## Project structure

- `src/` - the processor, its memories and the testbench
- `src/test/` - program and data images the memories load at start
- `sim/` - a saved waveform
- `docs/` - design notes

## Planned extensions

These are not in `src/` yet. The notes in `docs/` describe how I plan to build them:

- [ ] 5-stage pipeline: IF, ID, EX, MEM, WB (`docs/pipeline_design.md`)
- [ ] Hazard detection and forwarding (`docs/hazard_detection.md`)
- [ ] Cache (`docs/cache_design.md`)
- [ ] Interrupt handling

## License

MIT for my additions. The original Verilog belongs to its author on fpga4student.com.
