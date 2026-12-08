# 8-bit CMOS Arithmetic Logic Unit

![CMOS](https://img.shields.io/badge/Technology-CMOS-blue)
![Cadence](https://img.shields.io/badge/EDA-Cadence%20Virtuoso-red)
![Spectre](https://img.shields.io/badge/Simulator-Spectre-orange)
![Architecture](https://img.shields.io/badge/Architecture-8--bit-green)

## Overview

This project presents the transistor-level design, implementation and characterization of an 8-bit Arithmetic Logic Unit (ALU) using Cadence Virtuoso and the Spectre circuit simulator.

The architecture is based on a reusable 1-bit ALU slice incorporating CMOS logic gates, a mirror full adder and transmission gate-based multiplexers. Eight identical ALU slices are cascaded using a ripple-carry architecture to perform 8-bit arithmetic and logical operations.

The project focuses on hierarchical CMOS design, functional verification, propagation delay, power consumption and DC characterization.

## Key Features

- Transistor-level CMOS implementation
- Eight arithmetic and logical operations
- Mirror full adder architecture
- Transmission gate-based 2:1 and 4:1 multiplexers
- Conditional input inversion
- Two's complement subtraction
- 8-bit ripple-carry architecture
- Spectre digital vector-based functional verification
- Electrical performance characterization

## Design Specifications

| Parameter | Specification |
|---|---|
| Architecture | 8-bit ripple-carry ALU |
| Design methodology | Hierarchical transistor-level design |
| Technology | CMOS |
| Supply voltage | 1 V |
| Arithmetic unit | Mirror full adder |
| Multiplexer implementation | Transmission gates |
| Supported operations | 8 |
| Input rise time | 5 ps |
| Input fall time | 5 ps |
| Design tool | Cadence Virtuoso |
| Simulator | Spectre |

## Circuit Building Blocks

The ALU is constructed using the following transistor-level circuit blocks:

- CMOS inverter
- AND gate
- OR gate
- XOR gate
- Mirror full adder
- 2:1 transmission gate multiplexer
- 4:1 multiplexer

Conditional input inversion enables NAND, NOR, XNOR and subtraction without requiring dedicated circuits for each operation.

### Mirror Full Adder

![Mirror Full Adder](Schematics/Mirror_Adder.png)

### Transmission Gate Multiplexer

![Transmission Gate MUX](Schematics/MUX_2x1.png)

## 1-bit ALU Architecture

The 1-bit ALU consists of two input inversion multiplexers, three logic gates, a mirror full adder and a 4:1 output multiplexer.

The input multiplexers conditionally invert operands A and B. The processed operands are supplied to the logical and arithmetic units in parallel. The output multiplexer selects the required operation.

![1-bit ALU Schematic](Schematics/1bit_ALU_Schematic.png)

### Operation Selection Table

| Operation | S1 | S0 | Ainv | Binv | Initial Cin |
|---|---|---|---|---|---|
| AND | 0 | 0 | 0 | 0 | 0 |
| OR | 0 | 1 | 0 | 0 | 0 |
| XOR | 1 | 0 | 0 | 0 | 0 |
| NAND | 0 | 1 | 1 | 1 | 0 |
| NOR | 0 | 0 | 1 | 1 | 0 |
| XNOR | 1 | 0 | 1 | 0 | 0 |
| ADD | 1 | 1 | 0 | 0 | 0 |
| SUB | 1 | 1 | 0 | 1 | 1 |

The initial carry input is applied to the least significant stage. Subsequent stages receive the carry output of the preceding stage.

## 8-bit ALU Architecture

The 8-bit ALU is implemented by cascading eight identical 1-bit ALU slices.

The carry output of each stage is directly connected to the carry input of the next stage. All operation selection and inversion control signals are shared across the eight slices.

Subtraction is implemented using two's complement arithmetic, allowing the same carry chain to be reused for addition and subtraction.

![8-bit ALU Schematic](Schematics/8bit_ALU_Schematic.png)

## Functional Verification

Functional verification is performed using Spectre digital vector files. This enables multiple 8-bit input combinations and operation selections to be tested within a single transient simulation.

### Representative Test Vectors

All operands and results are represented in hexadecimal.

| Operation | A | B | Expected Result | Final Cout |
|---|---|---|---|---|
| AND | AA | F0 | A0 | — |
| OR | AA | F0 | FA | — |
| XOR | AA | F0 | 5A | — |
| NAND | AA | F0 | 5F | — |
| NOR | AA | F0 | 05 | — |
| XNOR | AA | F0 | A5 | — |
| ADD | 12 | 34 | 46 | 0 |
| ADD | FF | 01 | 00 | 1 |
| SUB | 80 | 01 | 7F | 1 |
| SUB | 00 | 01 | FF | 0 |

![8-bit Functional Verification](Simulation Results/8_bit_ALU/8Bit_ALU_Waveforms.png)

The test vectors cover logical operations, addition overflow beyond eight bits and subtraction with and without unsigned borrow.

## Performance Characterization

The electrical characterization of the ALU covers the following parameters:

- Low-to-high propagation delay (TPLH)
- High-to-low propagation delay (TPHL)
- Average propagation delay
- Average power consumption
- Power-delay product (PDP)
- DC voltage transfer characteristics
- Carry propagation delay

The 1-bit ALU is characterized using sensitized input-to-output paths with fixed operation controls.

The 8-bit carry propagation test uses A = FF and B = 00 in addition mode while toggling the initial carry input. This allows the Cin-to-Cout and Cin-to-MSB timing paths to be characterized independently of other input transitions.

Detailed numerical results, simulation conditions and waveforms are provided in the project report.

## Tools Used

- Cadence Virtuoso Schematic Editor
- Spectre Circuit Simulator
- Analog Design Environment (ADE)
- Cadence ViVA Waveform Viewer

## Project Documentation

[View the detailed project report](Documentation/ALU_Design_Report.pdf)

Simulation stimuli:

- [Functional verification vector file](test_vectors/alu_test.vec)
- [Carry propagation test vector file](test_vectors/alu_cin_delay.vec)

## Future Scope

- Carry lookahead architecture
- Area and power optimization
- Process, voltage and temperature characterization
- Physical layout implementation
- DRC and LVS verification
- Parasitic extraction and post-layout simulation

## Repository Note

This repository contains design schematics, simulation results, technical documentation and simulation test vectors.

Proprietary process design kits, transistor model libraries and licensed EDA software are not distributed with this project.

## Author

**Sooraj Nair**

B.Tech Electronics and Communication Engineering  
MIT World Peace University, Pune

Interests: VLSI Design, CMOS Digital Circuits and Embedded Systems.
