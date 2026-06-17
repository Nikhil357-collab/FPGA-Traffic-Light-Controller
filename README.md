# FPGA-Traffic-Light-Controller
FPGA-Based Traffic Light Controller using Verilog HDL and Finite State Machine (FSM) with simulation and waveform verification.
# FPGA-Based Traffic Light Controller Using Verilog HDL

## Overview
This project implements a Traffic Light Controller using Verilog HDL and Finite State Machine (FSM) concepts. The design was verified through simulation and waveform analysis.

## Features
- Finite State Machine (FSM)
- Verilog HDL RTL Design
- Testbench Verification
- Waveform Analysis
- Simulation-Friendly Design
- FPGA Ready

## FSM States

| State | North-South | East-West |
|---------|------------|-----------|
| S0 | Green | Red |
| S1 | Yellow | Red |
| S2 | Red | Green |
| S3 | Red | Yellow |

## Project Structure

```text
rtl/        -> Verilog RTL files
tb/         -> Testbench files
waveforms/  -> Simulation waveform screenshots
images/     -> FSM and project images
reports/    -> Project report
docs/       -> Documentation
```

## Simulation Output

Sequence:

```text
S0 → S1 → S2 → S3 → S0
```

## Concepts Used

- Verilog HDL
- Finite State Machine (FSM)
- Sequential Logic
- Combinational Logic
- Testbench Verification
- Waveform Simulation

## Future Enhancements-if you want

- Pedestrian Crossing
- Emergency Vehicle Priority
- Adaptive Traffic Control
- SystemVerilog Assertions

## Author

Your Name
