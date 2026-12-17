# 8-Bit Ripple Counter — Full-Custom Schematic to Verified Layout in 90 nm

![PDK](https://img.shields.io/badge/PDK-Cadence%20GPDK090%2090nm-9f1239)
![Tool](https://img.shields.io/badge/Tool-Cadence%20Virtuoso-2a1a1d)
![Transistors](https://img.shields.io/badge/Transistors-288-b45309)
![DRC](https://img.shields.io/badge/DRC-0%20errors-9f1239)
![LVS](https://img.shields.io/badge/LVS-match-9f1239)
![Simulation](https://img.shields.io/badge/Post--layout%20sim-500%20MHz-b45309)

An 8-bit asynchronous down counter designed at transistor level in Cadence Virtuoso, with no standard cells. It is built bottom-up: an inverter and a NAND2, then a master–slave D flip-flop, then the 8-stage counter and its full-custom layout. The **288-transistor layout passes DRC with no errors and matches the schematic in LVS**. The extracted layout still counts correctly with a **500 MHz** clock.

This was the final project for EEE 476 at CUET (August 2025).

<p align="center">
  <img src="images/01_counter_layout.png" alt="Full-custom layout of the 8-bit counter: two rows of four flip-flops" width="860">
</p>

## Table of contents

- [Results at a glance](#results-at-a-glance)
- [Design and technology](#design-and-technology)
- [Flow](#flow)
- [Schematic snapshots](#schematic-snapshots)
- [Stage-by-stage summary](#stage-by-stage-summary)
- [Key engineering problems and fixes](#key-engineering-problems-and-fixes)
- [Known limitations](#known-limitations)
- [Tools](#tools)
- [Author](#author)

## Results at a glance

| Metric | Result |
|---|---|
| Function | 8-bit asynchronous (ripple) **down counter**, modulo 256 |
| Transistors | **288** (8 flip-flops × 36) |
| DRC | **No errors found** |
| LVS | **Schematic and layout match**: 0 net, device, pin or parameter mismatches |
| Schematic simulation | Correct count at 500 MHz (2 ns clock, 200 ns run) |
| Post-layout simulation | Correct count at 500 MHz on the extracted view |
| Ripple delay, `q0` to `q7` | About 0.7 ns in schematic, about **1.6 ns after layout** (read from the plots) |
| Device size | W/L = 240 nm / 100 nm for NMOS and PMOS |

## Design and technology

| Item | Detail |
|---|---|
| PDK | Cadence GPDK090, 90 nm generic CMOS |
| Devices | `nmos1v`, `pmos1v` |
| Signal swing | 0 to 1.2 V |
| Top cell | `counter1` |
| Inputs | `clk`, `vdd`, `gnd` |
| Outputs | `q0` (LSB) to `q7` (MSB) |
| Routing | Metal 1, Metal 2 and short poly runs |

| Cell | Built from | Transistors |
|---|---|---|
| `inverter1` | 1 PMOS + 1 NMOS | 2 |
| `nand1` | 2 parallel PMOS + 2 series NMOS | 4 |
| `dff1` | 8 × `nand1` + 2 × `inverter1` | 36 |
| `counter1` | 8 × `dff1` | **288** |

<p align="center">
  <img src="images/counter_schematic.svg" alt="Counter structure: eight toggle flip-flops, each Q-bar clocking the next stage" width="860">
</p>

**Why it counts down.** Every flip-flop has D tied to its own Q′, so it toggles on each falling clock edge. Each Q′ also clocks the next stage. Q′ falls when Q rises, so a stage toggles when the bit below it goes from 0 to 1. That is a borrow, so the sequence runs 255 → 254 → … → 0 → 255. Both simulations below show this.

## Flow

<p align="center">
  <img src="images/flow.svg" alt="Full-custom flow from gate cells to post-layout simulation" width="760">
</p>

## Schematic snapshots

| Counter (`counter1`) | D flip-flop (`dff1`) |
|---|---|
| <img src="images/counter1_schematic.png" alt="counter1 schematic in Virtuoso" width="400"> | <img src="images/dff1_schematic.png" alt="dff1 schematic in Virtuoso" width="400"> |
| Eight `dff1` instances, outputs `q0` to `q7` | Eight `nand1` and two `inverter1` instances |

| NAND2 (`nand1`) | Inverter (`inverter1`) |
|---|---|
| <img src="images/nand1_schematic.png" alt="nand1 schematic in Virtuoso" width="400"> | <img src="images/inverter1_schematic.png" alt="inverter1 schematic in Virtuoso" width="400"> |
| Two parallel PMOS, two series NMOS | One PMOS, one NMOS |

## Stage-by-stage summary

### 1. Gate cells

`inverter1` and `nand1` are static CMOS gates with explicit `vdd` and `gnd` pins. Each has its own symbol, so the flip-flop schematic is drawn with gates instead of transistors.

### 2. D flip-flop

<p align="center">
  <img src="images/dff_schematic.svg" alt="dff1 gate-level structure: NAND master latch, NAND slave latch and two inverters" width="860">
</p>

`dff1` is two gated NAND latches in series. The master is open while `clk` is high and the slave is open while `clk` is low, so Q changes only on the falling edge. One inverter makes D′ for the master and the other makes clk′ for the slave.

<p align="center">
  <img src="images/wave_dff.png" alt="Flip-flop transient simulation: clk, d, q and q-bar" width="860">
</p>

*Flip-flop simulation. Q takes the value of D only when `clk` falls.*

### 3. Counter simulation

<p align="center">
  <img src="images/wave_counter_schematic.png" alt="Schematic-level transient simulation of the counter" width="860">
</p>

*Schematic simulation with a 2 ns clock. Near 175 ns the count passes through 0 and all eight outputs go high together: 0 → 255.*

### 4. Layout

The counter is laid out as two rows of four flip-flops. The same flip-flop layout is repeated eight times, with supplies, stage-to-stage clocks and pins wired by hand.

Every transistor starts from one hand-worked device template:

<p align="center">
  <img src="images/device_template.svg" alt="Single-transistor layout template with all dimensions in micrometres" width="760">
</p>

| Shape | Width × height (µm) | | Spacing | Distance (µm) |
|---|---|---|---|---|
| Contact | 0.12 × 0.12 | | Poly to poly | 0.12 |
| Metal 1 pad | 0.24 × 0.24 | | Poly to metal | 0.04 |
| Oxide (active) | 0.66 × 0.24 | | Oxide or metal to implant edge | 0.18 |
| Poly gate | 0.10 × 0.60 | | | |
| P+ / N+ implant | 1.02 × 0.60 | | | |

### 5. DRC and LVS

| DRC | LVS |
|---|---|
| <img src="images/02_drc_clean.png" alt="DRC result: No DRC errors found" width="400"> | <img src="images/03_lvs_match.png" alt="LVS result: Schematic and Layout Match" width="400"> |
| No DRC errors found | Schematic and layout match, 0 mismatches |

### 6. Extraction and post-layout simulation

<p align="center">
  <img src="images/04_extracted_view.png" alt="Extracted view of the counter layout" width="860">
</p>

<p align="center">
  <img src="images/wave_counter_post_layout.png" alt="Post-layout transient simulation of the extracted counter" width="860">
</p>

*Post-layout simulation of the `av_extracted` view with the same 2 ns clock. The counter still steps down by 1 on every clock.*

Layout parasitics roughly double the ripple delay from `q0` to `q7`, from about 0.7 ns to about 1.6 ns. That still fits inside the 2 ns clock period.

## Key engineering problems and fixes

| Problem | Diagnosis | Fix / decision |
|---|---|---|
| **Shorted clock inverter in `dff1`.** The schematic check flagged `Pin "y" on instance "I8": shorted output`. | An extra wire joined the clock inverter's output back to `clk`. Master and slave would then open together, and the flip-flop would no longer be edge-triggered. | Removed the extra wiring. `clk` and clk′ are separate nets in the final schematic. |
| **Supply pins missing from the first NAND symbol.** The check reported that terminals `vdd` and `gnd` were not found in the symbol. | The first `nand` and `dff` cells did not bring their supplies out through the symbol. | Rebuilt the cells as `nand1`, `inverter1` and `dff1` with explicit `vdd` and `gnd` pins at every level. |
| **PMOS and NMOS gates do not line up in the NAND2 layout.** | The PMOS pair needs an output contact between its gates (0.32 µm gap). The series NMOS pair has no contact there, so its gates can sit closer (0.12 µm gap). | Kept the NMOS gates at the 0.12 µm poly spacing and added a small jog in the input-B poly. |

## Known limitations

- **No reset.** The power-up count is undefined.
- **Ripple delay.** The stages switch one after another, so the outputs pass through short invalid codes. A synchronous counter would avoid this.
- **500 MHz is the tested clock, not a measured maximum.** The simulations here use one clock frequency. There is no corner, temperature or Monte Carlo analysis.
- **No power figure.** Power was not characterised.
- **Area is not optimised.** There is open space between the flip-flops and the two rows.
- **Equal NMOS and PMOS widths.** Both are 240 nm wide. PMOS drive is weaker, so the inverter's pull-up is slower than its pull-down.

## Tools

- **Cadence Virtuoso Schematic Editor**: transistor-level and hierarchical schematics, symbols
- **Cadence Virtuoso Layout Suite**: full-custom layout
- **Cadence Assura**: DRC, LVS and the extracted view
- **Cadence Virtuoso ADE**: transient simulation before and after layout
- **Cadence GPDK090**: 90 nm generic process design kit

## Author

**Saifur Rahman**<br>
B.Sc. in Electrical & Electronic Engineering<br>
Chittagong University of Engineering and Technology (CUET)<br>
<br>
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Saifur%20Rahman-9f1239?logo=linkedin)](https://www.linkedin.com/in/saifur-rahman-913b8624b/)
[![Email](https://img.shields.io/badge/Email-saifurrahman0428%40gmail.com-b45309?logo=gmail&logoColor=white)](mailto:saifurrahman0428@gmail.com)
