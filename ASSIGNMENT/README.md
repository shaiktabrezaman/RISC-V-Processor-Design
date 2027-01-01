# Assignment – 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

**My Student ID:** 24EG104C52  
 
| | |
|---|---|
| **Student ID** | 10452 |
| **Tool** | Makerchip |
| **Language** | TL-Verilog |
| **Operation** | Y = (A − B) × C |
| **Pipeline depth** | 3 stages |
| **Valid condition** | Input accepted every clock cycle |
| **Expected output** | 312 (`0x0138`) |
 
---
 
## 1. Objective
 
My objective in this assignment is to design and simulate a personalized pipelined arithmetic circuit in TL-Verilog. The operands, arithmetic operation, pipeline depth and valid-control condition are all derived from my Student ID. I also verify that the data and valid signals stay aligned as they move through the pipeline.
 
---
 
## 2. Student ID and Operand Calculation
 
From my roll number **24EG104C52**, I considered the 5 digits **10452**, written as d₁d₂d₃d₄d₅:
 
| d₁ | d₂ | d₃ | d₄ | d₅ |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 4 | 5 | 2 |
 
| Operand | Rule | Calculation | Value |
|---|---|---|---:|
| A | 10d₁ + d₂ | (10 × 1) + 0 | **10** |
| B | d₃ | 4 | **4** |
| C | 10d₄ + d₅ | (10 × 5) + 2 | **52** |
| D | d₁ + d₂ + d₃ + d₄ + d₅ | 1 + 0 + 4 + 5 + 2 | **12** |
 
D is derived as the assignment requires, but my assigned operation does not use it, so it does not appear in the code.
 
---
 
## 3. Selection of Arithmetic Operation
 
The operation depends on the **last digit** of the Student ID, which is **2**. Digits 2 and 3 correspond to:
 
$$Y = (A - B) \times C$$
 
---
 
## 4. Determination of Pipeline Depth
 
The pipeline depth depends on the **second-last digit**, which is **5**. Digits 3, 4 and 5 require a **three-stage pipeline**.
 
---
 
## 5. Valid-Control Condition
 
The valid condition depends on the **first digit**, which is **1**. Digits 0, 1 and 2 require input data to be **accepted every clock cycle**.
 
I therefore tie the input valid signal high:
 
```
$valid_in = 1'b1;
```
 
The valid signal is delayed along with the data:
 
```
valid_in → valid_s1 → valid_s2 → valid_out
```
 
The output `Y` is meaningful only when `valid_out = 1`.
 
---
 
## 6. Manual Calculation of Expected Output
 
$$Y = (A - B) \times C$$
 
$$Y = (10 - 4) \times 52$$
 
$$Y = 6 \times 52 = 312$$
 
| Quantity | Decimal | Hexadecimal | Binary |
|---|---:|---:|---|
| difference | 6 | `0x06` | `0000 0110` |
| C | 52 | `0x34` | `0011 0100` |
| Y | 312 | `0x0138` | `0000 0001 0011 1000` |
 
---
 
## 7. Three-Stage Pipeline Architecture
 
The inputs are defined at `@0`, and the three pipeline stages are `@1`, `@2` and `@3`.
 
```text
   @0  INPUT              A = 10      B = 4      C = 52      valid_in = 1
                             |          |           |              |
                             v          v           |              v
   @1  STAGE 1            difference = A - B = 6    |          valid_s1
       (Subtraction)              |                 |              |
                                  v                 v              v
   @2  STAGE 2            difference_s2 = 6     C_s2 = 52      valid_s2
       (Transfer)                 |                 |              |
                                  v                 v              v
   @3  STAGE 3              Y = difference_s2 * C_s2 = 312     valid_out
       (Multiplication)
```
 
| Stage | Function | Data produced | Valid signal |
|---|---|---|---|
| `@1` | Subtraction | `$difference` = 10 − 4 = 6 | `$valid_s1` |
| `@2` | Transfer of operands | `$difference_s2` = 6, `$C_s2` = 52 | `$valid_s2` |
| `@3` | Multiplication | `$Y` = 6 × 52 = 312 | `$valid_out` |
 
