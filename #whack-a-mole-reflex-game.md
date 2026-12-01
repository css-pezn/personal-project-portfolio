<!--
  PROJECT README TEMPLATE: Whack-a-Mole Reflex Game
  - Anything in [square brackets] is a blank for you to fill in.
  - Delete sections you don't need and remove these comments when finished.
-->
 
# Whack-a-Mole Reflex Game
 
> An Arduino-based reaction game with an LED matrix, I²C LCD, and button/force-sensor inputs, built as a team prototype for EK210.
 
![Hero photo or GIF of the game]([docs/images/hero.jpg])
 
[![Arduino](https://img.shields.io/badge/Platform-Arduino-00979D?logo=arduino&logoColor=white)]()
[![Course](https://img.shields.io/badge/Course-EK210%20(BU)-red)]()
[![Status](https://img.shields.io/badge/Status-[Prototype%20%7C%20Final%20build]-blue)]()
 
---
 
## Table of Contents
 
- [Overview](#overview)
- [How It Plays](#how-it-plays)
- [Prototype Summary](#prototype-summary)
- [Hardware](#hardware)
- [Sensor Selection: Round FSR Analysis](#sensor-selection-round-fsr-analysis)
- [Experiments](#experiments)
- [Firmware](#firmware)
- [Testing and Results](#testing-and-results)
- [Inclusivity and Design Considerations](#inclusivity-and-design-considerations)
- [Next Iteration](#next-iteration)
- [Repository Structure](#repository-structure)
- [Lessons Learned](#lessons-learned)
- [Contact](#contact)
---
 
## Overview
 
**Goal:** [Describe the product: who it's for, what need it meets, e.g., a reflex trainer for [audience].]
 
**Team:** EK210 Group [H8], [teammates]
 
**My role:** Electrical engineering: [circuit and schematic design, sensor selection and testing, firmware, presentation of testing and schematic].
 
**Outcome:** [One line on what you built and how it performed.]
 
---
 
## How It Plays
 
1. [A target lights up at a random location on the LED matrix.]
2. [The player hits the matching [button / force sensor] before the timer runs out.]
3. [Score and time appear on the LCD.]
4. [Difficulty increases as the game progresses.]
**Game modes**
 
| Mode | Description |
|---|---|
| [Mode 1] | [...] |
| [Mode 2] | [...] |
| [Mode 3] | [...] |
 
---
 
## Prototype Summary
 
| Item | Value |
|---|---|
| Microcontroller | [Arduino model] |
| Display | LED matrix + I²C LCD |
| Inputs | 8 buttons [and/or round FSRs] |
| Modes | 3 |
| Housing | Laser-cut cardboard |
| Cost | $106 of the $200 budget |
| Weight | 1.4 lb |
 
---
 
## Hardware
 
![Schematic]([docs/images/schematic.png])
 
**Bill of materials:** [`hardware/bom.csv`](hardware/bom.csv)
 
| Part | Qty | Purpose |
|---|---|---|
| [Arduino model] | 1 | Game logic |
| [LED matrix model] | 1 | Target display |
| I²C LCD ([model]) | 1 | Score and status |
| Push buttons | 8 | Player input |
| [Round FSR, Alpha MF01A-N-221-A01] | [#] | [Hit sensing] |
| [Pull-down / divider resistors] | [#] | [...] |
| [Other] | [#] | [...] |
 
**Wiring notes:** [Pin assignments, I²C addresses, power budget, how inputs are read.]
 
**Enclosure:** Laser-cut cardboard housing, [dimensions]. [Files in `hardware/enclosure/`.]
 
![Prototype photo]([docs/images/prototype.jpg])
 
---
 
## Sensor Selection: Round FSR Analysis
 
*(Component analysis for the Alpha MF01A-N-221-A01 round force-sensing resistor.)*
 
**Why an FSR:** [Compared against buttons, piezo, capacitive touch, etc., and what drove the choice.]
 
**Datasheet parameters used**
 
| Parameter | Value | Why it matters |
|---|---|---|
| Actuation force | [x] | [Does a hand tap trigger it?] |
| Force range | [x] | [...] |
| Resistance range | [x] | [Divider design] |
| Active area / size | [x] | [Fit in the housing] |
| Response time | [x] | [Reflex timing accuracy] |
 
**Calculations**
- Voltage divider: [R_fixed choice and expected output range]
- Expected ADC readings: [min / max]
- [Any other calculation, e.g., hit threshold]
**Fit for the product:** [A short discussion of whether the sensor suits the use, and its limitations.]
 
---
 
## Experiments
 
### Experiment 1: Press location
 
- **Question:** Does the press location (edge vs. center) change the sensor output?
- **Independent variable:** Press location (edge, center)
- **Dependent variable:** [ADC reading / voltage]
- **Controls:** Full press force, same Arduino setup, [others]
- **Trials:** 10
- **Result:** [Summary and plot]
### Experiment 2: Noise floor vs. maximum press
 
- **Question:** How large is the unpressed noise floor compared with the maximum press signal?
- **Independent variable:** [Press state]
- **Dependent variable:** [ADC reading]
- **Trials:** 9
- **Result:** [Summary and plot]
![Results plots]([docs/images/results.png])
 
**Sketches:** [Dimensioned sketches of the sensor and mounting in `docs/`.]
 
---
 
## Firmware
 
- **Language / IDE:** [Arduino C++ / PlatformIO]
- **Libraries:** [LED matrix library], [LiquidCrystal_I2C], [others]
- **Structure:** [Game state machine, input debouncing, random target selection, scoring, timer.]
```
firmware/
└── whack_a_mole/
    └── whack_a_mole.ino
```
 
---
 
## Testing and Results
 
| Test | Method | Result |
|---|---|---|
| Button debounce | [...] | [...] |
| Input latency | [...] | [...] |
| LED matrix / LCD | [...] | [...] |
| Game modes | [...] | [...] |
| User testing | [Number of testers, feedback] | [...] |
 
**What changed after testing:** [Bullets.]
 
---
 
## Inclusivity and Design Considerations
 
- [Accessibility: button size and force, color-blind-friendly colors, audio or haptic feedback.]
- [Range of users: height, hand size, age, reach.]
- [Other considerations from your analysis.]
---
 
## Next Iteration
 
- [ ] Add two electromechanical actuators ([e.g., vibration motor, servo, solenoid]) for [purpose]
- [ ] [Replace cardboard housing with [material]]
- [ ] [Improve sensors / wiring / power]
- [ ] [Additional game mode]
---
 
## Repository Structure
 
```
whack-a-mole-reflex-game/
├── firmware/
├── hardware/
│   ├── schematic/
│   ├── enclosure/      # Laser-cut files
│   └── bom.csv
├── experiments/        # Data and analysis scripts
├── docs/
│   └── images/
└── README.md
```
 
---
 
## Lessons Learned
 
- [Technical lesson, e.g., sensor noise, debouncing, power.]
- [Teamwork or process lesson.]
- [What you'd change next time.]
---
 
## Contact
 
**[Your Name]** · [you@bu.edu] · [LinkedIn URL]
Back to my [portfolio]([link-to-main-portfolio-repo]).
 
