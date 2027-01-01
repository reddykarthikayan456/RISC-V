### DAY_3

### 1.TL-Verilog Inverter (Makerchip)
<img width="1917" height="907" alt="inverter" src="https://github.com/user-attachments/assets/e071c7f2-4c82-4bbc-a39c-7b5ee7b77f01" />

A minimal hardware design example implementing a single-bit **inverter (NOT gate)** using **TL-Verilog** (`\m5_TLV_version 1d: tl-x.org`) inside the **Makerchip** IDE, paired with SystemVerilog (`\SV`) integration and waveform verification.

## Overview

- **Scope / Behavior:** Inside the `/inverter` scope, the output pipe signal `$out` is driven as the logical negation of `$in1` (`$out = !$in1;`).
- **Reset Wiring:** Connects the SystemVerilog reset signal (`*reset`) to the TLV pipe signal `$reset`.
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to complete the run before the cycle limit.

## Waveform Observations

From the Makerchip waveform viewer:
- `clk` toggles periodically and `reset` asserts briefly near the start before returning to `0`.
- Under `/inverter`, `@0$out` tracks the inverted state of `@0$in1` across simulation cycles (for example, `in1 = 0` corresponds to `out = 1` at the cursor).


### 2.tl-verilog-vector-adder-makerchip

<img width="1917" height="911" alt="ADDITION_Vector" src="https://github.com/user-attachments/assets/fa214d75-746e-4707-a7be-3ea494ea2295" />

# TL-Verilog Vector Adder (Makerchip)

A combinational **vector addition** example implemented in **TL-Verilog** (`\m5_TLV_version 1d: tl-x.org`) inside the **Makerchip** IDE, paired with SystemVerilog (`\SV`) testbench hooks and waveform verification.

## Overview

- **Scope:** `/arthemitic` (note: spelled as in the source lab file)
- **Inputs:** Two 4-bit vectors (`$in1[3:0] = 5` and `$in2[3:0] = 5`)
- **Output:** 5-bit sum vector (`$out[4:0] = $in1[3:0] + $in2[3:0];`) to accommodate carry-out without truncation
- **Reset Wiring:** Connects the SystemVerilog reset signal (`*reset`) to the TLV pipe signal `$reset`
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to complete before the cycle limit

## Waveform Observations

From the Makerchip waveform viewer:
- `clk` toggles periodically and `reset` asserts briefly near the start before returning to `0`
- Under `/arthemitic`, `@0$in1` is `5` and `@0$in2` is `5`
- `@0$out` displays `a` (hex `0xa`, decimal `10`), confirming the expected sum

### 3.tl-verilog-alu-random-known-makerchip

<img width="1917" height="967" alt="alu" src="https://github.com/user-attachments/assets/1e301510-ce97-442b-9bf5-efaf12f4bb96" />

# TL-Verilog ALU (Random & Known Inputs) — Makerchip

An Arithmetic Logic Unit (ALU) lab implemented in **TL-Verilog** (`\TLV`) inside the **Makerchip** IDE, exercising both randomized stimulus and fixed/known operands with waveform verification.

## Overview

- **Random Stimulus Scope (`/alu_random_var`):**
  - Uses 32-bit vectors (`$var1[31:0]`, `$var2[31:0]`) driven from `$rand1[3:0]` and `$rand2[3:0]`
  - Computes addition (`$add`), subtraction (`$sub`), multiplication (`$mul`), and division (`$div`)
  - Uses a 2-bit cycle-counter slice (`$reset[1:0] = *cyc_cnt[1:0]`) to select `$out[31:0]`
- **Known Stimulus Scope (`/alu_known_var`):**
  - Uses fixed 8-bit operands (`$var3[7:0] = 4`, `$var4[7:0] = 2`)
  - Computes `$add1`, `$sub1`, `$mul1[15:0]`, and `$div1`
  - Selects `$out1[7:0]` based on `$reset[1:0]` (`2'b00` selects `$add1`, etc.)
- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV `$reset`

## Waveform Observations

From the Makerchip waveform viewer:
- `clk` toggles periodically and `reset` asserts briefly near the start before returning to `0`
- Under `/alu_known_var`, `@0$add1 = 6`, `@0$sub1 = 2`, `@0$mul1 = 8`, and `@0$div1 = 2`, matching `4` and `2`
- Under `/alu_random_var`, `@0$add`, `@0$sub`, `@0$mul`, `@0$div`, and `@0$out` update across cycles as `$rand1`, `$rand2`, and `$reset` change

### 4.tl-verilog-alu-diagram-makerchip

<img width="1917" height="971" alt="alu_1" src="https://github.com/user-attachments/assets/4a824337-5171-4208-900a-46b233447f7e" />

# TL-Verilog ALU — Makerchip Diagram & Hierarchy

A structural view of the **TL-Verilog ALU** design inside the **Makerchip** IDE, showing the generated block hierarchy (`DIAGRAM` tab) alongside the source scopes (`\m5_TLV_version 1d: tl-x.org`, `\SV`, and `\TLV`).

## Hierarchy Overview