In TL-Verilog, a signal that is used in a later stage is automatically staged through flip-flops. For example, `$C` is created at `@0` and used at `@2`, so the tool carries it across two stage boundaries without any explicit register code.
 
---
 
## 8. Complete TL-Verilog Source Code
 
```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   
   // ============================================
   // Welcome, new visitors! Try the "Learn" menu.
   // ============================================
   
   //use(m5-1.0)   /// uncomment to use M5 macro library.
\SV
   // Macro providing required top-level module definition, random
   // stimulus support, and Verilator config.
   m5_makerchip_module   // (Expanded in Nav-TLV view.)
\TLV
   // Connect SV inputs to TLV pipesignals.
   
\TLV
   |calc
      // INPUT
      @0
         // Student ID: 10452
         // A = 10, B = 4, C = 52
 
         $A[7:0] = 8'd10;
         $B[7:0] = 8'd4;
         $C[7:0] = 8'd52;
 
         // Accept input every cycle
         $valid_in = 1'b1;
 
      // STAGE 1: SUBTRACTION
      @1
         $difference[7:0] = $A - $B;
         $valid_s1 = $valid_in;
 
      // STAGE 2: PIPELINE REGISTER
      @2
         $difference_s2[7:0] = $difference;
         $C_s2[7:0] = $C;
 
         $valid_s2 = $valid_s1;
 
      // STAGE 3: MULTIPLICATION
      @3
         $Y[15:0] = $difference_s2 * $C_s2;
         $valid_out = $valid_s2;
 
 
   //...
 
   // Assert these to end simulation (before the cycle limit).
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```
 
---
 
## 9. Signal Widths
 
| Signal | Stage | Width | Purpose |
|---|:---:|---:|---|
| `$A`, `$B`, `$C` | `@0` | 8 bits | Input operands |
| `$valid_in` | `@0` | 1 bit | Input valid |
| `$difference` | `@1` | 8 bits | Result of A − B |
| `$valid_s1` | `@1` | 1 bit | Stage 1 valid |
| `$difference_s2` | `@2` | 8 bits | Staged difference |
| `$C_s2` | `@2` | 8 bits | Staged multiplier |
| `$valid_s2` | `@2` | 1 bit | Stage 2 valid |
| `$Y` | `@3` | 16 bits | Final product |
| `$valid_out` | `@3` | 1 bit | Output valid |
 
**Overflow check:** The product of two 8-bit unsigned numbers is at most 255 × 255 = 65025, which fits in 16 bits. The subtraction is unsigned, so this 8-bit difference is correct when A ≥ B. That holds for my operands (10 ≥ 4).
 
---
 
## 10. Makerchip Simulation and Screenshots
 
I entered the code in Makerchip, simulated it, and examined the pipeline diagram and waveform.
 
### 10.1 Pipeline Diagram
 
![Makerchip Pipeline Diagram](ASSIGNMENT/makerchip_diagram.png)
 
The diagram shows the `|calc` pipeline divided into `@0`, `@1`, `@2` and `@3`. `$A` and `$B` feed `$difference` in `@1`. `$difference_s2` and `$C_s2` appear in `@2`, and both feed `$Y` in `@3`. The valid chain runs along the bottom from `$valid_in` to `$valid_out`. The grey boxes show where signals are staged from one pipeline stage to the next.
 
### 10.2 Waveform
 
![Makerchip Waveform](ASSIGNMENT/makerchip_waveform.png)
 
The waveform displays values in hexadecimal. It shows `$A` = `a`, `$B` = `4`, `$C` = `34`, `$difference` = `6` and `$Y` = `138`. The valid signals go high one after another, and `$Y` takes its final value as `$valid_out` rises.
 
### 10.3 TL-Verilog Source Code
 
![TL-Verilog Source Code](ASSIGNMENT/makerchip_source_code.png)
 
The editor view shows my implementation, with the input stage at `@0` followed by subtraction, transfer and multiplication in `@1` to `@3`.
 
---
 
