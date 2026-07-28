# BIST — Ripple Carry Adder

## Overview

A Built-In Self-Test (BIST) implementation for a 4-bit Ripple Carry Adder (RCA). The design integrates a 9-bit LFSR for pattern generation, a 5-bit MISR for signature compaction, a golden-signature comparator, and a test controller that sequences 511 test vectors autonomously. A fault-injection parameter enables stuck-at fault simulation directly in RTL for fault-coverage analysis.

## Architecture

![BIST Architecture](BIST.png)

## Repository Structure

```
BIST-Ripple_Carry_Adder/
├── RTL/
│   ├── bist_top.sv
│   ├── rca.sv
│   ├── lfsr.sv
│   ├── mux.sv
│   ├── misr.sv
│   ├── comparator.sv
│   └── test_controller.sv
├── TB/
│   └── bist_top_tb.sv
├── BIST.png
└── README.md
```

## References

- Bushnell, M. L. & Agrawal, V. D. — *Essentials of Electronic Testing for Digital, Memory, and Mixed-Signal VLSI Circuits*. Kluwer Academic Publishers, 2000.
- Wang, L.-T., Wu, C.-W., & Wen, X. (Eds.) — *VLSI Test Principles and Architectures: Design for Testability*. Morgan Kaufmann, 2006.
