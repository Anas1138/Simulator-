# DC Circuit Simulator

A DC circuit simulator that runs in a web browser (plain HTML, CSS and JavaScript).

Live link: [https://anas1138.github.io/Simulator-/](https://anas1138.github.io/Simulator-/)

## Current stage: Op-amp (Part 3)

- Schematic editor: place a DC voltage source, current source, resistors, ground and switch on a grid, connect them with wires, rotate, delete, undo, save and load
- Set values by typing (for example `4.7k`, `2M`, `4k7`, `20m`, `10u`) or with quick-value buttons; the result updates as you type
- Run: nodal analysis (modified nodal analysis, G·V = I) gives every node voltage, branch current, voltage across each part and a power balance table
- Mixed circuits solved: series, parallel, series-parallel, bridge, two sources, current source, and a practical source with internal resistance
- Wires connect at T-junctions (a blue dot marks the junction), and a new part can be attached to any point of an existing circuit
- Clear errors for a missing ground, floating node, open circuit, shorted source and two ideal voltage sources in parallel
- An open switch is handled correctly (no current flows, no false error)
- Self-Test button: compares the solver with 23 hand-calculated circuits and 7 error cases
- Switch: a Switches panel with big Open and Closed buttons that work while running, choose the state of a new switch, or click or tap it to flip, also while the circuit runs (open = 0 mA, closed = 6 mA in the 12 V, 1k + 1k test)
- Moving dots show the current direction and move faster for more current, with live labels on every part showing current and the voltage across it (for example 6 mA · 6 V)
- Rotate a part, or rotate the whole circuit (90° or 180°), delete, undo, save to a file and load it back (same circuit, same answer)
- Example "Switch Demo": 12 V, 1k + 1k, closed 6 mA and open 0 mA, flipped while running
- Meters: an ammeter (reads current in series) and a voltmeter (reads voltage across a part, does not load the circuit)
- Ideal op-amp (output limited to ±12 V, DC inputs): follower, inverting, non-inverting, summing and difference amplifiers from the lab manual. When the ideal result is beyond ±12 V the output stops at the limit and the op-amp is marked SATURATED
- Op-amp gain: the simulator shows the gain of the follower, inverting (−Rf/Rin), summing and non-inverting (1 + Rf/Rg) amplifiers, ideal and measured (Vout/Vin), on the schematic and in an Op-Amp Gain card
- Check My Answer: type your hand-calculated answer and the simulator tells you if it is right
- Extras: current source, power table, image export, example circuits, print

## Self-Test (hand calculation vs simulator)

The Self-Test button runs 23 circuits. Circuits 1 to 10 are below. Circuits 11 to 23 are the op-amp circuits in the next table.

| # | Circuit | Hand calculation | Match |
|---|---------|------------------|-------|
| 1 | 12 V, 1k + 1k | I = 6 mA, V(R2) = 6 V | Yes |
| 2 | 12 V, 1k + 2k | I = 4 mA, V(R2) = 8 V | Yes |
| 3 | 9 V, 300 Ω ‖ 600 Ω | 30 + 15 = 45 mA | Yes |
| 4 | 10 V, 100 + 220 + 330 Ω | I = 15.385 mA, V(R3) = 5.077 V | Yes |
| 5 | 12 V, 1k + (2k ‖ 2k) | I = 6 mA, 3 mA per branch | Yes |
| 6 | Balanced bridge, 10 V | V(L) = V(R) = 6.667 V, I(R5) = 0 | Yes |
| 7 | 15 V and 5 V sources | V = 8 V; 7, 4, 3 mA | Yes |
| 8 | 20 mA into 1k ‖ 1k | V = 10 V, 10 mA each | Yes |
| 9 | 12 V, Rs = 2 Ω, 100 + 900 Ω | I = 11.976 mA | Yes |
| 10 | 10 V + 2 mA source, 1k, 2k | V = 8 V; 2 mA, 4 mA | Yes |

## Op-amp circuits (hand calculation vs simulator)

| Circuit | Hand calculation | Simulator |
|---------|------------------|-----------|
| Follower on a 12 V divider (6k, 3k, 1k, 1k, 1k) | 6, 3, 2, 1 V | 6, 3, 2, 1 V |
| Inverting, 1 V in, Rin 1k, Rf 1k / 5k / 10k | −1, −5, −10 V | −1, −5, −10 V |
| Non-inverting, 3 V in, 1k to ground, Rf 1k / 2k / 3k | 6, 9, 12 V | 6, 9, 12 V |
| Summing, 9 V and 1 V through 1k each, Rf 1k | −10 V | −10 V |
| Summing with 4 V instead of 1 V | −13 V, stops at −12 V | −12 V (saturated) |
| Difference, 9 V to + via 470/470, 3 V to − via 1k, Rf 1k | 6 V | 6 V |

## Gain of the inverting and non-inverting amplifiers

| Circuit | Ideal gain | Measured Vout / Vin |
|---------|------------|---------------------|
| Inverting, Rin 1k, Rf 1k / 5k / 10k | −1 / −5 / −10 | −1 / −5 / −10 |
| Non-inverting, Rg 1k, Rf 1k / 2k / 3k | 2 / 3 / 4 | 2 / 3 / 4 |
| Follower | 1 | 1 |

The inverting amplifier reverses the sign: a positive input gives a negative output (Vout = −(Rf/Rin)·Vin). The non-inverting amplifier and the follower keep the sign. The Op-Amp Gain card explains this for the circuit on the screen.

## Progress

- [x] Setup: series circuit, 12 V with two 1 kΩ gives 6 mA
- [x] Solver: series, parallel, mixed and bridge circuits solved, 10 circuits match hand calculations
- [x] Editor: rotate, delete, undo, save and load
- [x] Animation: moving current dots, live labels, switch that flips while running
- [x] Op-amp: ideal op-amp with ±12 V limit and the lab manual circuits
- [ ] Finish: tag v1.0

Release: v1.0

Built with an AI assistant. See PROMPTS.md.