- **Top-Level (`/top`):** Exposes SystemVerilog/testbench hooks (`*reset`, `*passed`, `*failed`, `*cyc_cnt`) and contains `@0$reset`
- **Known-Input Scope (`/alu_known_var`):** Evaluates fixed 8-bit operands (`$var3`, `$var4`) at `@0` across `$add1`, `$sub1`, `$mul1`, and `$div1`, muxing into `$out1`
- **Random-Input Scope (`/alu_random_var`):** Samples randomized stimulus (`$r_rand1`, `$r_rand2` at `@-1` -> `$rand1`, `$rand2` -> `$var1`, `$var2` at `@0`), computes `$add`, `$sub`, `$mul`, and `$div`, and selects `$out`

## Diagram Observations

From the Makerchip **DIAGRAM** tab:
- Confirms pipeline stage separation between `@-1` random generation and `@0` ALU computation inside `/alu_random_var`
- Shows all four arithmetic paths converging into the output selection stage in both scopes
- Reflects a saved project state (`saved a few seconds ago`) with a warning badge on **LOG** (`!LOG`) to double-check before final sign-off

### 5.tl-verilog-mux-vector-makerchip

<img width="1917" height="972" alt="mux" src="https://github.com/user-attachments/assets/4176c3dc-e37d-4def-b88a-6189b50356d2" />

# TL-Verilog Multiplexer (Scalar & Vector) — Makerchip

Combinational **2:1 multiplexer** examples implemented in **TL-Verilog** (`\m5_TLV_version 1d: tl-x.org`) inside the **Makerchip** IDE, covering both single-bit and 4-bit vector signals with waveform verification.

## Overview

- **Scalar Mux (`/mux`):**
  - Inputs: `$in1 = 1`, `$in2 = 0`
  - Selection: `$out = ($reset == 0) ? $in1 : $in2;`
- **Vector Mux (`/mux_vector`):**
  - Inputs: `$in3[3:0] = 5`, `$in4[3:0] = 3`
  - Selection: `$out[3:0] = ($reset == 0) ? $in3[3:0] : $in4[3:0];`
- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV `$reset`

## Waveform Observations

From the Makerchip waveform viewer:
- `clk` toggles periodically and `reset` asserts briefly near the start before returning to `0`
- Under `/mux`, `@0$out` switches between `1` and `0` as `$reset` toggles
- Under `/mux_vector`, `@0$out` switches between `5` and `3` across simulation cycles matching the active reset condition

### 6.tl-verilog-counters-pipeline-makerchip

<img width="1915" height="976" alt="counter" src="https://github.com/user-attachments/assets/dcaf9075-912a-4336-8d6a-2b77282a4d26" />

# TL-Verilog Counters & Pipelined CPU — Makerchip

Sequential and pipelined hardware designs implemented in **TL-Verilog** (`\TLV`) inside the **Makerchip** IDE, covering multi-cycle counters, previous-cycle signal references (`>>1`, `>>2`), and pipeline stage alignment (`|cpu` at `@1` and `@2`).

## Overview

- **Top-Level Signals:** Connects `*reset` to `$reset`, captures `$count[1:0] = *cyc_cnt[1:0]`, and computes `$sum[2:0] = >>1$count[1:0] + >>2$count[1:0];`.
- **Counter (`/counter`):** 5-bit counter (`$counter[4:0]`) resetting to `0` on `*reset` and incrementing `>>1$counter[4:0] + 1`.
- **Up Counter (`/up_counter`):** 3-bit modulo/wrap counter (`$counter[2:0]`) wrapping to `0` after `6`, else `>>1$counter[2:0] + 1`.
- **Down Counter (`/down_counter`):** 3-bit countdown counter (`$counter[2:0]`) resetting/wrapping to `7` when `>>1$counter == 0`, else `>>1$counter[2:0] - 1`.
- **Up/Down Counter (`/up_down_counter`):** 4-bit counter (`$count[3:0]`) controlled by `$up_down = *cyc_cnt[4]` and reset logic.
- **Pipelined Datapath (`|cpu`):**
  - Stage `@1`: Generates `$valid = !*reset` and `$data[7:0] = 8'd10`.
  - Stage `@2`: Registers `$out_valid = $valid` and drives `$out[7:0] = $valid ? $data : 8'd0;`.

## Waveform Observations

- `clk` toggles periodically while `reset` remains deasserted across the inspected window.
- Counter scopes cycle through their expected sequences (`0..f` wrap with `*` saturation markers visible on `/counter`, `0..6` on `/up_counter`, and `7..0` / `6..0` on `/down_counter`).
- Under `|cpu`, `@1$valid = 1` and `@1$data = a` (`0xa` / `10`) propagate to `@2$out` (`a`) with `@2$out_valid` tracking the valid pulse.


### 7.tl-verilog-fibonacci-makerchip

<img width="1917" height="970" alt="fibonacci" src="https://github.com/user-attachments/assets/b78a241d-f2b8-437f-9fb7-92fdcafeead0" />

# TL-Verilog Fibonacci Generator — Makerchip

