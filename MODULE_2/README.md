# Module 2: Application Binary Interface and Basic Verification Flow

## Contents
1. [Application Binary Interface](#1-application-binary-interface)
2. [Registers and calling convention](#2-registers-and-calling-convention)
3. [Memory and byte order](#3-memory-and-byte-order)
4. [Instructions and formats](#4-instructions-and-formats)
5. [Stack and function calls](#5-stack-and-function-calls)
6. [Verification flow](#6-verification-flow)
7. [Labs](#7-labs)
8. [Conclusion](#8-conclusion)

---

## 1. Application Binary Interface

A program does not use the hardware in any way it likes. It follows a set of rules so that code compiled separately, libraries and the operating system can all work together. This set of rules is the **Application Binary Interface (ABI)**. It is also called the *system call interface* when a program uses it to request services from the operating system.

```text
Application program
        |
Standard libraries  ----  API
        |
Operating system    ----  ABI
        |
ISA (user and system)
        |
RTL / hardware
```

- An **API** is what the programmer uses in source code, such as `printf()`.
- An **ABI** is what the compiled binary follows, such as which register holds an argument.
- The **ISA** has a *user* part, which applications can use directly, and a *system* (privileged) part meant for the operating system.

| ISA | ABI |
|---|---|
| Defines the instructions | Defines how software uses them |
| Defines the registers | Gives each register a role and a name |
| Example: RV64I | Example: LP64 |

The ABI also fixes the sizes of data types:

| ABI | `int` | `long` | Pointer | Used for |
|---|---|---|---|---|
| `lp64` | 32 bits | 64 bits | 64 bits | RV64 |
| `ilp32` | 32 bits | 32 bits | 32 bits | RV32 |

## 2. Registers and calling convention

RISC-V has 32 integer registers. The width of each is called **XLEN**: 32 bits in RV32 and 64 bits in RV64. A register number needs 5 bits, because 2^5 = 32.

| Register | ABI name | Role | Saved by |
|---|---|---|---|
| `x0` | `zero` | Always zero | - |
| `x1` | `ra` | Return address | Caller |
| `x2` | `sp` | Stack pointer | Callee |
| `x3` | `gp` | Global pointer | - |
| `x4` | `tp` | Thread pointer | - |
| `x5-x7` | `t0-t2` | Temporaries | Caller |
| `x8` | `s0` / `fp` | Saved register / frame pointer | Callee |
| `x9` | `s1` | Saved register | Callee |
| `x10-x11` | `a0-a1` | Arguments and return values | Caller |
| `x12-x17` | `a2-a7` | Arguments | Caller |
| `x18-x27` | `s2-s11` | Saved registers | Callee |
| `x28-x31` | `t3-t6` | Temporaries | Caller |

- **Caller-saved:** the called function may overwrite these. If the caller still needs a value, it saves it before the call.
- **Callee-saved:** if the called function changes these, it must restore them before returning.
- The first eight integer arguments go in `a0` to `a7`. Further arguments go on the stack.

  ![ABI register table](11_abi_register_table.png)

*Class slide: ABI register names and usage. Note: `t3-t6` are caller-saved; the slide shows "Callee".*

## 3. Memory and byte order

| Unit | Bits | Bytes |
|---|---|---|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

Data can be brought into a register in two ways: placed there directly, or kept in memory and loaded when needed. Memory is **byte addressable**, so each byte has its own address and neighbouring doublewords are 8 addresses apart (0, 8, 16, 24).

RISC-V is **little-endian**: the least significant byte is stored at the lowest address. For `0x1122334455667788`:

| Address offset | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Byte | 88 | 77 | 66 | 55 | 44 | 33 | 22 | 11 |

## 4. Instructions and formats

RISC-V is a **load-store architecture**. Arithmetic works only on registers, so data is loaded from memory, processed and stored back.

```asm
ld   x8, 16(x23)    # x8 = memory[x23 + 16]
add  x8, x24, x8    # x8 = x24 + x8
sd   x8, 8(x23)     # memory[x23 + 8] = x8
```

Base RISC-V instructions are 32 bits long, even in RV64. The fields are:

| Type | Used for | Example | Fields (bit 31 to bit 0) |
|---|---|---|---|
| R | Register to register | `add` | funct7, rs2, rs1, funct3, rd, opcode |
| I | Immediates and loads | `addi`, `ld` | imm[11:0], rs1, funct3, rd, opcode |
| S | Stores | `sd` | imm[11:5], rs2, rs1, funct3, imm[4:0], opcode |

- `opcode` (7 bits) identifies the group of instruction.
- `rd`, `rs1`, `rs2` (5 bits each) are the destination and source registers.
- `funct3` and `funct7` select the exact operation.
- A 12-bit signed immediate covers -2048 to 2047.

## 5. Stack and function calls

The **stack** is a region of memory used to hold return addresses, saved registers and local variables. It grows towards lower addresses, and `sp` stays 16-byte aligned.

```asm
addi sp, sp, -16    # make space
sd   ra, 8(sp)      # save return address
jal  ra, load       # call the function
ld   ra, 8(sp)      # restore return address
addi sp, sp, 16     # free the space
ret                 # return to the address in ra
```

`jal` stores the address of the next instruction in `ra` and jumps to the function.

## 6. Verification flow

Spike checks what a program does at the instruction level. **RTL simulation** runs the same program on a Verilog description of a CPU, here **PicoRV32**, which is a 32-bit core.

```text
C and assembly -> RISC-V compiler -> ELF -> objcopy -> HEX file
                                                          |
                              picorv32.v + testbench.v -> Icarus Verilog -> vvp -> output
```

| File / tool | Purpose |
|---|---|
| `picorv32.v` | CPU design |
| `testbench.v` | Gives clock and reset, loads the program into memory, shows output |
| `start.S`, `start.ld`, `riscv.ld` | Startup code and memory layout |
| `syscalls.c` | Low-level support for functions such as `printf` |
| `hex8tohex32.py` | Converts byte-wise HEX into 32-bit words |
| `iverilog`, `vvp` | Compile and run the simulation |

Since the core is 32-bit, the program is built with `-march=rv32im -mabi=ilp32`.

---

## 7. Labs

### Lab 1: C program calling an assembly function

`main()` in C calls `load()`, written in assembly, to add the numbers from 1 to 9.

![C program](01_c_program.png)

![Assembly function](02_load_asm.png)

| Register | Use in `load` |
|---|---|
| `a0` | First argument (0), later the return value |
| `a1` | Second argument (10) |
| `a2` | Loop limit |
| `a3` | Counter |
| `a4` | Running sum |

The loop adds the counter to the sum, increments it and repeats while `a3 < a2`.

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
spike pk 1to9_custom.o
```

Output: the sum is **45**.

![Compile and run](03_compile_run.png)

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

The disassembly of `main` shows `a0 = 0` and `a1 = 10` being set, followed by `jal ra, <load>`. The result returned in `a0` is moved to `a2` for `printf`.

![Disassembly](04_disassembly.png)

### Lab 2: Run the program on PicoRV32

```bash
cd riscv_workshop_collaterals/labs
ls -ltr
```

![Lab files](05_lab_files.png)

The script `rv32im.sh` compiles the code, creates the HEX files and runs the simulation.

![Script](06_rv32im_script.png)

```bash
chmod 777 rv32im.sh
./rv32im.sh
```

The value of `count` was changed between runs:

| Run | Output |
|---|---|
| 1 | Sum from 1 to 2 is 3 |
| 2 | Sum from 1 to 3 is 6 |

`TRAP` is printed when the core raises its trap signal, which here comes after the output, at the end of the run.

![Simulation run 1](07_sim_sum2.png)

![Simulation run 2](08_sim_sum3.png)

### Lab 3: Generated firmware files

`firmware.hex` stores the program byte by byte. Lines starting with `@` give the load address.

![firmware.hex](09_firmware_hex.png)

`firmware32.hex` holds the same program as 32-bit words, one per line, which the testbench loads into memory.

![firmware32.hex](10_firmware32_hex.png)

---

## 8. Conclusion

Module 2 showed how software follows the ABI to use a RISC-V processor.

**Theory covered:**
- API, ABI and ISA, and the `lp64` and `ilp32` data models
- The 32 registers, their ABI names and caller and callee saving
- Byte addressing, little-endian order and load-store instructions
- R, I and S instruction formats
- Stack usage, function calls and the RTL verification flow

**Labs covered:**
- Called an assembly function from a C program to add numbers from 1 to 9
- Ran it on Spike and checked the disassembly
- Ran the program on the PicoRV32 core using `rv32im.sh`
- Examined the generated `firmware.hex` and `firmware32.hex` files
