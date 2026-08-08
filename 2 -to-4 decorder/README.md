# 2-to-4 Decoder using Verilog HDL

## Description

This project implements a 2-to-4 Decoder using Verilog HDL.

A 2-to-4 Decoder is a combinational logic circuit that converts 2 binary input signals into one of 4 possible output signals.

The decoder has:

* 2 inputs
* 4 outputs

For every input combination, exactly one output is HIGH.

## Project Structure

```text
2-to-4-decoder/
│
├── README.md
├── decoder_2to4.v
├── decoder_2to4_tb.v
└── simulation/
    ├── output.vcd
    └── output.txt
```

## Inputs

| Signal | Width | Description  |
| ------ | ----: | ------------ |
| `A`    | 1 bit | First input  |
| `B`    | 1 bit | Second input |

## Outputs

| Signal |  Width | Description     |
| ------ | -----: | --------------- |
| `Y`    | 4 bits | Decoder outputs |

## Truth Table

| A | B | Y3 | Y2 | Y1 | Y0 |
| - | - | -- | -- | -- | -- |
| 0 | 0 | 0  | 0  | 0  | 1  |
| 0 | 1 | 0  | 0  | 1  | 0  |
| 1 | 0 | 0  | 1  | 0  | 0  |
| 1 | 1 | 1  | 0  | 0  | 0  |

Only one output is HIGH for each input combination.

## Working

The decoder selects one output based on the input value.

The operation is:

```text
AB = 00 → Y = 0001
AB = 01 → Y = 0010
AB = 10 → Y = 0100
AB = 11 → Y = 1000
```

## Output Equations

The outputs can be represented as:

```text
Y0 = ~A & ~B
Y1 = ~A & B
Y2 = A & ~B
Y3 = A & B
```

## Simulation

The testbench checks all four possible input combinations:

```text
00
01
10
11
```

The expected outputs are:

```text
Input    Output
----------------
00       0001
01       0010
10       0100
11       1000
```
The waveform is generated as:
```text
simulation/output.vcd
```
The readable simulation output is:
```text
simulation/output.txt
```
## Tools Used
* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub
## Conclusion
The 2-to-4 Decoder was successfully designed and simulated using Verilog HDL. The simulation verifies that exactly one output is HIGH for each possible 2-bit input combination.