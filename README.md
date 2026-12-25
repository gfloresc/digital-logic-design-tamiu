<p align="center">
  <img src="assets/banner.gif" alt="Digital Logic Design, CSCE 2330, Spring 2027. Four LEDs count in binary from 0 to 15" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/course-CSCE%202330-7030A0" alt="Course CSCE 2330">
  <img src="https://img.shields.io/badge/term-Spring%202027-C55A11" alt="Spring 2027">
  <img src="https://img.shields.io/badge/simulator-CircuitVerse-2E8B57" alt="Simulator: CircuitVerse">
  <img src="https://img.shields.io/badge/available-Unit%201-7030A0" alt="Available: Unit 1">
</p>

<p align="center">
  <b><a href="slides/Unit1_Number_Systems.pdf">Unit 1 slides (PDF)</a></b> &nbsp;|&nbsp;
  <a href="#course-map">Course map</a> &nbsp;|&nbsp;
  <a href="#slides">Slides</a> &nbsp;|&nbsp;
  <a href="#practice-in-the-simulator">Simulator</a>
</p>

Public material for **CSCE 2330, Digital Logic Design**, at **Texas A&M International University**.

How does a machine made of tiny switches add, remember and decide? In this course we start with one light that is on or off, and finish with circuits that make decisions.

## Course map

<p align="center">
  <img src="assets/roadmap.png" alt="The seven units: number systems, gates and Boolean algebra, table to circuit, combinational design, adders and ALU, memory, state machines" width="100%">
</p>

## Slides

New units are added as the semester advances.

| Unit | Topic | Slides |
|:---:|---|:---:|
| **1** | **Number Systems** | [**PDF**](slides/Unit1_Number_Systems.pdf) |
| 2 | Logic Gates and Boolean Algebra | coming soon |
| 3 | From the Table to the Circuit, Karnaugh Maps | coming soon |
| 4 | Combinational Design | coming soon |
| 5 | Adders and ALU | coming soon |
| 6 | Latches, Flip-Flops, Registers and Counters | coming soon |
| 7 | State Machines | coming soon |

> **Exercises:** the slides include the exercises without solutions. We solve them together in class.

## Unit 1 in pictures

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/noise.gif" alt="An analog and a digital signal travel through noise; only the digital one arrives clean" width="100%"><br>
      <b>Why digital?</b><br>
      Noise damages an analog signal. A digital one arrives clean.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/pay_with_coins.gif" alt="Paying 25 with coins of 16, 8, 4, 2 and 1" width="85%"><br>
      <b>From decimal to binary</b><br>
      Pay 25 with coins of 16, 8, 4, 2 and 1.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/number_wheel.gif" alt="A wheel with the 16 patterns of 4 bits and their values from -8 to 7" width="75%"><br>
      <b>Negative numbers</b><br>
      Two's complement puts them on a wheel. Cross the red line and you get overflow.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/circuitverse_count.gif" alt="CircuitVerse: four switches and four LEDs count in binary" width="100%"><br>
      <b>Your first circuit</b><br>
      Four switches, four LEDs, and you count in binary.
    </td>
  </tr>
</table>

<details>
<summary><b>What is inside Unit 1</b></summary>
<br>

| Session | Topic | You will |
|:---:|---|---|
| 1 | What Digital Means | explain why circuits use only 0 and 1 |
| 2 | Binary and Decimal | convert in both directions |
| 3 | Hexadecimal and BCD | read long binary numbers, and the code of a color |
| 4 | Binary Addition | add by hand, the way a circuit does |
| 5 | Two's Complement and Overflow | subtract, and detect a result that does not fit |

</details>

## Practice in the simulator

We use [**CircuitVerse**](https://circuitverse.org). It is free and runs in the browser, so there is nothing to install.

1. Create an account at [circuitverse.org](https://circuitverse.org).
2. Open the **Simulator**.
3. Follow the practice in the slides and save your project.

> **Red wires or an X at the output?** Two connected elements probably have a different number of bits. Click each one and check its **BitWidth** in Properties.

## Repository

```
.
├── slides/     one PDF per unit
└── assets/     images and animations of this page
```

## Instructor

**Dr. Gerardo Flores**<br>
School of Engineering, Texas A&M International University<br>
Director of the RAPTOR Lab (Robotics and Autonomous Platforms for Technology Operations and Research)

More course material: [Microprocessor Systems](https://github.com/gfloresc/Microprocessor-Systems) and [Intelligent Control](https://github.com/gfloresc/intelligent-control-tamiu)

---

<sub>Screenshots and recordings: <a href="https://github.com/CircuitVerse/CircuitVerse">CircuitVerse</a> (MIT license). Icons: <a href="https://github.com/microsoft/fluentui-emoji">Fluent Emoji</a> (MIT license). LEDs, boards and displays: <a href="https://github.com/wokwi/wokwi-elements">Wokwi Elements</a> (MIT license). Cat photo in the slides: S. van der Walt (CC0). Other animations made for this course.</sub>
