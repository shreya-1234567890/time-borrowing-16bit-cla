# Time-Borrowing 16-Bit CLA

## Overview

Designed and analyzed a latch-based pipelined 16-bit Carry Lookahead Adder (CLA) using Cadence Virtuoso, with the objective of demonstrating time borrowing across pipeline stages and comparing latch-based and flip-flop-based pipelining.

## Design Approach

- Designed a 4-bit Carry Lookahead Adder at the transistor/gate level.
- Cascaded four 4-bit CLA blocks to construct the 16-bit CLA.
- Implemented transmission-gate latches between pipeline stages.
- Used two-phase non-overlapping clocks (Φ1 and Φ2) for latch-based pipelining.
- Developed a flip-flop-based pipeline as a reference architecture.
- Performed transient simulations and timing analysis in Cadence Virtuoso.

## Time Borrowing

The latch-based architecture allows controlled transparency during clock phases, enabling a slower pipeline stage to borrow available timing slack from an adjacent stage.

## Verification

Both latch-based and flip-flop-based architectures were functionally verified using multiple input combinations, including carry propagation and carry-in test cases.

## Results

The latch-based pipeline demonstrated earlier effective output availability and improved tolerance to stage delay variations compared with the flip-flop-based pipeline.

## Tools

- Cadence Virtuoso
- Transistor-level CMOS design
- Transient simulation
- Timing analysis

## Repository Contents

- `docs/project_report.pdf` – Detailed project report
- `docs/circuit_design.pdf` – Circuit schematics, symbols and testbenches
- `docs/latch_functionality.pdf` – Latch-based functional verification
- `docs/flipflop_functionality.pdf` – Flip-flop-based functional verification
