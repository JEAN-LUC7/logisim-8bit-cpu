# CYT-VX8 — 8-bit Processor in Logisim-evolution

An 8-bit processor (**CYT-VX8**) designed from scratch using **Logisim-evolution v3.8.0** as part of the Computer Architecture course at **CY TECH** (ING1 GI).

## Overview

This project implements a complete, functional 8-bit Harvard-architecture CPU following a **Fetch–Decode–Execute** cycle with 24-bit instructions. All core arithmetic, logic, comparison, and storage components are built from basic logic gates and D flip-flops—without relying on Logisim's predefined arithmetic blocks.

### Key Features

* **8-bit Arithmetic Logic Unit (`UAL`)**
  * **Arithmetic:** `ADD`, `SUB` (2's complement), with overflow/error detection (`LED`).
  * **Bitwise Logic:** `AND`, `OR`, `XOR`.
  * **Comparisons:** `EQUAL`, `DIFF`, `INF` (`<`), `SUP` (`>`).
  * **Shifts & Rotations (Bonus):** `LSL`, `LSR`, `ROL`, `ROR`.

* **Register File (`bancRegistre`)**
  * **7 general-purpose 8-bit registers** (`R1`–`R7`) built from 1-bit D Flip-Flop registers with Write Enable (`WE`).
  * **1 comparison flag register** (`RCMP`, 1-bit) storing the result of comparison instructions.

* **Instruction Decoder & Control Unit (`Decode`)**
  * Decodes 24-bit instructions into ALU operation codes, source/destination register selectors (`Rin1`, `Rin2`, `Rout`), immediate constants (`CNST`), and memory/jump control signals (`isSTOR`, `isnotJUMP`, `MUXLOADCNST`, `nop`).
  * Automatically injects a `NOP` (`0x000000`) when a jump is taken to flush the prefetched instruction.

* **Datapath & Memory (`main`)**
  * 8-bit Instruction Pointer (`IP`) with incrementer and jump multiplexer.
  * 24-bit Instruction Memory (`RAMcode` / ROM) and 8-bit Data RAM (256 addresses).
  * Real-time hexadecimal display of all general-purpose registers (`R1`–`R7`).

## Repository Structure

```text
logisim-8bit-cpu/
├── README.md                              # Project documentation
├── logisim_evolution_circuit.circ         # Main Logisim-evolution v3.8.0 circuit file
├── compile_asm_cyt-vx8.py                 # CYT-VX8 assembly compiler (optional / tools)
├── CYT-VX8_F24-6_M256-0_R6-2_L1.json      # ISA definition used by the compiler
├── img/                                   # Exported PNG schematics
│   ├── main_circuit.png
│   ├── REG_ALU_circuit.png
│   ├── Decode_circuit.png
│   └── comparemultiplexer_circuit.png
└── docs/                                  # Course lab specifications (PDF)
```

## Instruction Set Architecture (24-bit)

Each instruction is 24 bits wide, structured as:

```text
| Type (4b) | Operation (4b) | Rin1 (4b) | Rin2 / Imm (4b) | 0000 (4b) | Rout (4b) |
```

Only the instructions and subcircuits actually implemented in `logisim_evolution_circuit.circ` are listed below:

| Category | Mnemonic | Implemented Circuit(s) | Syntax | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Control** | `NOP` | `nop24bit`, `nop8bit` | `NOP` | No operation (`0x000000`), preserves all registers |
| **Arithmetic** | `ADD` | `add8bit`, `addmultbit`, `add1bit` | `ADD, Rin1, Rin2, Rout` | 8-bit addition (`Rout = Rin1 + Rin2`) |
| **Arithmetic** | `SUB` | `sous8bit` | `SUB, Rin1, Rin2, Rout` | 8-bit 2's complement subtraction (`Rout = Rin1 - Rin2`) |
| **Logic** | `AND` | `and8bit` | `AND, Rin1, Rin2, Rout` | 8-bit bitwise AND |
| **Logic** | `OR` | `or8bit` | `OR, Rin1, Rin2, Rout` | 8-bit bitwise OR |
| **Logic** | `XOR` | `xor8bit` | `XOR, Rin1, Rin2, Rout` | 8-bit bitwise XOR |
| **Comparison** | `CMP_EQ` | `equal8bit`, `equal1bit` | `CMP_EQ, Rin1, Rin2` | Sets `RCMP = 1` if `Rin1 == Rin2` |
| **Comparison** | `CMP_NE` | `dif8bit` | `CMP_NE, Rin1, Rin2` | Sets `RCMP = 1` if `Rin1 != Rin2` |
| **Comparison** | `CMP_LT` | `inf8bit`, `infmultbit`, `inf1bit` | `CMP_LT, Rin1, Rin2` | Sets `RCMP = 1` if `Rin1 < Rin2` |
| **Comparison** | `CMP_GT` | `sup8bit`, `supmultbit`, `sup1bit` | `CMP_GT, Rin1, Rin2` | Sets `RCMP = 1` if `Rin1 > Rin2` |
| **Shift / Rotate** | `LSL` | `lsl8bit` | `LSL, Rin1, Rout` | 1-bit logical shift left |
| **Shift / Rotate** | `LSR` | `lsr8bit` | `LSR, Rin1, Rout` | 1-bit logical shift right |
| **Shift / Rotate** | `ROL` | `rol8bit` | `ROL, Rin1, Rout` | 1-bit rotate left |
| **Shift / Rotate** | `ROR` | `ror8bit` | `ROR, Rin1, Rout` | 1-bit rotate right |
| **Memory & Imm.** | `CNST`, `LOAD` | `choiceAdressingRegister` | `CNST, XX, Rout` / `LOAD, XX, Rout` | Load 8-bit hex constant or value from Data RAM |
| **Memory & Imm.** | `STOR` | `STORverif` | `STOR, Rin1, XX` | Store register `Rin1` into Data RAM at hex address `XX` |
| **Branching** | `JMP`, `JEQ`, `JNE` | `NOTJUMPverif` | `JMP, XX` / `JEQ, XX` / `JNE, XX` | Unconditional and conditional jumps to hex address `XX` based on `RCMP` |

## Writing & Running Assembly Code

You can write programs in CYT-VX8 assembly, compile them into Logisim-compatible hexadecimal bytecode using the provided Python assembler, and load them into the processor's instruction memory.

### 1. Write an Assembly Program (`.cyt`)

Create a text file (e.g., `program.cyt`). Arguments are comma-separated, comments start with `#`, and constants/addresses are written in **hexadecimal** (`00`–`FF`):

```text
# Example: load two constants, add them, and store the result in Data RAM
CNST, 05, R1
CNST, 03, R2
ADD, R1, R2, R3
STOR, R3, 00
```

> **Note:** You do not need to add an initial `NOP` at address `0x00`—the Python compiler automatically prepends a `NOP` at `0x00` so execution starts cleanly at `0x01`.

### 2. Compile to Logisim Bytecode

Make sure `compile_asm_cyt-vx8.py` and `CYT-VX8_F24-6_M256-0_R6-2_L1.json` are in the same directory, then run:

```bash
python3 compile_asm_cyt-vx8.py program.cyt program.hex
```

The script displays the compiled instruction table (address, 24-bit hex opcode, and source line) and generates `program.hex` formatted with Logisim's `v2.0 raw` header.

### 3. Load and Run in Logisim-evolution

1. Open `logisim_evolution_circuit.circ` in **Logisim-evolution v3.8.0**.
2. Select the **`main`** circuit in the left panel.
3. Right-click the **`RAMcode`** ROM component and choose **Load Image...**, then select your generated `program.hex` file.
4. Reset the simulation with **`Ctrl + R`** (*Simulate → Reset Simulation*).
5. Step through the program clock-by-clock with **`Ctrl + T`** (*Tick Once*), or run continuously with **`Ctrl + K`** (*Auto-Tick Enabled*).

## Schematics

### Main Datapath (`main`)
![Main Datapath](img/main_circuit.png)

### Register File & ALU (`REG_ALU`)
![Register File and ALU](img/REG_ALU_circuit.png)

### Instruction Decoder (`Decode`)
![Instruction Decoder](img/Decode_circuit.png)

### Comparison Multiplexer (`comparemultiplexer`)
![Comparison Multiplexer](img/comparemultiplexer_circuit.png)

## Authors

* **Jean-Luc Maslanka**

Developed at **CY TECH** — ING1 GI.