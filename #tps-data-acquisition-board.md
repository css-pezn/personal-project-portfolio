<!--
  PROJECT README TEMPLATE: TPS Data Acquisition Board
  - Anything in [square brackets] is a blank for you to fill in.
  - Delete sections you don't need and remove these comments when finished.
-->
 
# TPS Data Acquisition Board
 
> Multi-channel, isolated data acquisition PCB for thermocouple-based thermal protection system (TPS) testing in hypersonic environments.
 
![Board render or photo]([docs/images/board-hero.png])
 
[![KiCad](https://img.shields.io/badge/Designed%20in-KiCad-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Status](https://img.shields.io/badge/Status-[Design%20complete%20%7C%20Fabricated%20%7C%20Tested]-blue)]()
[![License](https://img.shields.io/badge/License-[MIT%20%7C%20CERN--OHL--P]-green)](LICENSE)
 
---
 
## Table of Contents
 
- [Overview](#overview)
- [Background](#background)
- [System Architecture](#system-architecture)
- [Key Specifications](#key-specifications)
- [Hardware Design](#hardware-design)
- [PCB Layout](#pcb-layout)
- [Firmware / Software](#firmware--software)
- [Testing and Results](#testing-and-results)
- [Challenges and Lessons Learned](#challenges-and-lessons-learned)
- [Repository Structure](#repository-structure)
- [Building and Reproducing](#building-and-reproducing)
- [Future Work](#future-work)
- [Acknowledgments](#acknowledgments)
- [Contact](#contact)
---
 
## Overview
 
**Goal:** [One or two sentences: what this board measures and why it was needed.]
 
**My role:** [What you personally did: schematic capture, component selection, PCB layout, bring-up, testing, documentation.]
 
**Team / context:** [Course, lab, or organization, advisor, team size, dates.]
 
**Outcome:** [One line: e.g., "Fabricated and validated a 5-channel board measuring ±[x] °C accuracy at [x] S/s."]
 
---
 
## Background
 
TPS materials protect vehicles from the extreme heating of hypersonic flight, and verifying them means measuring temperature at several points on a test article during a short, harsh test run.
 
Thermocouple signals are tiny (microvolts per °C) and are easily corrupted by noise and ground loops, so the front end has to amplify and condition the signal carefully, isolate it from the rest of the system, and then digitize it accurately.
 
**Test environment:** [Facility or tunnel, test duration, expected temperature range, electrical noise sources.]
 
---
 
## System Architecture
 
![Block diagram]([docs/images/block-diagram.png])
 
```
Thermocouple ─► Input protection ─► Instrumentation amp ─► Isolation amp ─► ADC ─► [MCU] ─► [Interface / Storage]
  (x5 sensor units)                                                              ▲
                                                           Cold-junction compensation ─┘
```
 
**Signal chain summary**
 
| Stage | Purpose | Part |
|---|---|---|
| Thermocouple input | Sensor interface, [type K/J/T/etc.] | [connector / part #] |
| Input protection / filtering | [ESD, overvoltage, RFI filter] | [parts] |
| Instrumentation amplifier | Amplify microvolt-level signal with high CMRR | [part #] |
| Isolation amplifier | Break ground loops, protect downstream electronics | [part #] |
| Cold-junction compensation | [Method / sensor] | [part #] |
| ADC | Digitize | [part #, bits, channels] |
| Microcontroller | [Sampling, communication] | [part #] |
| Power | [Rails, regulation, isolated supplies] | [parts] |
 
---
 
## Key Specifications
 
| Parameter | Value |
|---|---|
| Sensor units / channels | 5 sensor units ([# total channels]) |
| Sensor type | Thermocouples ([type]) |
| Temperature range | [x] °C to [x] °C |
| Sampling rate | [x] S/s per channel |
| ADC resolution | [x] bits |
| Measured accuracy | ±[x] °C *(see [Results](#testing-and-results))* |
| Amplifier gain | [x] V/V |
| Isolation rating | [x] V |
| Supply voltage | [x] V |
| Board size | [x] mm × [x] mm |
| Layers | 4 |
| Data interface | [USB / UART / SPI / Ethernet / SD] |
 
---
 
## Hardware Design
 
### Schematic
 
[Add a PDF or image of the schematic and link to it: `hardware/schematics/[name].pdf`.]
 
### Design decisions
 
- **Instrumentation amplifier selection:** [Why this part: input offset, noise, CMRR, gain range.]
- **Isolation amplifier:** [Why isolation was needed, topology, isolated supply approach.]
- **Filtering:** [Anti-aliasing / RFI filter corner frequencies and reasoning.]
- **Cold-junction compensation:** [How it's implemented and its error contribution.]
- **Power architecture:** [Rails, regulators, noise considerations, isolated vs. non-isolated domains.]
- **Protection:** [ESD, reverse polarity, overvoltage, fusing.]
### Error budget
 
| Source | Contribution |
|---|---|
| Amplifier offset and drift | [x] °C |
| Gain error | [x] °C |
| Cold-junction compensation | [x] °C |
| ADC quantization / noise | [x] °C |
| **Total (RSS)** | **[x] °C** |
 
### Bill of materials
 
Full BOM: [`hardware/bom/bom.csv`](hardware/bom/bom.csv) · Estimated cost: [$x]
 
---
 
## PCB Layout
 
![Layout screenshot]([docs/images/layout.png])
 
- **Stack-up:** 4 layers ([e.g., Signal / GND / PWR / Signal]), [thickness], [copper weight]
- **Grounding strategy:** Symmetric ground plane architecture, with [explain: how analog and digital grounds are handled, how isolation barriers are respected, and why the symmetry helps with noise or return paths].
- **Isolation barrier:** [Creepage and clearance distances, slot or keep-out regions.]
- **Analog routing:** [Differential pair routing, guard traces, keeping analog away from digital and switching nodes.]
- **Component placement:** [Placement of amplifiers near connectors, thermal considerations around the cold junction.]
- **Design rules:** [Min trace/space, via size, fab capabilities] · Fabricated by [JLCPCB / PCBWay / OSH Park / other]
---
 
## Firmware / Software
 
*(Delete this section if the board has no firmware.)*
 
- **MCU / platform:** [part, toolchain, language]
- **What it does:** [Sampling schedule, calibration, conversion from voltage to temperature, data logging or streaming.]
- **Thermocouple conversion:** [Polynomial / lookup table, standard used, e.g., NIST ITS-90.]
- **Host tools:** [Python/MATLAB scripts for logging and plotting.]
Code: [`firmware/`](firmware/)
 
---
 
## Testing and Results
 
### Test setup
 
[Describe the bench setup: calibrated voltage source, thermocouple simulator, ice bath, oven or heat gun, reference thermometer, scope.]
 
### Bring-up checklist
 
- [ ] Power rails verified
- [ ] Isolated supply verified
- [ ] Amplifier offset checked with inputs shorted
- [ ] Gain verified with known input
- [ ] Cold-junction compensation verified
- [ ] ADC readings verified against reference
- [ ] Noise floor measured
- [ ] Full-system test with thermocouples
### Results
 
| Test | Expected | Measured | Pass/Fail |
|---|---|---|---|
| Offset (inputs shorted) | [x] | [x] | [ ] |
| Gain accuracy | [x] | [x] | [ ] |
| Noise (RMS) | [x] | [x] | [ ] |
| Temperature accuracy | ±[x] °C | ±[x] °C | [ ] |
| Channel-to-channel isolation | [x] | [x] | [ ] |
 
![Plot of results]([docs/images/results.png])
 
**Summary:** [Two or three sentences on how the board performed against the goals.]
 
---
 
## Challenges and Lessons Learned
 
1. **[Challenge]:** [What went wrong or was hard, how you diagnosed it, what you changed.]
2. **[Challenge]:** [...]
3. **[Lesson]:** [A design practice you'd do differently next time.]
---
 
## Repository Structure
 
```
tps-data-acquisition-board/
├── hardware/
│   ├── kicad/            # KiCad project (schematic + PCB)
│   ├── schematics/       # PDF exports
│   ├── gerbers/          # Fabrication outputs
│   └── bom/              # Bill of materials, pick-and-place
├── firmware/             # [Source code]
├── analysis/             # [Scripts, notebooks, error budget]
├── docs/
│   ├── images/           # Renders, photos, plots
│   └── report.pdf        # [Full write-up / design review]
├── LICENSE
└── README.md
```
 
---
 
## Building and Reproducing
 
1. **Open the design:** install [KiCad [version]](https://www.kicad.org/) and open `hardware/kicad/[project].kicad_pro`.
2. **Order the board:** upload the files in `hardware/gerbers/` to your fab with the stack-up above ([4-layer], [thickness]).
3. **Source parts:** use `hardware/bom/bom.csv` ([supplier(s)]).
4. **Assemble:** [Hand solder / reflow notes, any tricky parts, e.g., small packages].
5. **Flash firmware:** [Commands or steps].
6. **Calibrate and test:** follow the [bring-up checklist](#testing-and-results).
---
 
## Future Work
 
- [ ] [Revision 2 improvement, e.g., more channels, higher sample rate]
- [ ] [Reduce noise / improve layout]
- [ ] [Add on-board storage or wireless]
- [ ] [Add enclosure]
---
 
## Acknowledgments
 
- [Advisor / professor / lab]
- [Teammates]
- [Resources, datasheets, reference designs, or app notes that helped]
---
 
## Contact
 
**[Your Name]** · [you@bu.edu] · [LinkedIn URL]
Back to my [portfolio]([link-to-main-portfolio-repo]).
 
<!-- License: add a LICENSE file. For hardware, consider CERN-OHL-P or CC-BY-4.0; for firmware, MIT is common. -->
 
