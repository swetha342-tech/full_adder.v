
# Full Adder using Verilog HDL

## 📌 Project Overview

This project implements a **1-bit Full Adder** using Verilog Hardware Description Language (HDL).

A Full Adder is a combinational logic circuit that adds three single-bit binary inputs and generates two outputs: **Sum** and **Carry-out**.

The design is simulated and verified entirely using **EDA Playground**, with waveform analysis using **EPWave**.

## 🎯 Objectives

- Understand the working principle of a Full Adder.
- Implement combinational logic using Verilog HDL.
- Understand XOR, AND, and OR operations.
- Develop a Verilog testbench.
- Verify all eight possible input combinations.
- Analyze simulation waveforms using EPWave.

## 🧠 Theory

A Full Adder has three inputs and two outputs.

**Inputs:**
- `a` – First binary input.
- `b` – Second binary input.
- `cin` – Carry input from the previous stage.

**Outputs:**
- `sum` – Sum output.
- `cout` – Carry output.

### Boolean Expressions

**Sum:**

`Sum = A XOR B XOR Cin`

**Carry-out:**

`Cout = (A AND B) OR (A AND Cin) OR (B AND Cin)`

## 📊 Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

## 💻 RTL Design

**File: `full_adder.v`**

```verilog
module full_adder (
    input a,
    input b,
    input cin,
    output sum,
    output cout
);

assign sum  = a ^ b ^ cin;
assign cout = (a & b) | (a & cin) | (b & cin);

endmodule
```

## 🧪 Testbench

**File: `tb_full_adder.v`**

```verilog
`timescale 1ns/1ps

module tb_full_adder;

reg a, b, cin;
wire sum, cout;

full_adder dut (
    .a(a),
    .b(b),
    .cin(cin),
    .sum(sum),
    .cout(cout)
);

initial begin
    $dumpfile("full_adder.vcd");
    $dumpvars(0, tb_full_adder);

    $monitor("time=%0t | a=%b | b=%b | cin=%b | sum=%b | cout=%b",
             $time, a, b, cin, sum, cout);

    a=0; b=0; cin=0; #10;
    a=0; b=0; cin=1; #10;
    a=0; b=1; cin=0; #10;
    a=0; b=1; cin=1; #10;
    a=1; b=0; cin=0; #10;
    a=1; b=0; cin=1; #10;
    a=1; b=1; cin=0; #10;
    a=1; b=1; cin=1; #10;

    $finish;
end

endmodule
```

## 🛠️ Tools Used

- **HDL:** Verilog
- **Platform:** EDA Playground
- **Simulator:** Icarus Verilog
- **Waveform Viewer:** EPWave

## ▶️ How to Run

1. Open [EDA Playground](https://www.edaplayground.com/).
2. Select Verilog as the language.
3. Select Icarus Verilog as the simulator.
4. Paste the RTL code into the Design pane.
5. Paste the testbench into the Testbench pane.
6. Enable **Open EPWave after run**.
7. Click **Run**.
8. Open EPWave and inspect the input and output waveforms.

## 📈 Expected Simulation Output

```text
time=0  | a=0 | b=0 | cin=0 | sum=0 | cout=0
time=10 | a=0 | b=0 | cin=1 | sum=1 | cout=0
time=20 | a=0 | b=1 | cin=0 | sum=1 | cout=0
time=30 | a=0 | b=1 | cin=1 | sum=0 | cout=1
time=40 | a=1 | b=0 | cin=0 | sum=1 | cout=0
time=50 | a=1 | b=0 | cin=1 | sum=0 | cout=1
time=60 | a=1 | b=1 | cin=0 | sum=0 | cout=1
time=70 | a=1 | b=1 | cin=1 | sum=1 | cout=1
```

## 📉 Waveform Analysis

The EPWave waveform should show:

- `sum` is HIGH when an odd number of inputs are HIGH.
- `cout` is HIGH when at least two inputs are HIGH.
- All eight input combinations produce the expected outputs.

The simulation runs for approximately 80 ns.

## 📚 Key Learnings

- Difference between Half Adder and Full Adder.
- Combinational logic design using Verilog.
- Boolean expressions for arithmetic circuits.
- Continuous assignments using `assign`.
- Testbench development and simulation.
- Waveform generation and analysis using EPWave.

## 🚀 Applications

- Arithmetic Logic Units (ALUs).
- Ripple Carry Adders.
- Binary arithmetic circuits.
- Multi-bit adder architectures.
- Digital signal processing hardware.

## 🔗 Simulation Platform

[EDA Playground](https://www.edaplayground.com/)

---
