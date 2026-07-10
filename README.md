# 8-Bit Parallel Adder using Cadence Virtuoso

A transistor-level implementation of an **8-Bit Parallel Adder** designed using **Cadence Virtuoso** in a 1.8 V CMOS technology. The project uses a modular design approach with Serial-In Parallel-Out (SIPO), Ripple Carry Adder (RCA), and Parallel-In Serial-Out (PISO) blocks to perform serial input, parallel addition, and serial output.

---

## Project Overview

The design is divided into three main modules:

- **17-Bit SIPO Register**
  - Receives serial input data.
  - Stores two 8-bit operands and one carry input.
  - Converts serial data into parallel form.

- **8-Bit Ripple Carry Adder (RCA)**
  - Performs binary addition of the two 8-bit operands.
  - Generates an 8-bit sum and carry output.

- **9-Bit PISO Register**
  - Receives the parallel output from the RCA.
  - Converts the result into serial form for output.

The complete system takes **26 clock cycles** to complete one addition operation.

---

## Working Flow

```text
Serial Input
      │
      ▼
17-Bit SIPO Register
      │
      ▼
8-Bit Ripple Carry Adder
      │
      ▼
9-Bit PISO Register
      │
      ▼
 Serial Output
```

---

## Features

- Transistor-level CMOS implementation
- Modular digital IC design
- Serial-to-parallel and parallel-to-serial conversion
- 8-bit binary addition using Ripple Carry Adder
- Schematic and layout design in Cadence Virtuoso
- Functional verification using transient simulations
- Timing and power analysis

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology | CMOS 1.8 V |
| Design Tool | Cadence Virtuoso |
| Input Width | 8-bit + Carry In |
| Output Width | 8-bit + Carry Out |
| Input Register | 17-bit SIPO |
| Adder | 8-bit Ripple Carry Adder |
| Output Register | 9-bit PISO |
| Clock Cycles | 26 |

---

## Repository Structure

```text
├── Schematic/
│   ├── SIPO
│   ├── RCA
│   ├── PISO
│   └── Top Module
│
├── Layout/
│   ├── SIPO
│   ├── RCA
│   ├── PISO
│   └── Top Module
│
├── Symbols/
│
├── Simulation/
│   ├── Waveforms
│   ├── Timing Analysis
│   └── Power Analysis
│
├── Report/
│
└── README.md
```

*(Modify the folder names above if your repository structure is different.)*

---

## Results

The complete design was verified using Cadence Virtuoso transient simulations.

The project includes:

- Correct serial loading of inputs
- Successful 8-bit binary addition
- Correct serial output generation
- Timing verification
- Power analysis
- Schematic and layout validation

---

## Skills Demonstrated

- Cadence Virtuoso
- CMOS Digital IC Design
- Transistor-Level Circuit Design
- Digital Logic Design
- Ripple Carry Adder (RCA)
- SIPO & PISO Register Design
- D Flip-Flop Design
- Multiplexer & Demultiplexer Design
- Schematic Design
- CMOS Layout Design
- Timing Analysis
- Power Analysis
- Transient Simulation
- Digital System Integration

---

## Future Improvements

- Replace RCA with a Carry Lookahead Adder (CLA) for higher speed
- Optimize layout area and routing
- Reduce power consumption
- Extend the design to 16-bit and 32-bit adders
- Add Design Rule Check (DRC) and Layout Versus Schematic (LVS) reports

---

## Authors

- **Rushiraj Khediya**
- **Aditya Rangani**
- **Het Sachani**

Electronics & VLSI Design  
Dhirubhai Ambani University

---

## License

This project is intended for educational and academic purposes.
