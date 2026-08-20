# Time-Borrowing 16-Bit CLA

## Overview

Designed and analyzed a latch-based pipelined 16-bit Carry Lookahead Adder (CLA) using Cadence Virtuoso, focusing on time borrowing, timing behavior, and latency comparison with a flip-flop-based pipeline.

## Key Features

- Designed a 4-bit Carry Lookahead Adder and extended it to a 16-bit CLA.
- Implemented latch-based and flip-flop-based pipelined architectures.
- Used transmission-gate latches with two-phase non-overlapping clocks (Φ1 and Φ2).
- Demonstrated time borrowing across pipeline stages.
- Performed transient simulations and functional verification using Cadence Virtuoso.
- Compared latch-based and flip-flop-based pipelines for timing behavior and output latency.

## Design Flow

4-bit CLA → 16-bit CLA → Pipeline Storage Elements → Two-Phase Clocking → Transient Simulation → Timing Analysis → Latch vs Flip-Flop Comparison

## Tools

- Cadence Virtuoso
- CMOS Transistor-Level Design
- Transient Simulation
- Timing Analysis

## Verification

The latch-based and flip-flop-based architectures were verified using multiple functional test cases covering different operand combinations and carry-in conditions.

## Repository Contents

- `Circuits.pdf` – Circuit schematics, symbols, testbenches, 4-bit CLA and 16-bit CLA architectures
- `Functionality test_FF.pdf` – Functional verification and waveforms for the flip-flop-based pipeline
- `Functionality_test_Latch.pdf` – Functional verification and waveforms for the latch-based pipeline
- `github_Report.pdf` – Detailed project report

## Outcome

The project demonstrates the use of latch-based pipelining and time borrowing to improve timing robustness and reduce effective output latency compared with conventional flip-flop-based pipelining.