## 11. Waveform Explanation and Simulation Result
 
| Signal | Waveform (hex) | Decimal | Matches theory |
|---|---:|---:|:---:|
| `$A` | `a` | 10 | Yes |
| `$B` | `4` | 4 | Yes |
| `$C` | `34` | 52 | Yes |
| `$difference` | `6` | 6 | Yes |
| `$difference_s2` | `6` | 6 | Yes |
| `$C_s2` | `34` | 52 | Yes |
| `$Y` | `138` | 312 | Yes |
| `$valid_out` | `1` | 1 | Yes |
 
- **Inputs:** `$A`, `$B`, `$C` and `$valid_in` are constant for the whole simulation.
- **Stage 1:** `$difference` changes from 0 to 6, and `$valid_s1` goes high.
- **Stage 2:** One cycle later, `$difference_s2` becomes 6, `$C_s2` becomes `0x34`, and `$valid_s2` goes high.
- **Stage 3:** One cycle after that, `$Y` becomes `0x138`, and `$valid_out` goes high.
 
The pipeline fills while `reset` is still high, because my design does not use the reset signal. The results remain unchanged after `reset` goes low.
 
The simulated result, `0x0138` = (1 × 256) + (3 × 16) + 8 = **312**, matches my manual calculation.
 
---
 
## 12. Cycle-by-Cycle Data and Valid Propagation
 
T0 is the first cycle shown in the waveform (cycle −5 on its time axis). A dash means that valid data has not yet reached that stage.
 
| Cycle | Waveform cycle | `valid_in` | Stage 1: `difference` / `valid_s1` | Stage 2: `difference_s2`, `C_s2` / `valid_s2` | Stage 3: `Y` / `valid_out` |
|:---:|:---:|:---:|:---:|:---:|:---:|
| T0 | −5 | 1 | — / 0 | — / 0 | — / 0 |
| T1 | −4 | 1 | 6 / 1 | — / 0 | — / 0 |
| T2 | −3 | 1 | 6 / 1 | 6, 52 / 1 | — / 0 |
| T3 | −2 | 1 | 6 / 1 | 6, 52 / 1 | **312 / 1** |
| T4 onwards | −1 onwards | 1 | 6 / 1 | 6, 52 / 1 | **312 / 1** |
 
### Latency and Throughput
 
- **Latency:** 3 clock cycles. An input presented at `@0` in cycle T0 produces its output at `@3` in cycle T3.
- **Throughput:** 1 result per clock cycle once the pipeline is full, since a new input is accepted every cycle.
 
Because my inputs are constant, every transaction produces the same value, 312. The successive results are therefore not visually distinguishable in the waveform. The one-per-cycle throughput follows from the pipeline structure and the continuously high valid signals.
 
---
 
## 13. Justification of Pipeline Partitioning
 
The operation (A − B) × C has two arithmetic steps with a fixed order, and my Student ID requires three stages. I partitioned it as follows:
 
1. **Subtraction in Stage 1**, because the multiplication depends on its result.
2. **Transfer in Stage 2**, where the difference and C move forward together. This provides the third stage required by the assignment.
3. **Multiplication in Stage 3**, which keeps the multiplier in a separate stage from the subtractor.
 
Separating the subtractor from the multiplier shortens the combinational path compared with doing both in one cycle. Stage 2 performs no arithmetic, so it adds one cycle of latency. I did not run timing analysis, so I do not claim a measured clock-speed improvement.
 
The difference, C and the valid bit are delayed consistently, so each output uses operands from the same input transaction, and `valid_out` arrives together with it.
 
---
 
## 14. Conclusion
 
I designed a three-stage pipelined circuit in TL-Verilog for **Y = (A − B) × C**, using operands derived from my Student ID **10452** (A = 10, B = 4, C = 52, D = 12). The design accepts input every clock cycle and carries a valid signal through all stages.
 
The Makerchip waveform shows `Y = 0x0138` (312) with `valid_out = 1`, which matches the manual calculation. Through this assignment, I learned how TL-Verilog stages signals across a pipeline and why data and valid signals must remain aligned.
 