A sequential **Fibonacci sequence generator** implemented in **TL-Verilog** (`\m5_TLV_version 1d: tl-x.org`) inside the **Makerchip** IDE, leveraging previous-cycle pipe signal references (`>>1`, `>>2`) and SystemVerilog testbench hooks.

## Overview

- **Core Logic:** `$num[31:0] = $reset ? 1 : (>>1$num + >>2$num);`
- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV pipe signal `$reset`
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to finish before the cycle limit

## Waveform Observations

From the Makerchip waveform viewer:
- `clk` toggles periodically while `reset` asserts briefly at the beginning before returning to `0`
- `@0$num` progresses through the expected sequence in hexadecimal (`0`, `1`, `2`, `3`, `5`, `8`, `d`, `15`, `22`, `37`, `59`, `90`, `e9`, `179`, ...)

### 8.tl-verilog-pipelined-calc-makerchip

<img width="1917" height="977" alt="pipeling" src="https://github.com/user-attachments/assets/3eb5ca86-7d18-428f-8488-f46f20afa35b" />

# TL-Verilog 3-Stage Pipelined Calculator — Makerchip

A 3-stage pipelined arithmetic datapath (`|calc`) implemented in **TL-Verilog** (`\TLV`) inside the **Makerchip** IDE, paired with SystemVerilog (`\SV`) testbench hooks and waveform verification.

## Overview

- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV pipe signal `$reset`.
- **Pipeline Stage `@1`:** Computes squared operands `$a_sq[31:0] = 3'b001 * 3'b001;` (`1`) and `$b_sq[31:0] = 3'b010 * 3'b010;` (`4`).
- **Pipeline Stage `@2`:** Sums the squared terms into `$c_sq[31:0] = $a_sq + $b_sq;` (`5`).
- **Pipeline Stage `@3`:** Scales the sum by the low two bits of the cycle counter (`$c[16:0] = $c_sq * *cyc_cnt[1:0];`).
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to complete before the cycle limit.

## Waveform Observations

- `clk` toggles periodically while `reset` asserts briefly near the start before returning to `0`.
- Under `|calc`, `@1$a_sq = 1` and `@1$b_sq = 4`, feeding `@2$c_sq = 5`.
- `@3$c` cycles through `0`, `5`, `a`, and `f` as `*cyc_cnt[1:0]` increments (`0`, `1`, `2`, `3` times `5`).

### 9.tl-verilog-pipelined-alu-makerchip

<img width="1917" height="977" alt="alu_pipe" src="https://github.com/user-attachments/assets/2c3b13fa-e231-476f-aa3d-2ba166dfb671" />

# TL-Verilog Pipelined ALU — Makerchip

A 3-stage pipelined Arithmetic Logic Unit (`|alu`) implemented in **TL-Verilog** (`\TLV`) inside the **Makerchip** IDE, paired with SystemVerilog (`\SV`) testbench hooks and waveform verification.

## Overview

- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV pipe signal `$reset`.
- **Pipeline Stage `@0`:** Drives fixed 8-bit operands (`$var3[7:0] = 4`, `$var4[7:0] = 2`).
- **Pipeline Stage `@1`:** Computes `$add1[7:0]` (addition), `$sub1[7:0]` (subtraction), `$mul1[15:0]` (multiplication), and `$div1[7:0]` (division).
- **Pipeline Stage `@2`:** Captures `$reset[1:0] = *cyc_cnt[1:0]` and muxes the arithmetic results into `$out1[7:0]`.
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to complete before the cycle limit.

## Waveform Observations

- `clk` toggles periodically while `reset` asserts briefly near the start before returning to `0`.
- Under `|alu`, `@0$var3 = 4` and `@0$var4 = 2` feed `@1$add1 = 6`, `@1$sub1 = 2`, `@1$mul1 = 8`, and `@1$div1 = 2`.
- `@2$out1` cycles through the selected ALU results (`8`, `2`, `6`, `2`, ...) as `@2$reset` steps across cycles.

### 10.tl-verilog-pipelined-alu-diagram-makerchip

<img width="957" height="922" alt="alu_pipe_1" src="https://github.com/user-attachments/assets/aee1b993-a3ed-46f5-a20a-c91abef08393" />

# TL-Verilog Pipelined ALU — Makerchip Diagram & Routing

A structural view of the 3-stage pipelined Arithmetic Logic Unit (`|alu`) inside the **Makerchip** IDE, showing the generated **DIAGRAM** hierarchy, flop/stage crossings, and select-line routing.

## Hierarchy & Pipeline Overview

- **Top-Level (`/top`):** Exposes SystemVerilog/testbench hooks (`*reset`, `*passed`, `*failed`, `*cyc_cnt`) and contains `@0$reset`
- **Pipeline Stage `@0` (`|alu`):** Drives operand signals `$var3` and `$var4`
- **Pipeline Stage `@1` (`|alu`):** Computes `$sub1`, `$mul1`, `$div1`, and `$add1` from the registered operands
- **Pipeline Stage `@2` (`|alu`):** Registers all four operation outputs through pipeline flops (grey squares), applies `$reset` selection control, and drives `$out1`

