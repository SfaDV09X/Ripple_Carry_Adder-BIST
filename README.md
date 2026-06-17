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

## Working

**Circuit Under Test (`rca.sv`).** A 4-bit ripple carry adder: `result = {1'b0,a} + {1'b0,b} + cin`, with `cout = result[4]` and `sum = result[3:0]`. Its fault-injection hook is built with a `generate`/`genvar` loop over each sum bit: when the `INJECT_FAULT` parameter is set, the bit at index `FAULT_BIT` is forced to the fixed value `FAULT_VAL` instead of the real adder result — a synthesis-time stuck-at fault, present in the netlist itself rather than bolted on externally, so the testbench can confirm BIST actually *detects* a fault rather than just passing a healthy adder every time.

**Pattern generation (`lfsr.sv`).** A 9-bit linear feedback shift register with XOR feedback taps at bits 8 and 3 (`q <= {q[7:0], q[8] ^ q[3]}`), seeded to a fixed nonzero value (`9'b1_0000_0001`) on reset and advancing one state per cycle while `en` is high. A 9-bit LFSR with these taps cycles through all 511 nonzero states before repeating, which is exactly enough patterns to cover every combination of the adder's 9 input bits (4-bit `a`, 4-bit `b`, 1-bit `cin`) without ever storing a vector table.

**Input switching (`mux.sv`).** A simple parameterized 2:1 mux (`y = sel ? in1 : in0`) that, in `bist_top.sv`, switches the adder's 9 input bits between the functional inputs (`{a, b, cin}`) and the LFSR's pattern (`mux_sel`) — so the same physical adder hardware is exercised by the test logic, rather than testing a separate copy of the adder.

**Output compaction (`misr.sv`).** A 5-bit Multiple-Input Signature Register: each `capture` cycle, it XORs the adder's 5-bit output (`{cout, sum}`) into a feedback shift register, with the specific bit-to-bit feedback connections implementing a fixed polynomial (`POLY = 5'b1_0011`). After all 511 test cycles, this single 5-bit value (the "signature") is a compressed fingerprint of every output the adder produced across the entire test — any single-bit fault that changes even one output bit at any point in the sequence will, with overwhelming probability, change the final signature.

**Pass/fail decision (`comparator.sv`).** A one-line equality check: `pass_out = (signature == GOLDEN_SIG)`, where `GOLDEN_SIG` (`5'b10001`) is the signature pre-computed for a fault-free adder run through this exact LFSR sequence. All of the 511-cycle test reduces, at the end, to this single comparison.

**Test sequencing (`test_controller.sv`).** A 5-state FSM (`IDLE`, `TEST`, `LATCH`, `COMPARE`, `DONE`) using a `CNT_W`-bit counter (`$clog2(TEST_LEN+1)` bits wide) that increments only while in `TEST` and resets otherwise:

| State | Action |
|---|---|
| `IDLE` | Holds until `bist_en` is asserted; adder available for normal use. |
| `TEST` | Asserts `lfsr_en`/`mux_sel`; LFSR drives a new pattern each cycle, MISR captures the result. Runs for 511 cycles. |
| `LATCH` | Holds one cycle for the final MISR value to settle. |
| `COMPARE` | Registers the comparator's output into `pass_out`. |
| `DONE` | Holds the result stable; returns to `IDLE` next cycle. |

The control outputs (`lfsr_en`, `mux_sel`, `misr_capture`, `latch_sig`, `bist_active`) aren't decoded combinationally from the *current* state — they're registered one cycle ahead from `next_state`, so each control signal is already active on the exact cycle the corresponding state begins, with no combinational decode glitches on the state transition itself.

**Top-level integration (`bist_top.sv`).** Instantiates `test_controller`, `lfsr`, `mux`, `rca`, `misr`, and `comparator` and wires them exactly as described above, then adds one more piece: while `bist_active` is high (any state other than `IDLE`), the adder's functional outputs `sum`/`cout` are driven to `4'bz`/`1'bz` rather than left at whatever mid-test value the adder happens to be computing — so any system reading those pins during a test can't mistake a transient BIST-pattern result for a valid functional answer. `pass_out` itself is a registered output, only updated while `latch_sig` is asserted (during `COMPARE`/`DONE`), so it holds its value cleanly through `DONE` and back into the next `IDLE` period.

**Testbench (`TB/bist_top_tb.sv`).** Instantiates `bist_top` three times with different `INJECT_FAULT` parameters — `u_golden` (no fault), `u_sa0` (stuck-at-0 on `sum[0]`), `u_sa1` (stuck-at-1 on `sum[1]`) — and drives the same `a`/`b`/`cin`/`bist_en` stimulus into all three simultaneously via shared signals. A `run_bist()` task asserts `bist_en` for one cycle, waits for `bist_active` to rise and then fall (i.e., waits for the entire 511-cycle test plus `LATCH`/`COMPARE`/`DONE` to finish), and a `report()` task checks each instance's resulting `misr_sig` and `pass_out` against expectations: the golden instance's signature must equal `5'b10001` and `pass_out` must be asserted; both faulty instances' signatures must differ from `5'b10001` and `pass_out` must be deasserted. Every check increments `pass_count`/`fail_count`, and the run ends with a summary (`ALL CHECKS PASSED` or `FAILURES DETECTED`) printed directly to the simulation log.

This project demonstrates Built-In Self-Test (BIST) architecture, Linear Feedback Shift Registers (LFSR) for pseudo-random pattern generation, Multiple-Input Signature Registers (MISR) for output compaction, golden-signature comparison, stuck-at fault modeling and fault injection, FSM-based test sequencing, and SystemVerilog RTL design.

## References

- Bushnell, M. L. & Agrawal, V. D. — *Essentials of Electronic Testing for Digital, Memory, and Mixed-Signal VLSI Circuits*. Kluwer Academic Publishers, 2000.
- Wang, L.-T., Wu, C.-W., & Wen, X. (Eds.) — *VLSI Test Principles and Architectures: Design for Testability*. Morgan Kaufmann, 2006.
