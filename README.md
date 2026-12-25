# DC Circuit Simulator

A DC circuit simulator that runs in a web browser (plain HTML, CSS and JavaScript).

Live link: [https://anas1138.github.io/Simulator-/](https://anas1138.github.io/Simulator-/)

## Current stage: Editor and Animation

- Schematic editor: place a DC voltage source, current source, resistors, ground and switch on a grid, connect them with wires, rotate, delete, undo, save and load
- Set values by typing (for example `4.7k`, `2M`, `4k7`, `20m`, `10u`) or with quick-value buttons; the result updates as you type
- Run: nodal analysis (modified nodal analysis, G·V = I) gives every node voltage, branch current, voltage across each part and a power balance table
- Mixed circuits solved: series, parallel, series-parallel, bridge, two sources, current source, and a practical source with internal resistance
- Wires connect at T-junctions (a blue dot marks the junction), and a new part can be attached to any point of an existing circuit
- Clear errors for a missing ground, floating node, open circuit, shorted source and two ideal voltage sources in parallel
- An open switch is handled correctly (no current flows, no false error)
- Self-Test button: compares the solver with 10 hand-calculated circuits and 6 error cases
- Switch: a Switches panel with big Open and Closed buttons that work while running, choose the state of a new switch, or click or tap it to flip, also while the circuit runs (open = 0 mA, closed = 6 mA in the 12 V, 1k + 1k test)
- Moving dots show the current direction and move faster for more current, with live labels on every part showing current and the voltage across it (for example 6 mA · 6 V)
- Rotate a part, or rotate the whole circuit (90° or 180°), delete, undo, save to a file and load it back (same circuit, same answer)
- Example "Switch Demo": 12 V, 1k + 1k, closed 6 mA and open 0 mA, flipped while running
- Meters: an ammeter (reads current in series) and a voltmeter (reads voltage across a part, does not load the circuit)
- Extras: current source, power table, image export, example circuits, print

## Self-Test (hand calculation vs simulator)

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

## Progress

- [x] Setup: series circuit, 12 V with two 1 kΩ gives 6 mA
- [x] Solver: series, parallel, mixed and bridge circuits solved, 10 circuits match hand calculations
- [x] Editor: rotate, delete, undo, save and load
- [x] Animation: moving current dots, live labels, switch that flips while running
- [ ] Finish

Built with an AI assistant. See PROMPTS.md.
