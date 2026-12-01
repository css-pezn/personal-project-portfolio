<!--
  PROJECT README TEMPLATE: 4-bit ALU (Verilog)
  - Anything in [square brackets] is a blank for you to fill in.
  - Delete sections you don't need and remove these comments when finished.
-->

# 4-bit ALU in Verilog

> A 4-bit arithmetic logic unit with a logical/arithmetic mode select, built with both a ripple-carry adder and a carry-lookahead adder, verified in simulation and driven onto a 7-segment display.

![Waveform or board photo]([docs/images/hero.png])

[![Verilog](https://img.shields.io/badge/HDL-Verilog-blue)]()
[![Course](https://img.shields.io/badge/Course-EC311%20(BU)-red)]()
[![Tools](https://img.shields.io/badge/Tools-[Vivado%20%7C%20Quartus%20%7C%20Icarus]-lightgrey)]()
[![Status](https://img.shields.io/badge/Status-[In%20progress%20%7C%20Complete]-green)]()

---

## Table of Contents

- [Overview](#overview)
- [Specification](#specification)
- [Architecture](#architecture)
- [Adder Comparison: Ripple vs. Carry-Lookahead](#adder-comparison-ripple-vs-carry-lookahead)
- [Verification](#verification)
- [Hardware Demo](#hardware-demo)
- [Repository Structure](#repository-structure)
- [Running the Project](#running-the-project)
- [Lessons Learned](#lessons-learned)
- [Contact](#contact)

---

## Overview

**Goal:** Design a 4-bit ALU with two operating modes, then extend an existing ripple-carry design with a faster carry-lookahead adder and compare the two.

**Context:** EC311 (Introduction to Logic Design), Lab 2, Fall 2026, Boston University.

**My role:** [Which modules you wrote, who you worked with if anyone.]

**Outcome:** [One line: e.g., "Both adders pass all tests; carry-lookahead reduced worst-case delay from [x] ns to [x] ns."]

---

## Specification

**Inputs and outputs**

| Signal | Width | Description |
|---|---|---|
| `A` | 4 bits | Operand A |
| `B` | 4 bits | Operand B |
| `M` | 1 bit | Mode: `0` = logical, `1` = arithmetic |
| `Op` | 3 bits | Operation select within the mode |
| `F` | 4 bits | Result |
| `Cout` | 1 bit | Carry out |

**Operation table**

| M | Op | Operation | Notes |
|---|---|---|---|
| 0 | `000` | [e.g., A AND B] | Logical |
| 0 | `001` | [...] | Logical |
| 0 | `010` | [...] | Logical |
| 0 | `011` | [...] | Logical |
| 0 | `100`–`111` | [...] | Logical |
| 1 | `000` | [e.g., A + B] | Adder |
| 1 | `001` | [e.g., A − B] | Adder |
| 1 | `010` | [...] | [...] |
| 1 | `011` | [...] | [...] |
| 1 | `100` | `A XOR B` | Replaces the multiply operation from the original table |
| 1 | `101`–`111` | [...] | [...] |

**Carry-out behavior:** `Cout` is the raw adder carry-out on adder operations and is `0` in logical mode.

**Design choices**
- No multiplication in this ALU. [Reason, e.g., scope of the lab.]
- [Any other choice, e.g., how adder selection is made, handling of overflow.]

---

## Architecture

![Block diagram]([docs/images/block-diagram.png])

| Module | File | Purpose |
|---|---|---|
| `alu4` | `src/alu4.v` | Top-level ALU: mode/op decode and output mux |
| `ripple_adder4` | `src/ripple_adder4.v` | 4-bit ripple-carry adder |
| `cla_adder4` | `src/cla_adder4.v` | 4-bit carry-lookahead adder |
| `full_adder` | `src/full_adder.v` | Full adder cell |
| `decoder` | `src/decoder.v` | [Op/mode decoder] |
| `seg7_display` | `src/seg7_display.v` | 7-segment display driver |
| `top` | `src/top.v` | Top level for the FPGA board: inputs, ALU, display |

---

## Adder Comparison: Ripple vs. Carry-Lookahead

**Ripple-carry:** each full adder waits for the carry from the previous stage, so the delay grows linearly with width.

**Carry-lookahead:** generate and propagate signals (`G = A·B`, `P = A⊕B`) let all carries be computed in parallel, so the delay is shorter at the cost of extra logic.

| Metric | Ripple-carry | Carry-lookahead |
|---|---|---|
| Worst-case delay | [x] ns | [x] ns |
| LUTs / gates used | [x] | [x] |
| Critical path | [path] | [path] |

**Takeaway:** [Two sentences on the tradeoff. At 4 bits the difference may be small; discuss how it scales.]

---

## Verification

**Testbenches**

| Testbench | Covers |
|---|---|
| `tb_alu4.v` | All `M`/`Op` combinations with [exhaustive / selected] inputs |
| `tb_adders.v` | Ripple vs. carry-lookahead equivalence over all `A`, `B`, carry-in combinations |
| `tb_seg7.v` | Display decoding for all values |

**Approach:** [Self-checking vs. manual waveform inspection, reference model, how you compare expected vs. actual results.]

**Results:** All tests pass with [0] errors. [Number of test vectors, e.g., 256 operand pairs × [x] operations.]

![Simulation waveform]([docs/images/waveform.png])

---

## Hardware Demo

- **Board:** [e.g., Nexys A7 / Basys 3 / other]
- **Inputs:** [switches for A, B, M, Op]
- **Outputs:** [7-segment display for result, LED for carry out]
- **Demo video:** [link]

![Board photo]([docs/images/board.jpg])

---

## Repository Structure

```
4-bit-alu-verilog/
├── src/            # Verilog source
├── tb/             # Testbenches
├── constraints/    # [.xdc / .qsf pin constraints]
├── docs/
│   ├── images/     # Waveforms, diagrams, photos
│   └── discussion.pdf
└── README.md
```

---

## Running the Project

**Simulation**
```bash
# Example with Icarus Verilog; swap in your own simulator commands
iverilog -o sim tb/tb_alu4.v src/*.v
vvp sim
gtkwave [dump.vcd]
```

**FPGA build** ([tool and version])
1. Create a project and add the files in `src/`.
2. Add `constraints/[file]` for your board.
3. Synthesize, implement and generate the bitstream.
4. Program the board.

---

## Lessons Learned

- [What was tricky: e.g., carry-lookahead equations, signed vs. unsigned, display multiplexing.]
- [A bug you found and how the testbench caught it.]
- [What you'd do differently, e.g., parameterize the width.]

---

## Contact

**[Your Name]** · [you@bu.edu] · [LinkedIn URL]
Back to my [portfolio]([link-to-main-portfolio-repo]).
