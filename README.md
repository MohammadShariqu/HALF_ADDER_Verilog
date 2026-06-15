# Half Adder using Verilog

## Overview

This project implements a **Half Adder** using Verilog HDL along with a testbench for simulation. A half adder is a basic combinational circuit that performs binary addition of two single-bit inputs and produces a **SUM** and a **CARRY** output. The design can be simulated using **EDA Playground**, and the waveform can be viewed using **EPWave**.

## Features

* 1-bit Half Adder design
* Verilog HDL implementation
* Testbench with all input combinations
* EPWave waveform support
* Simple and beginner-friendly digital design project

## Truth Table

| A | B | SUM | CARRY |
| - | - | --- | ----- |
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

## Files

* `half_adder.v` – Verilog design file
* `half_adder_tb.v` – Testbench file for simulation and waveform generation

## Simulation Steps

1. Open **EDA Playground**
2. Paste design code in the **Design** section
3. Paste testbench code in the **Testbench** section
4. Select **Icarus Verilog** as simulator
5. Enable **EPWave waveform viewer**
6. Click **Run** to simulate and view results

## Applications

* Basic digital arithmetic circuits
* Building block for full adders and ALUs
* Learning combinational logic design
* FPGA and ASIC design fundamentals

## Author

**Mohammad Sharique**

## License

This project is open-source and intended for educational and learning purposes.