## Diagram Observations

- Confirms clean 3-stage timing separation (`@0` -> `@1` -> `@2`) across all arithmetic paths
- Shows `$reset` feeding directly into the output selection stage at `@2`
- Complements the waveform capture in `alu_pipe.png` by verifying structural fan-out and flop alignment

### 11.tl-verilog-valid-pipelined-alu-makerchip

<img width="1916" height="970" alt="alu_valid" src="https://github.com/user-attachments/assets/69bf7dd1-e1b5-45b1-84cc-a81b22f39f93" />

# TL-Verilog Validity-Gated Pipelined ALU — Makerchip

A validity-gated (`?$valid`) pipelined calculator/ALU (`|calc`) implemented in **TL-Verilog** (`\TLV`) inside the **Makerchip** IDE, demonstrating stage-by-stage arithmetic, cycle-based muxing, and output gating on invalid cycles.

## Overview

- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV pipe signal `$reset`.
- **Validity Qualification (`?$valid`):** Gates execution inside `|calc` using `@0$valid`.
- **Stage `@0`:** Drives fixed 8-bit operands (`$var3[7:0] = 4`, `$var4[7:0] = 2`).
- **Stage `@1`:** Computes `$add1[7:0]`, `$sub1[7:0]`, `$mul1[15:0]`, and `$div1[7:0]`.
- **Stage `@2`:** Captures `$reset[1:0] = *cyc_cnt[1:0]` and muxes results into `$out1[7:0]`.
- **Stage `@3`:** Computes `$total_out[15:0]`, zeroing out when `!$valid` and otherwise selecting an operation based on `$reset[1:0]`.
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to complete before the cycle limit.

## Waveform Observations

- `clk` toggles periodically while `reset` asserts briefly near the start before returning to `0`.
- Whenever `@0$valid` is low, `@1$add1`, `@1$sub1`, `@1$mul1`, `@1$div1`, `@2$out1`, and `@3$total_out` drop to `0`.
- During valid windows, `@1` outputs `6`, `2`, `8`, and `2`, feeding `@2$out1` and `@3$total_out` across cycles.

### 12.tl-verilog-pipelined-fibonacci-makerchip

<img width="1917" height="970" alt="fib_pipe" src="https://github.com/user-attachments/assets/a2a34fd5-edd1-4ea8-a02b-929ae55b0ca5" />

# TL-Verilog Pipelined Fibonacci Generator — Makerchip

A pipelined **Fibonacci sequence generator** (`|fib`) implemented in **TL-Verilog** (`\m5_TLV_version 1d: tl-x.org`) inside the **Makerchip** IDE, aligning the recurrence inside pipeline stage `@1` with SystemVerilog testbench hooks.

## Overview

