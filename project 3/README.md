# Full Subtractor using Verilog

## Project Description
A Full Subtractor is a combinational logic circuit that subtracts three 1-bit binary inputs:

- A (Minuend)
- B (Subtrahend)
- Bin (Borrow Input)

It produces two outputs:

- Difference (Diff)
- Borrow Out (Bout)

## Truth Table

| A | B | Bin | Diff | Bout |
|---|---|-----|------|------|
|0|0|0|0|0|
|0|0|1|1|1|
|0|1|0|1|1|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|0|
|1|1|0|0|0|
|1|1|1|1|1|

## Boolean Equations

Difference = A ^ B ^ Bin

Borrow = (~A & B) | (~A & Bin) | (B & Bin)

## Files

- full_subtractor.v
- full_subtractor_tb.v
- README.md

## Simulation Tool

- ModelSim
- Xilinx Vivado
- Icarus Verilog
- GTKWave

## Expected Output

The simulation verifies all eight possible input combinations and displays the corresponding Difference and Borrow outputs.