# MYTH Workshop — TL-Verilog and RISC-V on Makerchip

**Platform:** Makerchip IDE  
**Hardware description language:** TL-Verilog  
**Workshop coverage:** Pipelining, calculator datapath, RISC-V instruction formats, CPU architecture, and pipeline control

This repository documents practical work and reference material from the MYTH workshop using Makerchip. The screenshots below are the images supplied for this README and are stored in the `images/` directory. Relative image links are used so they render correctly on GitHub.

---

## Contents

- [Day 4 — Pipelined Calculator](#day-4--pipelined-calculator)
- [Day 5 — RISC-V Architecture and CPU](#day-5--risc-v-architecture-and-cpu)
- [Key Concepts](#key-concepts)
- [Conclusion](#conclusion)

---

## Day 4 — Pipelined Calculator

### 1. TL-Verilog calculator with memory array

The Makerchip diagram shows the calculator pipeline and its connection to an eight-entry memory array. The datapath is organized across multiple pipeline stages, with arithmetic results and memory values carried through the design.

![TL-Verilog calculator and memory-array diagram](images/calc.webp)

### 2. Calculator visualization

The VIZ panel demonstrates the interactive hexadecimal calculator. It shows the selected arithmetic operation, operands, memory value, and displayed result.

![Hex calculator visualization](images/calc_viz.webp)

### 3. Calculator waveform

The waveform capture provides visibility into the calculator's pipeline signals, including operation selection, arithmetic results, validity/control signals, and output/memory signals.

![Calculator waveform](images/calc_wv.webp)

---

## Day 5 — RISC-V Architecture and CPU

### 1. RISC-V instruction formats

RISC-V instructions use several 32-bit encoding formats. The diagram identifies the fields used by R-type, I-type, S-type, B-type, U-type, and J-type instructions.

![RISC-V instruction encoding formats](images/instruction_formate.webp)

### 2. RISC-V immediate formats

Immediate values are arranged differently depending on the instruction format. This reference illustrates the bit positions used to reconstruct I-, S-, B-, U-, and J-type immediates.

![RISC-V immediate formats](images/instruction_type.webp)

### 3. ALU result assignment reference

The reference summarizes the result expressions for arithmetic, logical, shift, comparison, upper-immediate, and jump instructions. Intermediate signals can be used for signed comparison operations.

![RISC-V ALU result assignment reference](images/result_stm.webp)

### 4. Start and valid control

The Makerchip source and waveform show the CPU start/valid control logic. The valid signal is initialized after reset and then recirculated using a delayed pipeline reference, allowing instruction activity to be tracked across stages.

![RISC-V start and valid waveform](images/start_valid.webp)

### 5. RISC-V CPU block diagram

The CPU diagram shows the main architectural blocks, including instruction memory, register file, data memory, and the connections between pipeline stages.

![RISC-V CPU block diagram](images/riscv.webp)

### 6. Pipelined RISC-V CPU diagram

This larger diagram shows the more developed pipelined CPU structure, including the datapath and control routing between stages.

![Pipelined RISC-V CPU diagram](images/riscv_pipe.webp)

### 7. RISC-V CPU visualization

The VIZ screenshot provides a view of the instruction stream, register file, and mini data memory in Makerchip.

![RISC-V CPU visualization](images/riscv_viz.webp)

### 8. Load/branch redirect and pipeline recovery

The timing diagram illustrates a five-stage pipeline: PC/fetch (P), decode (D), register read (R), execute (E), and writeback (W). It shows how younger instructions may be squashed when a load-related redirect changes the instruction flow, followed by pipeline recovery.

![RISC-V load and redirect pipeline timing](images/load_store_pipe.webp)

---

## Key Concepts

- **Pipeline stages:** Divide instruction processing into stages to allow multiple instructions to be in flight.
- **Instruction decoding:** Extract opcode, register fields, function fields, and immediate values from the instruction word.
- **Immediate generation:** Reconstruct and sign-extend immediate values according to the instruction format.
- **ALU operations:** Support arithmetic, logical, shift, comparison, and address-generation operations.
- **Valid control:** Track whether a pipeline stage contains an active instruction.
- **Redirect and flush:** Handle control-flow changes by preventing incorrect younger instructions from committing.
- **Memory and register-file integration:** Connect instruction execution with register reads/writes and data-memory accesses.

## Conclusion

The supplied Makerchip screenshots document a progression from a multi-stage calculator datapath to RISC-V instruction encoding and CPU organization. Together, they provide visual references for pipeline structure, ALU result selection, immediate decoding, validity control, memory/register-file integration, and load/branch redirect behavior.

---

## Repository structure

```text
.
├── README.md
└── images
    ├── calc.webp
    ├── calc_viz.webp
    ├── calc_wv.webp
    ├── instruction_formate.webp
    ├── instruction_type.webp
    ├── load_store_pipe.webp
    ├── result_stm.webp
    ├── riscv.webp
    ├── riscv_pipe.webp
    ├── riscv_viz.webp
    └── start_valid.webp
```

**Note:** Keep the `images/` folder in the same repository as `README.md`. If you upload only the README file, GitHub will not be able to display the embedded screenshots.
