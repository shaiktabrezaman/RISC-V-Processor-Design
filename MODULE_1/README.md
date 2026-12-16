# Module 1: Introduction to RISC-V ISA and GNU Compiler Toolchain

## Contents
1. [RISC-V basics](#1-risc-v-basics)
2. [From a C program to hardware](#2-from-a-c-program-to-hardware)
3. [GNU toolchain and Spike](#3-gnu-toolchain-and-spike)
4. [Number representation](#4-number-representation)
5. [Labs](#5-labs)
6. [Conclusion](#6-conclusion)

---

## 1. RISC-V basics

An **Instruction Set Architecture (ISA)** is the agreement between software and hardware. It lists the instructions a processor understands, the registers a program can use and how memory is accessed. The **microarchitecture** is the way a particular chip carries this out (pipeline, caches, execution units).

**RISC-V** is an open ISA based on reduced instruction set principles. Anyone can build a processor for it without paying an ISA licence fee. It is modular: a small base set, plus extensions as needed.

| Name | Meaning |
|---|---|
| `RV64I` | 64-bit base integer instructions |
| `M` | Multiply and divide |
| `A` | Atomic memory operations |
| `F` / `D` | Single / double precision floating point |
| `C` | 16-bit compressed instructions |

RV64I has 32 integer registers (`x0` to `x31`), each 64 bits wide. `x0` always reads as zero.

---

## 2. From a C program to hardware

Applications run on top of system software (the operating system), which runs on hardware. To execute a C program, it has to be translated step by step:

```text
C program -> Compiler -> Assembly -> Assembler -> Object file -> Linker -> Executable -> Processor / Simulator
```

The hardware that runs these instructions is designed separately:

```text
RTL -> Synthesis -> Gate-level netlist -> Physical design -> Chip
```
### What each stage does
 
1. **Preprocessor:** takes `.c` file and gives source with headers and macros expanded.
2. **Compiler:** takes expanded source and gives assembly (`.s`).
3. **Assembler:** takes assembly and gives object file (`.o`) with machine code.
4. **Linker:** takes object files and libraries and gives executable.
 
The operating system handles input and output and manages memory. The compiler turns a statement such as `sum += i` into instructions of the target ISA, and the assembler turns those into binary.

---

## 3. GNU toolchain and Spike

| Tool | Use |
|---|---|
| `gcc` | Compiles for the host machine |
| `riscv64-unknown-elf-gcc` | Cross-compiles for RISC-V |
| `riscv64-unknown-elf-objdump` | Shows the disassembly of a binary |
| `spike` | RISC-V ISA simulator |
| `pk` | Proxy kernel that supports the program inside Spike |

Compiler options used in the labs:

- `-O1` applies basic optimisation, while `-Ofast` optimises aggressively.
- `-mabi=lp64` makes `long` and pointers 64 bits.
- `-march=rv64i` targets the 64-bit base integer ISA.


### Native and cross compilation
 
A **native compiler** produces code for the machine it runs on. A **cross compiler** produces code for a different machine. Here the host computer cannot run RISC-V binaries directly, so Spike simulates a RISC-V processor.
 
`objdump -d` converts machine code back to assembly. Each line shows the address, the 32-bit instruction in hex and the assembly instruction. Addresses go up in steps of 4 because each instruction here is 4 bytes.

---
 
## 4. Number representation
 
A byte is 8 bits, a word is 32 bits and a doubleword is 64 bits. In a doubleword, bit 0 is the least significant bit and bit 63 is the most significant.
 
| Type | C type | Minimum | Maximum |
|---|---|---|---|
| Unsigned 64-bit | `unsigned long long int` | 0 | 2^64 - 1 = 18446744073709551615 |
| Signed 64-bit | `long long int` | -2^63 = -9223372036854775808 | 2^63 - 1 = 9223372036854775807 |
 
Signed numbers use **two's complement**: invert all the bits of the positive number and add 1. Bit 63 then indicates the sign, and the same adder works for addition and subtraction.
 
### Why two's complement
 
- There is only one representation of zero.
- Addition and subtraction use the same hardware.
- To get -5 in 8 bits: `00000101` is inverted to `11111010`, and adding 1 gives `11111011`.
 
### Range for n bits
 
- **Unsigned:** 0 to 2^n - 1 (8-bit: 0 to 255)
- **Signed:** -2^(n-1) to 2^(n-1) - 1 (8-bit: -128 to 127)
 
### Overflow
 
Overflow happens when a result does not fit in the available bits. Unsigned arithmetic in C wraps around. Signed overflow is undefined behaviour, so its result cannot be relied on. `pow()` returns a `double`, which cannot hold every large 64-bit integer exactly, so `<limits.h>` is the safer way to get the limits.

---

## 5. Labs

### Lab 1: Sum of 1 to N using GCC

`sum1ton.c`

```c
#include<stdio.h>

int main() {
    int i, sum = 0, n = 100;
    for(i=1;i<=n;++i){
        sum += i;
    }
    printf("Sum of Numbers from 1 to %d is %d\n",n,sum);
    return 0;
}
```

```bash
gcc sum1ton.c
./a.out
```

The program was written first with `n = 5`.

![Source code](01_sum_code.png)

Without `\n` in `printf`, the shell prompt appears on the same line as the output.

![Output without newline](02_gcc_n5.png)

After adding `\n`:

![Output with newline](03_gcc_n5_newline.png)

With `n = 10000`, the sum is 50005000.

![Output for n = 10000](04_gcc_n10000.png)

### Lab 2: Compile for RISC-V and check the disassembly

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

![RISC-V compilation](05_riscv_compile.png)

With `-O1`, `main` has **15 instructions** and still contains a countdown loop (`addiw`, `bnez`).

![Disassembly with O1](06_objdump_O1.png)

With `-Ofast`, `main` has **12 instructions** and the loop is removed. The compiler calculates 5050 itself (`0x1000 + 954` in register `a2`).

![Disassembly with Ofast](07_objdump_Ofast.png)

### Lab 3: Run and debug with Spike

```bash
spike pk sum1ton.o
spike -d pk sum1ton.o
```

![Spike output](08_spike_run.png)

Debugger commands used:

```text
until pc 0 100b0     # run up to the start of main
reg 0 a2             # read register a2 of core 0
reg 0 sp             # read the stack pointer
q                    # quit
```

Pressing Enter executes one instruction.

- `lui a2, 0x1` sets `a2` to `0x1000`.
- `lui a0, 0x21` sets `a0` to `0x21000`.
- `addi sp, sp, -16` moves `sp` from `0x3ffffffb50` to `0x3ffffffb40`, a change of 16 bytes.

![Spike debugging](09_spike_debug.png)

### Lab 4: Unsigned numbers

```c
unsigned long long int max = (unsigned long long int) (pow(2,64)-1);
```

![Unsigned program](10_unsigned_code.png)

![Unsigned maximum](11_unsigned_max.png)

| Expression | Output | Reason |
|---|---|---|
| `pow(2,64)-1` | 18446744073709551615 | Maximum value |
| `pow(2,127)-1` | 18446744073709551615 | Too large, so it stays at the maximum |
| `pow(2,10)-1` | 1023 | Within range |
| `pow(2,10) * -1` | 0 | Negative values cannot be stored as unsigned |

![Changing the power](12_unsigned_pow.png)

Storing `pow(2,10) * -1` in a signed `long long int` gives -1024.

![Negative values](13_negative.png)

### Lab 5: Signed numbers

![Signed program](14_signed_code.png)

![Signed outputs](15_signed_output.png)

| Code used | Maximum shown | Minimum shown |
|---|---|---|
| `(int)` cast with `pow(2,63)` or `pow(2,62)` | 2147483647 | -2147483648 |
| `(int)(pow(2,62)-1) * 2 + 1` | -1 (overflow) | -2147483648 |

**Observation:** these are the limits of a 32-bit `int`. The `(int)` cast cuts the value down before it is stored in the `long long int` variable.

To get the 64-bit limits, `<limits.h>` can be used:

```c
#include <stdio.h>
#include <limits.h>

int main() {
    printf("Maximum: %lld\n", LLONG_MAX);
    printf("Minimum: %lld\n", LLONG_MIN);
    return 0;
}
```
Compiled and run on Spike:

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o range.o range.c
spike pk range.o
```

![64-bit signed limits](16_signed_64bit_limits.png)

This gives the full 64-bit range: 9223372036854775807 to -9223372036854775808.

---

## 6. Conclusion

Module 1 introduced RISC-V and the path from a C program to hardware.

**Theory covered:**
- ISA and microarchitecture
- The RV64I base set and extensions 
- Compiling, assembling and linking, and native versus cross compilation
- 64-bit unsigned and signed numbers, two's complement and overflow

**Labs covered:**
- Compiled and ran a sum of 1 to N program using GCC
- Cross-compiled it for RISC-V and compared the `-O1` and `-Ofast` disassembly
- Ran and debugged it in Spike by checking register values
- Tested how powers, signs and type casting affect the values stored in unsigned and signed variables
