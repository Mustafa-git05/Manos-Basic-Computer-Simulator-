<h1 align="center">Mano's Basic Computer Simulator</h1>

<p align="center">
  <b>Run machine code on Mano's Basic Computer and watch every clock cycle from the command line.</b><br>
  Python 3 | No libraries to install | Cycle and instruction stepping | Built-in profiler
</p>

---

## What it does

The simulator models the Basic Computer from M. Morris Mano's *Computer System Architecture*. It loads a program and its data from two text files, then runs them one clock cycle, one instruction, or one whole program at a time.

- **Shows every micro-operation.** Each cycle prints the instruction in hand, the register transfer taking place and what it changed.
- **Covers all 7 memory-reference and 12 register-reference instructions**, with direct and indirect addressing.
- **Lets you look inside.** Print any register, flag or memory address between steps.
- **Profiles the program.** Reports total cycles, instructions, average cycles per instruction (CPI) and memory reads and writes.

## Quick start

You need Python 3.6 or newer. Keep the code, `program.txt` and `data.txt` in the same folder, then run:

```
python "Manos Basic Computer Simmulator Code.py"
```

Type `run` to execute the sample program, then `show all` to see the registers.

## Commands

| Command | What it does |
|---|---|
| `next_cycle` | Executes one clock cycle |
| `fast_cycle N` | Executes N clock cycles |
| `next_inst` | Executes one instruction, or finishes the current one |
| `fast_inst N` | Executes N instructions |
| `run` | Executes until `HLT` |
| `show_reg_name AC` | Shows one register: `AC`, `DR`, `AR`, `IR`, `PC` or `TR` |
| `show mem 0x110` | Shows one memory address |
| `show mem 0x110 5` | Shows 5 addresses, starting at `0x110` |
| `show all` | Shows every register and flag |
| `show profiler` | Shows cycles, instructions, CPI and memory accesses |
| `end` | Closes the simulator |

Addresses can be written in hex with `0x`, or in decimal.

## Example

This is what `next_inst` prints for `0x1110`, which adds the value at address `0x110` to the accumulator:

```
Instruction in hand: N/A
Micro operation in hand T 0 : AR<- PC
Changed: AR
Instruction in hand: 0x1110
Micro operation in hand T 1 : IR <- M[AR], PC <- PC+1
Changed: IR and PC
Instruction in hand: 0x1110
Micro operation in hand T 2 : D0, …, D7 ← Decode IR(12-14), AR ← IR(0-11), I ← IR(15)
Changed: opp_code and AR and I flag
Instruction in hand: 0x1110
Micro operation in hand T 3 : (direct addressing) No operation
Changed: SC
Instruction in hand: 0x1110
Micro operation in hand T 4 : DR <- M[AR]
Changed: DR and SC
Instruction in hand: 0x1110
Micro operation in hand T 5 : AC <- AC + DR, E <- Cout, SC <- 0
Changed: AC and E flag and SC
```

## How an instruction runs

Every instruction starts with the same three cycles. What happens next depends on its type.

```mermaid
flowchart LR
    T0["T0<br/>AR ← PC"] --> T1["T1<br/>IR ← M, PC + 1"]
    T1 --> T2["T2<br/>Decode IR"]
    T2 --> D{"Opcode"}
    D -- "0 to 6" --> M3["T3<br/>Find address"]
    M3 --> M4["T4 to T6<br/>Use memory"]
    D -- "7" --> R3["T3<br/>Use registers"]
```

### Registers and flags

| Name | Size | Role |
|---|---|---|
| `AR` | 12 bits | Address register |
| `PC` | 12 bits | Program counter |
| `DR` | 16 bits | Data register |
| `AC` | 16 bits | Accumulator |
| `IR` | 16 bits | Instruction register |
| `TR` | 16 bits | Temporary register, not used by these instructions |
| `E` | 1 bit | Carry flag |
| `I` | 1 bit | Indirect addressing flag |
| `S` | 1 bit | Start/stop flag, cleared by `HLT` |

## Instruction set

### Memory-reference instructions

Replace `xxx` with the address. In indirect mode, that address holds the address of the data.

| Instruction | Direct | Indirect | Cycles | Operation |
|---|---|---|---|---|
| `AND` | `0xxx` | `8xxx` | 6 | AC ← AC AND memory |
| `ADD` | `1xxx` | `9xxx` | 6 | AC ← AC + memory, carry goes to E |
| `LDA` | `2xxx` | `Axxx` | 6 | AC ← memory |
| `STA` | `3xxx` | `Bxxx` | 5 | Memory ← AC |
| `BUN` | `4xxx` | `Cxxx` | 5 | Jump to the address |
| `BSA` | `5xxx` | `Dxxx` | 6 | Save the return address, then jump |
| `ISZ` | `6xxx` | `Exxx` | 7 | Add 1 to memory, skip the next instruction if it becomes 0 |

### Register-reference instructions

Each one takes 4 cycles.

| Code | Instruction | Operation | Code | Instruction | Operation |
|---|---|---|---|---|---|
| `7800` | `CLA` | Clear AC | `7020` | `INC` | Add 1 to AC |
| `7400` | `CLE` | Clear E | `7010` | `SPA` | Skip if AC is positive |
| `7200` | `CMA` | Complement AC | `7008` | `SNA` | Skip if AC is negative |
| `7100` | `CME` | Complement E | `7004` | `SZA` | Skip if AC is zero |
| `7080` | `CIR` | Rotate AC and E right | `7002` | `SZE` | Skip if E is zero |
| `7040` | `CIL` | Rotate AC and E left | `7001` | `HLT` | Stop |

Input and output instructions (`Fxxx`) are recognised but not supported, so the simulator skips them.

## Writing your own program

Both files use one `address value` pair per line, in hex. Empty lines and lines starting with `#` are ignored. Execution starts at the first address in `program.txt`, and the program should end with `HLT` (`0x7001`).

The sample program adds numbers from memory and stores the results:

| Address | Code | Instruction | Result |
|---|---|---|---|
| `0x100` | `0x7800` | `CLA` | AC = `0x0000` |
| `0x101` | `0x1110` | `ADD 110` | AC = `0x000A` |
| `0x102` | `0x3111` | `STA 111` | M[111] = `0x000A` |
| `0x103` | `0x1112` | `ADD 112` | AC = `0x000D` |
| `0x104` | `0x1111` | `ADD 111` | AC = `0x0017` |
| `0x105` | `0x3113` | `STA 113` | M[113] = `0x0017` |
| `0x106` | `0x7020` | `INC` | AC = `0x0018` |
| `0x107` | `0x3112` | `STA 112` | M[112] = `0x0018` |
| `0x108` | `0x1113` | `ADD 113` | AC = `0x002F` |
| `0x109` | `0x7001` | `HLT` | Stop |

The profiler reports:

| Cycles | Instructions | CPI | Memory reads and writes |
|---|---|---|---|
| 51 | 10 | 5.1 | 7 |

Memory reads and writes count data accesses only, not the instruction fetches.

## Files

| File | Contents |
|---|---|
| `Manos Basic Computer Simmulator Code.py` | The simulator |
| `program.txt` | Sample program |
| `data.txt` | Sample data |