- **Pipeline Scope:** `|fib` at stage `@1`
- **Core Logic:** `$num[31:0] = *reset ? 1 : (>>1$num + >>2$num);`
- **Reset Wiring:** Connects SystemVerilog `*reset` to TLV pipe signal `$reset`
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` to finish before the cycle limit

## Waveform Observations

- `clk` toggles periodically while `reset` asserts briefly near the start before returning to `0`
- Under `|fib`, `@1$num` advances through the expected Fibonacci values in hexadecimal (`0`, `1`, `2`, `3`, `5`, `8`, `d`, `15`, `22`, `37`, `59`, `90`, `e9`, `179`, `3db`, `63d`, ...) with `*` markers visible where waveform display truncates/clips transitions


### DAY_4

### 1.riscv-immediate-formats-reference

<img width="1141" height="367" alt="instruction_type" src="https://github.com/user-attachments/assets/9812012d-37ab-4146-af62-2d3ee1eaf0a5" />

# RISC-V Immediate Formats Reference

A quick-reference diagram and breakdown showing how **RISC-V** immediate values are reconstructed from a 32-bit instruction word (`inst[31:0]`) across **I**, **S**, **B**, **U**, and **J** formats.

## Immediate Bit-Field Mapping

| Format | Width / Alignment | Reconstructed Bit Layout | Typical Instructions |
| :--- | :--- | :--- | :--- |
| **I-immediate** | 12-bit signed | `{{20{inst[31]}}, inst[30:25], inst[24:21], inst[20]}` | `ADDI`, `LW`, `JALR` |
| **S-immediate** | 12-bit signed | `{{20{inst[31]}}, inst[30:25], inst[11:8], inst[7]}` | `SB`, `SH`, `SW` |
| **B-immediate** | 13-bit signed (2-byte aligned) | `{{19{inst[31]}}, inst[7], inst[30:25], inst[11:8], 1'b0}` | `BEQ`, `BNE`, `BLT`, `BGE` |
| **U-immediate** | 32-bit (upper 20 bits) | `{inst[31], inst[30:20], inst[19:12], 12'b0}` | `LUI`, `AUIPC` |
| **J-immediate** | 21-bit signed (2-byte aligned) | `{{11{inst[31]}}, inst[19:12], inst[20], inst[30:25], inst[24:21], 1'b0}` | `JAL` |

## Key Takeaways

- **Sign extension:** `inst[31]` acts as the sign bit for immediate formats that require sign extension (`I`, `S`, `B`, `J`).
- **Branch/jump alignment:** `B` and `J` immediates append a trailing `0` bit because RISC-V instruction addresses are 2-byte aligned (even with the C extension).
- **Decoder reuse:** Keeping bit positions consistent across formats simplifies hardware immediate-generator multiplexers in RTL/TL-Verilog CPU cores.

### 2.riscv-instruction-formats-reference

<img width="1086" height="397" alt="instruction_formate" src="https://github.com/user-attachments/assets/acec1fe7-7276-4026-adfe-8e40bddeb78b" />

# RISC-V Instruction Formats Reference

A quick-reference encoding diagram and field breakdown for 32-bit **RISC-V** instructions across **R**, **I**, **S**, **B**, **U**, and **J** formats.

## Instruction Encoding Overview

| Format | `31..25` | `24..20` | `19..15` | `14..12` | `11..7` | `6..0` | Typical Use |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R-type** | `funct7` | `rs2` | `rs1` | `funct3` | `rd` | `opcode` | Register-to-register ALU ops |
| **I-type** | `imm[11:5]` | `imm[4:0]` | `rs1` | `funct3` | `rd` | `opcode` | ALU immediates, loads, `JALR` |
| **S-type** | `imm[11:5]` | `rs2` | `rs1` | `funct3` | `imm[4:0]` | `opcode` | Stores (`SB`, `SH`, `SW`) |
| **B-type** | `imm[12\|10:5]` | `rs2` | `rs1` | `funct3` | `imm[4:1\|11]` | `opcode` | Conditional branches |
| **U-type** | `imm[31:12]` | `imm[31:12]` | `imm[31:12]` | `imm[31:12]` | `rd` | `opcode` | Upper immediates (`LUI`, `AUIPC`) |
| **J-type** | `imm[20\|10:1\|11]` | `imm[19:12]` | `imm[19:12]` | `imm[19:12]` | `rd` | `opcode` | Unconditional jump (`JAL`) |

## Key Takeaways

- **Fixed control fields:** `opcode` (`[6:0]`), `rd` (`[11:7]`), `funct3` (`[14:12]`), `rs1` (`[19:15]`), and `rs2` (`[24:20]`) stay in consistent positions whenever present, simplifying decode logic.
- **Scrambled immediates:** `B-type` and `J-type` reorder immediate bits to keep `imm[31]` / sign placement and hardware muxing consistent across formats.
- **Companion to immediate layout:** Pair this encoding table with `instruction_type.png` when implementing instruction decoders or disassemblers.

### 3.tl-verilog-calc-memory-array-makerchip

<img width="1917" height="907" alt="calc" src="https://github.com/user-attachments/assets/d310d872-9e08-444c-8691-2834e6c59a00" />

# TL-Verilog Pipelined Calculator with Memory Array — Makerchip

A multi-stage **calculator** (`|calc`) with an integrated **memory array** (`/mem_array[7:0]`) implemented in **TL-Verilog** inside the **Makerchip** IDE, shown alongside the MYTH workshop lab index in the editor pane.

## Hierarchy & Pipeline Overview

- **Top-Level (`/top`):** Exposes testbench/control signals (`*reset`, `*passed`, `*failed`, `*cyc_cnt`)
- **Memory Array (`/mem_array[7:0]`):** 8-entry scratchpad with write enable (`$wr`) and stored `$value` staged across `@1` and `@2`
- **Stage `@0` (`|calc`):** Samples `$r_op`, `$reset`, and `$r_rand2`
- **Stage `@1` (`|calc`):** Decodes/prepares `$op`, `$valid`, `$reset_or_valid`, `$val1`, `$rand2`, and computes `$quot`, `$prod`, `$diff`, and `$sum`
- **Stage `@2` (`|calc`):** Selects/registers `$out` and `$mem` from the arithmetic and memory paths
- **Stages `@3`–`@4` (`|calc`):** Pipeline continuation/retiming stages for `$out` and `$mem`

## Diagram Observations

- Confirms cross-stage routing between `|calc` arithmetic units and `/mem_array[7:0]`
- Shows the **LOG** warning badge (`!LOG`) and unsaved editor buffer (`unsaved`), so double-check compiler warnings before final tagging
- Left pane references MYTH/RISC-V lab sections (such as `D5SK1`–`D5SK3` notes in the open tab), indicating this calculator lab sits as a precursor/companion to core exercises

### 4.tl-verilog-hex-calculator-viz-makerchip

<img width="1917" height="907" alt="calc_viz" src="https://github.com/user-attachments/assets/f24ac46c-a6e7-4ea0-855e-204483bb8c15" />

# TL-Verilog Hex Calculator (VIZ) — Makerchip

An interactive visualization snapshot of the **TL-V Hex Calculator** built during the MYTH workshop in **Makerchip**, pairing the `VIZ` pane with the `\m4_TLV_version 1d: tl-x.org` / `\SV` workshop template.

## Overview

- **Context:** MYTH workshop reference/configuration template in Makerchip (note: the header comments reference the `RISC-V_MYTH_Workshop` repository).
- **Calculator State (at cycle `40`):**
  - Memory register (`mem`): `76` (hex)
  - Active operation: subtraction (`-`) selected
  - Operands: `391` and `7` (hex)
  - Result (`=`): `38a` (hex)
  - Controls visible: `mem` and `recall` buttons alongside `+`, `-`, `*`, and `/`

## Visualization Observations

- Confirms end-to-end `VIZ` rendering at cycle `40` with memory retention and arithmetic output aligned.
- Pairs directly with the structural block diagram in `calc.png` to verify both datapath routing and UI readout.
- The editor shows a `!LOG` warning badge and `unsaved` buffer status, so verify compiler logs before committing final changes.

### 5.tl-verilog-calc-waveform-makerchip

<img width="1915" height="912" alt="calc_wv" src="https://github.com/user-attachments/assets/2fc574d3-0ad7-46cd-93e8-d7497b62fe5d" />

# TL-Verilog Calculator Waveform — Makerchip

A waveform verification snapshot for the multi-stage **TL-Verilog calculator** (`|calc`) inside the **Makerchip** IDE, paired with the MYTH workshop lab outline in the editor pane.

## Overview

- **Scopes Captured:** `|calc`, collapsible `/mem_array[*]`, testbench `|tb`, and SystemVerilog (`SV`) signals.
- **Stage `@0` Signals:** `$ANY`, `$dummy`, `$op`, `$rand1`, `$rand2`, and `$reset`.
- **Stage `@1` Signals:** `$diff`, `$prod`, `$quot`, `$reset_or_valid`, `$sum`, `$val1`, `$val2`, and `$valid`.
- **Stage `@2` Signals:** `$mem` and `$out`.

## Waveform Observations

- `clk` toggles periodically while `reset` asserts briefly near the start before returning to `0`.
- `@1$diff` shows sign-extended/negative values (`ffff_ffff`, `*fffe`, `*fff7`) during subtraction cycles, while `@1$sum` and `@1$prod` track active arithmetic updates.
- `@2$out` and `@2$mem` stay at `0` across early reset/initial cycles before advancing to `2` and `16` (hex/display values as shown in the capture).
- The editor shows a `!LOG` warning badge and `unsaved` buffer status, so double-check compiler warnings before final tagging.

### DAY_5


### 1.riscv-load-redirect-pipeline-reference

<img width="1152" height="407" alt="load_store_pipe" src="https://github.com/user-attachments/assets/a3806994-eee0-49c2-b864-0afb5503d705" />

# RISC-V Pipeline Hazards & Load/Branch Redirect Reference

A pipeline timing diagram illustrating a 5-stage execution model (**PC (`P`)**, **Dec (`D`)**, **Rd (`R`)**, **Exe (`E`)**, **Wr (`W`)**) with speculative instruction squashing and redirect recovery after a `load`.

## Pipeline & Timing Observations

- **Pipeline Stages:** `P` (PC/Fetch), `D` (Decode), `R` (Register Read), `E` (Execute), `W` (Writeback).
- **Executed Sequence:** `add a4,a3,a4`, `addi a3,a3,1`, and `load a2,a4,offset` proceed through their stages.
- **Squashed / Flushed Window:** The shaded band shows `add a0,a4,zero` and `ret` marked with blue `x` indicators as control/redirect takes effect from `load` (`E` -> redirected `E` arrow).
- **Replay / Recovery:** After the redirect, `add a0,a4,zero` and `ret` re-enter the pipeline cleanly from `P` onward.

### 2.riscv-alu-result-assignment-reference

<img width="1126" height="537" alt="result_stm" src="https://github.com/user-attachments/assets/e63918ab-3550-4b18-845c-26ae027f517d" />

# RISC-V ALU `$result` Assignment Reference

A quick-reference guide for computing `$result` across base RV32I arithmetic, logical, shift, comparison, upper-immediate, and jump-and-link instructions in a TL-Verilog/RTL RISC-V core.

## Instruction `$result` Formulas

### Immediate & Register Logical / Arithmetic
- **Logical (Immediate):** `ANDI` (`$src1_value & $imm`), `ORI` (`$src1_value | $imm`), `XORI` (`$src1_value ^ $imm`)
- **Arithmetic (Immediate):** `ADDI` (`$src1_value + $imm`)
- **Shifts (Immediate):** `SLLI` (`$src1_value << $imm[5:0]`), `SRLI` (`$src1_value >> $imm[5:0]`)
- **Logical (Register):** `AND` (`$src1_value & $src2_value`), `OR` (`$src1_value | $src2_value`), `XOR` (`$src1_value ^ $src2_value`)
- **Arithmetic (Register):** `ADD` (`$src1_value + $src2_value`), `SUB` (`$src1_value - $src2_value`)
- **Shifts (Register):** `SLL` (`$src1_value << $src2_value[4:0]`), `SRL` (`$src1_value >> $src2_value[4:0]`)

### Comparisons, Upper Immediates & Jumps
- **Unsigned Set-Less-Than:** `SLTU` (`$src1_value < $src2_value`), `SLTIU` (`$src1_value < $imm`)
- **Upper Immediates:** `LUI` (`{$imm[31:12], 12'b0}`), `AUIPC` (`$pc + $imm`)
- **Link Address:** `JAL` (`$pc + 4`), `JALR` (`$pc + 4`)

### Arithmetic Right Shifts & Signed Comparisons
- **Signed Set-Less-Than (`SLT` / `SLTI`):** Uses sign-bit equality checks (`$src1_value[31] == $src2_value[31]` / `$imm[31]`) to reuse intermediate unsigned results (`$sltu_rslt`, `$sltiu_rslt`) or fall back to `{31'b0, $src1_value[31]}`.
- **Arithmetic Right Shifts (`SRAI` / `SRA`):** Sign-extends `$src1_value` with `{32{$src1_value[31]}}` prior to shifting by `$imm[4:0]` or `$src2_value[4:0]`.

## Implementation Notes

- **Intermediate Signals:** Precompute and reuse `$sltu_rslt` and `$sltiu_rslt` to keep `SLT` and `SLTI` expressions clean and consistent with unsigned comparison hardware.
- **Shift Amounts:** Verify whether your core uses `RV32I` (`[4:0]` / `[5:0]` per slide notation) or `RV64I` shift-amount widths, and confirm signed-extension bit widths for `SRA`/`SRAI`.

### 3.tl-verilog-riscv-start-valid-makerchip

<img width="1917" height="971" alt="start_valid" src="https://github.com/user-attachments/assets/9f8b6fdf-6137-4886-872b-58cb5e4d318c" />

# TL-Verilog RISC-V Start & Valid Gating — Makerchip

A **RISC-V `|cpu`** lab snippet in **TL-Verilog** inside the **Makerchip** IDE, showing reset-to-start initialization and 3-cycle-delayed validity recirculation (`>>3$valid`) alongside waveform verification.

## Overview

- **Reset & Start Signals:** Connects `*reset` to `@0$reset` and drives `$start = !*reset;`.
- **Valid Recirculation:** Computes `$valid = $reset ? 0 : $start ? 1 : >>3$valid;` to gate valid instruction activity across cycles.
- **Simulation Termination:** Uses `*passed = *cyc_cnt > 40;` and `*failed = 1'b0;` (with the architectural check `|cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9)` commented out).
- **Scopes Present:** Collapsible `|cpu`, `|cpuviz`, and `SV` hierarchies in the waveform viewer.

## Waveform Observations

- `clk` toggles periodically while `reset` stays low across the visible window.
- Under `TLV`, `@0$start` and `@0$valid` reflect the gating transitions across simulation cycles.
- The editor shows a `!LOG` warning badge and `unsaved` buffer status, so verify compiler logs before final tagging.

### 4.tl-verilog-riscv-cpu-diagram-makerchip

<img width="1077" height="815" alt="riscv" src="https://github.com/user-attachments/assets/ac0c8171-b8f8-487a-9760-075f24e22150" />

# TL-Verilog RISC-V CPU Diagram — Makerchip

A structural block-diagram capture of a pipelined **RISC-V `|cpu`** core generated in the **Makerchip** IDE, showing instruction fetch, register file access, data memory operations, and multi-stage timing across `/top`.

## Hierarchy & Pipeline Overview

- Top-level hooks (`*reset`, `*passed`, `*failed`, `*cyc_cnt`) sit above `/top` and `|cpu`
- Instruction memory (`/imem[7:0]`) supplies instruction words at `@1` into `|cpu` decode/read logic
- Register file (`/xreg[31:0]`) reads source operands at `@1` and stages writeback value updates into `@2`
- Data memory (`/dmem[15:0]`) stages write enable (`$wr`) and stored `$value` across `@4` and `@5`
- Pipeline control/address/data bundles fan across `@0`, `@1`, `@2`, `@3`, and `@4` before committing to data memory

## Diagram Observations

- Separates instruction-side decode/register reads (`@0`–`@2`) from memory-side address/write staging (`@3`–`@5`)
- Confirms explicit flop crossings (grey squares) along read/write buses into `/xreg[31:0]` and `/dmem[15:0]`
- Serves as a clean architectural snapshot to pair with `start_valid.png` and `VIZ` / `WAVEFORM` captures.

### 5.tl-verilog-riscv-pipelined-cpu-makerchip

<img width="1917" height="912" alt="riscv_pipe" src="https://github.com/user-attachments/assets/77855e3c-e7a8-4df5-b3d2-5fb8db963a90" />

# TL-Verilog Pipelined RISC-V CPU — Makerchip

A structural **DIAGRAM** capture of a full pipelined **RISC-V `|cpu`** core inside the **Makerchip** IDE, paired with the MYTH workshop `\m4_TLV_version 1d: tl-x.org` / `\SV` template in the editor pane.

## Hierarchy & Pipeline Overview

- Top-level hierarchy `/top` wraps the `|cpu` pipeline and exposes testbench hooks (`*reset`, `*passed`, `*failed`, `*cyc_cnt`)
- Larger instruction memory `/imem[9:0]` compared to the earlier `/imem[7:0]` snapshot, supporting deeper programs
- Register file `/xreg[31:0]` handles operand reads and writeback updates across pipeline stages
- Data memory `/dmem[15:0]` manages load/store execution and memory staging near the bottom of the datapath
- Dense multi-stage decode, bypass, branch/redirect, and memory-control routing across the `|cpu` blocks

## Diagram Observations

- Shows a more complete, heavily interconnected datapath than `riscv.png`, consistent with later MYTH workshop stages (bypasses, branches, load/store, and jumps)
- The editor shows a `!LOG` warning badge and `unsaved` buffer status, so verify compiler logs and save your `.tlv` source before tagging a release

### 6.tl-verilog-riscv-cpu-viz-makerchip

<img width="1917" height="902" alt="riscv_viz" src="https://github.com/user-attachments/assets/ab2e080e-da2b-4f48-97a5-e352f4950501" />

# TL-Verilog RISC-V CPU Visualization (VIZ) — Makerchip

A **VIZ** capture of a **RISC-V** core inside the **Makerchip** IDE, paired with the MYTH workshop configuration (`M4_SLIDE_NUM` set to `100`, `m4+solution(M4_SLIDE_NUM)`, and `m4+cpu_viz(@4)`) in the editor pane.

## Overview

- **Configuration:** `M4_CALCULATOR` is commented out to select the RISC-V path, `M4_SLIDE_NUM` is defined as `100`, and `m4+cpu_viz(@4)` binds visualization to stage `@4`.
- **Visualization State (at cycle `0`):**
  - Left instruction stream lists binary machine words (`0`–`9` visible) with `->` pointing to the active instruction.
  - Center callout shows `r0 (0)` and `i[0]` markers.
  - Right tables display **Reg File** (`0: 0` through `31: 31`) and **Mini DMem** (`0: 0` through `31: 31`).

## Visualization Observations

- Confirms `VIZ` layout rendering across instruction memory, register file, and mini data memory at cycle `0`.
- Disassembled/decoded text glyphs on the left instructions show encoding/rendering artifacts in the screenshot, so verify against `WAVEFORM` and `DIAGRAM` captures.
- The editor shows a `!LOG` warning badge and `unsaved` buffer status, so double-check compiler logs and save your `.tlv` file before tagging a release.

### Conclusion
## Day 3 — Combinational & Sequential Foundations: Started with single-bit and vector primitives (inverter.png, ADDITION_Vector.png, mux.png), moved into arithmetic logic (alu.png, alu_1.png), and built sequential state using cycle-delayed pipe signals (>>1, >>2) across counters and Fibonacci generation (counter.png, fibonacci.png).

## Day 4 — Pipelining, Validity & Calculator Design: Introduced multi-stage pipeline alignment (pipeling.png, pipeling_2.png, alu_pipe.png, alu_pipe_1.png, fib_pipe.png), validity-gated execution (?$valid in alu_valid.png), and a multi-stage calculator integrated with an 8-entry memory array (/mem_array[7:0]), verified across block diagram, waveform, and interactive Hex Calculator VIZ views (calc.png, calc_wv.png, calc_viz.png).

## Day 5 — RISC-V Architecture & Pipelined Core: Mapped out RISC-V instruction encodings and immediate reconstruction (instruction_formate.png, instruction_type.png), ALU $result expressions (result_stm.png), and 5-stage pipeline hazard/redirect recovery (load_store_pipe.png), then brought it together in Makerchip with start/valid gating (start_valid.png), block diagrams of |cpu with /imem, /xreg, and /dmem (riscv.png, riscv_pipe.png), and VIZ inspection at cycle 0 (riscv_viz.png).

### RESULT

Over three days of hands-on work in **Makerchip** using **TL-Verilog**, this repository documents a complete learning progression from basic digital logic gates to a pipelined **RISC-V** processor core:

1. **RTL Fundamentals:** Built and verified combinational blocks (inverter, vector adder, scalar/vector multiplexers, ALU) and sequential circuits (counters and Fibonacci recurrence using `>>1` / `>>2` pipe signal references).
2. **Pipelining & Validity:** Transitioned designs into explicit multi-stage pipelines (`@0`–`@4`), applied validity gating (`?$valid`), and completed a pipelined Hex Calculator with an 8-entry memory array (`/mem_array[7:0]`), verified via **WAVEFORM**, **DIAGRAM**, and **VIZ**.
3. **RISC-V Core Concepts & Implementation:** Documented RV32I instruction formats, immediate decoders, ALU `$result` rules, and pipeline redirect/squash behavior, then implemented and inspected a pipelined `|cpu` core with instruction memory (`/imem`), register file (`/xreg[31:0]`), data memory (`/dmem[15:0]`), and start/valid recirculation (`>>3$valid`).

Together, these artifacts demonstrate how TL-Verilog simplifies timing-abstract pipeline design, hazard/validity control, and hardware verification—establishing a solid foundation for extending the RISC-V core with full RV32I instruction coverage, forwarding/bypasses, and automated pass/fail testbenches.
