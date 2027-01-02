# PROMPTS.md

Project: DC Circuit Simulator (plain HTML, CSS, JavaScript)
AI assistant used: Claude

Every prompt I used is listed below with the result and whether it worked.

---

## Week 1 (26 Nov - 2 Dec): Setup and first prompt

### Prompt 1.1: first prompt (from the project brief)

```
Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid
where I can place a DC voltage source, resistors, a ground and wires, connect
them, and set their values. Add a Run button that solves the circuit with
nodal analysis and prints every node voltage and branch current. Start with
the simplest version that works for one source and two resistors in series,
and explain the code structure before writing it.
```

**What I got:** An explanation of the code structure (grid, circuit data, solver, drawing), then one HTML file with a grid, source, resistors, ground, wires and a Run button.

**Test:** 12 V source with two 1 kΩ resistors in series.
Hand calculation: I = 12 / (1k + 1k) = 6 mA.
Simulator result: 6 mA.

**Worked?** Yes. The 6 mA check passes.

### Week 1 checklist

- [x] Own GitHub repository created, instructor added as collaborator
- [x] First prompt given to the AI assistant
- [x] 12 V / 2 x 1 kΩ series test gives 6 mA
- [x] Commit made, PROMPTS.md started, screenshot posted in the group

---

## Week 2 (3 - 9 Dec): Solver

### Prompt 2.1: finish the solver milestone

```
This is my DC circuit simulator project. Week 1 is done. Move it forward for
week 2 (the Solver milestone): nodal analysis, mixed circuits (voltage and
current sources, series and parallel resistors) and clear error messages for
a floating node, a shorted source and a missing ground. Read my existing
solver first, then add what is missing. Check it against hand calculations.
```

**What I got:**

1. **Bug fix:** Opening a switch gave a false "Floating node" error. Now the circuit solves, current is 0, and a note says which node is a dead end because of the open switch.
2. **Clearer error messages** for:
   - Missing ground
   - Shorted source
   - Floating node (a part group with no path to Ground, with part IDs listed)
   - Source with a loose terminal (open circuit)
   - Two ideal voltage sources in parallel
3. **Self-Test button:** Compares the solver with 10 hand-calculated circuits and checks 6 error cases. The hand calculation is shown in the table for each circuit.

**Self-Test results (10 circuits, hand calculation vs solver):**

| # | Circuit | Hand calculation | Match |
|---|---------|------------------|-------|
| 1 | Series, equal R (12 V, 1k + 1k) | I = 6 mA, V(R2) = 6 V | Yes |
| 2 | Voltage divider (12 V, 1k + 2k) | I = 4 mA, V(R2) = 8 V | Yes |
| 3 | Parallel (9 V, 300 Ω ‖ 600 Ω) | 30 mA + 15 mA = 45 mA | Yes |
| 4 | Three in series (10 V, 100 + 220 + 330 Ω) | I = 15.385 mA, V(R3) = 5.077 V | Yes |
| 5 | Series-parallel (12 V, 1k + 2k ‖ 2k) | I = 6 mA, 3 mA per branch | Yes |
| 6 | Balanced bridge (10 V) | V(L) = V(R) = 6.667 V, I(R5) = 0 | Yes |
| 7 | Two sources (15 V and 5 V) | V = 8 V; 7 mA, 4 mA, 3 mA | Yes |
| 8 | Current source (20 mA into 1k ‖ 1k) | V = 10 V, 10 mA each | Yes |
| 9 | Real battery (12 V, Rs = 2 Ω, 100 + 900 Ω) | I = 11.976 mA | Yes |
| 10 | Mixed V + I source (10 V, 2 mA, 1k, 2k) | V = 8 V; 2 mA, 4 mA | Yes |

**Error cases:** all 6 behave correctly (missing ground, shorted source, floating loop, source with loose end, parallel ideal sources, open switch accepted as valid).

**Worked?** Yes. All 10 circuits match and all 6 error cases pass.

**Note for viva:** I read the `solve()` function. It merges wires and closed switches into one node, picks ground as 0 V, builds the matrix with one row per node plus one row per voltage source (MNA, G·V = I), and solves it by Gaussian elimination with pivoting.

---

### Prompt 2.2: value editing

```
In this simulator the values of sources and components do not change. The
feature must work so that I can change any value as I like.
```

**What I got:** The value editing code already existed, but on a phone the Properties panel was at the very bottom of the page, far below the board, and a value was only applied on Enter or when the field lost focus. The AI added a quick editor directly under the board:

- Tap a resistor, voltage source or current source and its value field appears right under the schematic.
- The value applies while typing and the results update live.
- Quick-value chips (for example 1k, 2.2k, 4.7k for resistors) and a Set button.
- Better value parsing: 4.7k, 2M, 4k7, 20m, 10u, 1e3, 5mA, 10kΩ.
- Clear message for invalid input, and resistance must be greater than 0.
- Switches get an Open/Close button. Undo reverts a value change in one step.

**Test:** R1 = 4k7 with 12 V and R2 = 2k gives I = 12 / 6.7k = 1.791 mA. V1 = 24 V with R1 = 1k, R2 = 3k3 gives I = 24 / 4.3k = 5.581 mA. Both match the simulator.

**Worked?** Yes. The Self-Test still passes after this change.

---

### Prompt 2.3: wire junction bug (from screenshots)

```
[Two screenshots of the simulator] A wire drawn from the middle of the top
wire down to the bottom wire looks like it shorts V1, but the simulator shows
4 mA and no error. When I put a resistor R6 in the same place, it is not
included in the result either. Fix it.
```

**What I got:** The cause was that a wire only connected at its two end points. A part or wire ending on a grid point in the middle of a longer wire looked connected but was not. The AI fixed the solver so a wire now also connects to any part end or ground on a grid point along its length (T-junction). A blue dot marks each junction on the schematic.

**Test (V1 = 12 V, R4 = 1k, R2 = 2k, middle branch between the top and bottom wires):**

- Middle branch = R6 (1 kΩ): I(R6) = 12/1k = 12 mA; I(R4) = I(R2) = 12/3k = 4 mA; I(V1) = 16 mA. Simulator: 16 mA, 12 mA, 4 mA. Match.
- Middle branch = plain wire: V1 is shorted. Simulator: "Shorted source (V1)" error. Match.

**Worked?** Yes. The Self-Test and all presets still pass.

---

### Prompt 2.4: new parts added to an existing circuit do not connect

```
In one screenshot I shorted the source but the circuit still runs as before.
In another I added a resistor in parallel and it does not operate. I think the
grid points are not connected whenever I add something new to an existing
circuit. Correct this.
```

**What I got:** The same root cause as Prompt 2.3 (a wire only connected at its two end points). The fix covers every case where a new wire, part or ground lands on a grid point along an existing wire. The AI also added a note when a wire touches both ends of a resistor ("R is bypassed, no current flows").

**Test (built with real clicks: V1 = 10 V, long top and bottom wires, R = 2k, then a new 1k resistor added in the middle):** I(2k) = 10/2k = 5 mA; I(1k) = 10/1k = 10 mA; I(V1) = 15 mA. Simulator: 5 mA, 10 mA, 15 mA. Match. Adding a plain wire in the middle gives the "Shorted source" error.

**Worked?** Yes. Self-Test and all presets still pass.

---

### Prompt 2.5: new parts do not connect to an existing circuit

```
In the screenshots I shorted the source, but the rest of the circuit still
runs as before. A short circuit should not do that. In another screenshot I
added a resistor in parallel and it does not operate either. I think the grid
points are not connecting. Whenever I add something new to a circuit that is
already built, the points do not connect. Fix this.
```

**What I got:** Two causes were found and fixed.

1. In the placement tools (Wire, Resistor, Source, Ground), the lines of existing wires and parts sat on top of the grid points and swallowed the click or tap. A new part could not start or end on a point that was already used. Now the grid points are always on top while a placement tool is active.
2. A wire only connected at its two end points. Now a wire also connects to any part end or ground on a grid point along its length (T-junction), with a blue dot shown at the junction (see Prompt 2.3).

**Test (V = 10 V, R3 = R4 = 1k in series, built only with taps, then parts added):**

- Base circuit: I = 10 / 2k = 5 mA. Simulator: 5 mA.
- Add a 1k resistor across the source: extra current 10 / 1k = 10 mA, total 15 mA. Simulator: 15 mA.
- Add a plain wire across the source: "Shorted source" error. Simulator: error shown.

**Worked?** Yes, with both mouse and touch. The Self-Test and all presets still pass.

---

### Prompt 2.6: power total shows MW instead of mW

```
[Screenshot of the Power Balance card] Why does it show the total power as
MW? It should show mW. Please help.
```

**What I got:** The calculation was correct (48 mW, matching 12 V x 4 mA). The wrong unit was only a display problem. The "Power Balance" heading is styled in capital letters, and the total badge sits inside that heading, so it inherited the capitals and "mW" appeared as "MW" (which looks like megawatts). The AI added one CSS rule so the badge keeps its original letter case.

**Test:** 12 V source with R1 = 1k and R2 = 2k. Hand calculation: I = 4 mA, P(V1) = 12 V x 4 mA = 48 mW, P(R1) = 4 mA squared x 1k = 16 mW, P(R2) = 4 mA squared x 2k = 32 mW, total 48 mW. The badge now shows "Total: 48 mW".

**Worked?** Yes. Only the display changed; the Self-Test still passes.

---

### Prompt 2.7: instructor feedback, clicking exactly on the end of a part

```
My instructor's feedback says: "When I clicked exactly on the end of a part to
start a new part there, nothing happened; I had to click slightly to one side.
The part's line covers the dot, so let clicks pass through part lines while a
placing tool is chosen." Solve this problem and give me a new index.html with
the same name.
```

**What I got:** The fix from Prompt 2.5 was checked against the instructor's exact case. While a placing tool is active (Wire, Resistor, Switch, Ground, Source), the lines of existing wires and parts ignore clicks, and the grid points stay on top. A click on the exact end of a part now starts the new part there.

**Test:** A circuit with a source, wires, a resistor and a switch. For each of the 5 placing tools, I clicked or tapped the exact end of an existing part at 5 different points, with both mouse and touch (25 checks each).

- Before the fix: 0 of 25 worked (the click landed on the part's line).
- After the fix: 25 of 25 worked, and the new part started exactly on that point.

**Worked?** Yes. The Self-Test and all presets still pass.

---

### Prompt 2.8: Part 2 checklist (editor and animation) from the instructor

```
My instructor's Part 2 checklist (editor and animation): rotate, delete and
undo, save / reload / load (same circuit, same answer); switch open 0 mA,
closed 6 mA, flips while running; moving current dots (direction, faster for
more current) and live V/I labels; one extra. Check every item in my
simulator and fix what does not work.
```

**What I got:** Each item was tested in the browser with a 12 V source, a switch and two 1 kΩ resistors in series.

- Rotate: the selected part turns 90 degrees. Works.
- Delete and Undo: 5 parts, delete gives 4, undo gives 5 again. Works.
- Save, Clear, Load: the same node voltages (0 V, 12 V, 6 V) after loading the saved file. Works.
- Moving dots and live labels: the dots follow the current direction, and the speed grows with current (cycle time 0.83 s at 6 mA, 0.63 s at 8 mA). Labels show the live current (6 mA) and voltage. Works.
- Extras already in the project: current source, power table, image export, example circuits.
- **Switch bug found and fixed:** with a mouse, clicking a switch only selected it and did not flip it (the click event never arrived because the drawing is redrawn on mouse press). On a phone it worked. Now a plain press and release on a switch flips it with mouse and touch, also while running. Dragging a switch does not flip it, and Undo reverts a flip.

**Test:** 12 V, 1k + 1k with the switch. Hand calculation: closed I = 12 / 2k = 6 mA, open I = 0 mA. Simulator, with mouse and touch: tap 1 = 0 mA, tap 2 = 6 mA, tap 3 = 0 mA.

**Worked?** Yes. The Self-Test, the presets and the placing-tool test (25 of 25) still pass.

---

### Prompt 2.9: rotate the whole circuit

```
Give me the index.html in which I can rotate the circuit.
```

**What I got:** Two new buttons next to "Rotate 90°". "Rotate 90°" still turns only the selected part. "Rotate Circuit" turns the whole circuit 90° clockwise, and "Circuit 180°" turns it upside down. Parts, wires and ground move together and stay connected. The circuit is re-centred on the grid, Undo reverts a rotation, and if a circuit is too wide to turn 90° on the 15 x 8 grid a message says so and suggests narrowing it or using 180°.

**Test:** All 6 example circuits (divider, parallel, bridge, super, battery, Norton). After each 90° turn the node voltages stayed identical, four turns gave back the same shape, 180° kept the same answer, every part stayed inside the grid, and Undo restored the previous position.

**Worked?** Yes. The Self-Test, the placing-tool test and the switch test still pass.

---

### Prompt 2.10: Rotate 90 button should rotate the circuit

```
Rotate 90°. (The Rotate 90° button was greyed out and did nothing until a part
was selected. I want it to rotate the circuit.)
```

**What I got:** The existing "Rotate 90°" button now works in two ways. With a part selected, it turns only that part. With nothing selected, it turns the whole circuit 90° clockwise. The R key does the same. The button is only disabled when the board is empty.

**Test:** Divider example, nothing selected: one tap turns the whole circuit and the node voltages stay the same. With R1 selected: only R1 changes. Key R with nothing selected: the circuit turns. Empty board: button disabled.

**Worked?** Yes. The Self-Test and the earlier tests still pass.

---

### Prompt 2.11: live V/I labels

```
Live V/I labels
(from the instructor's Part 2 list: moving current dots and live V/I labels)
```

**What I got:** Before, a part only showed its current, and nothing at all when the current was zero (an open switch showed no label). Now every part (resistor, switch, current source) shows both the live current and the voltage across it, for example "6 mA · 6 V". The voltage source shows its current. Zero current shows "0 mA" instead of nothing. All labels update live when a value changes or the switch is flipped.

**Test:** 12 V, switch, R1 = 1k, R2 = 1k in series.
Hand calculation, switch closed: I = 6 mA, V(R1) = V(R2) = 6 V, V(switch) = 0 V. Simulator: "6 mA · 6 V" on both resistors and "6 mA · 0 V" on the switch.
Switch open: I = 0 mA and the full 12 V is across the switch. Simulator: "0 mA · 12 V" on the switch, "0 mA" on the others.
R2 changed to 2k: I = 12 / 3k = 4 mA, V(R1) = 4 V, V(R2) = 8 V. Simulator: "4 mA · 4 V" and "4 mA · 8 V".

**Worked?** Yes.

---

### Prompt 2.12: switch options Open or Closed

```
Make the options in the switch open or close.
```

**What I got:** The switch used one toggle button that said "Open Switch" or "Close Switch", which was confusing. Now there are clear options:

- A two-button choice "Open (0 mA)" and "Closed" under the schematic and in the Properties panel. The active state is highlighted, and tapping the state it already has changes nothing.
- A dropdown "Closed / Open" next to the Switch tool that sets the state of a new switch when it is placed.
- Tapping the switch on the schematic still flips it, also while running.

**Test:** 12 V, switch, R1 = 1k, R2 = 1k in series. Hand calculation: closed 12 V / 2k = 6 mA, open 0 mA. Simulator, mouse and touch: Open gives 0 mA, Open again stays 0 mA, Closed gives 6 mA, in both places. New switch placed with the dropdown on Open is open, and with Closed is closed.

**Worked?** Yes. The Self-Test and the earlier tests still pass.

---

### Prompt 2.13: ready example for "open 0 mA, closed 6 mA, flips while running"

```
[Screenshot of the instructor's Part 2 list] Look at the 2nd point: Switch:
open 0 mA, closed 6 mA, flips while running.
```

**What I got:** The switch already worked, but no example circuit gave exactly 6 mA (the divider example gives 4 mA). The AI added an example "0. Switch Demo (12 V, 1k + 1k: closed 6 mA, open 0 mA)" to the example list. One tap loads the circuit and starts it running.

**Test:** Hand calculation: closed I = 12 V / (1k + 1k) = 6 mA, open I = 0 mA. Simulator, mouse and touch: loaded = 6 mA (N1 = 12 V, N2 = 6 V), tap on the switch = 0 mA (label "0 mA · 12 V" on the switch), tap again = 6 mA. All while running.

**Worked?** Yes. The Self-Test and the earlier tests still pass.

---

### Prompt 2.14: flips while running did not work on my phone

```
Flips while running.
(The switch did not flip for me when I tapped it on my phone while the
circuit was running.)
```

**What I got:** On a phone the schematic is small, so the tap area of the switch was only about 9 pixels wide, and a small finger movement can cancel a tap. The AI made two changes:

- A new "Switches" panel directly under the schematic. Every switch in the circuit gets big Open and Closed buttons with its live reading (for example "6 mA · 0 V"). It works while the circuit is running and needs no precise tap on the drawing.
- The tap area of every part on the schematic is wider.

**Test:** "Switch Demo" example, 12 V, 1k + 1k. Hand calculation: closed 6 mA, open 0 mA. Simulator, mouse and touch, while running: loaded = 6 mA, Open button = 0 mA (reading "0 mA · 12 V"), Closed button = 6 mA.

**Worked?** Yes. The Self-Test and the earlier tests still pass.

---

### Prompt 2.15: add meters (point 4 of the instructor's list)

```
Add the meters, ammeter and so on, that are mentioned in the 4th point.
```

**What I got:** Two new tools in the toolbar, with a new example "00. Meters Demo".

- **Ammeter (A):** placed in series. It acts like an ideal wire (no voltage drop) and shows the current through it, live.
- **Voltmeter (V):** placed across two points. It does not change the circuit (ideal, infinite resistance) and shows the voltage between its two ends, live. A voltmeter that is not connected to the circuit says "not connected" instead of a wrong 0 V.
- Both can be rotated, deleted, saved and loaded. Meters are not counted as switches, and they do not appear in the power table. The result table lists the voltmeter reading.

**Test:** 12 V, ammeter, R1 = 1k, R2 = 2k in series, voltmeter across R2.
Hand calculation: I = 12 / 3k = 4 mA, V(R2) = 4 mA x 2k = 8 V.
Simulator: ammeter 4 mA, voltmeter 8 V, and R1, R2 still carry 4 mA (the voltmeter did not change the circuit).
Built by hand with the tools: 10 V, ammeter, R1 = 1k, R2 = 1k, voltmeter across R1. Hand calculation: I = 5 mA, V(R1) = 5 V. Simulator: 5 mA and 5 V.

**Worked?** Yes, with mouse and touch. The Self-Test and the earlier tests still pass.

---

### Prompt 2.16: complete point 4 (the extra) with "check my answer"

```
Please complete the 4th point as well.
```

**What I got:** The extra was already covered by the power table, image export, current source, example library and meters. To cover every item in the instructor's list, the AI added a "Check My Answer" card under the power table. I pick a quantity (for example "R1 current"), type my hand-calculated answer, choose the unit and tap Check. The simulator says "Correct" (within 1%) or "Not correct" and whether my answer is too high or too low. "Show simulator answer" reveals the value.

**Test:** 12 V, 1k + 1k. Hand calculation: I = 6 mA, N2 = 6 V. Typing 6 mA gives "Correct", 5 mA gives "Not correct, too low", 0.006 A gives "Correct", text like "abc" gives a message asking for a number, N2 = 6 V gives "Correct".

**Worked?** Yes. The Self-Test and the earlier tests still pass.

---

## Week 3 (by Mon 4 Jan): Op-amp

### Prompt 3.1: ideal op-amp and the lab manual circuits

```
[Screenshot of the instructor's Part 3 list: op-amp (ideal, output limited to
±12 V; lab manual circuits, DC inputs): follower on a 12 V divider (6k, 3k, 1k,
1k, 1k): 6, 3, 2, 1 V; inverting, 1 V in, Rin 1 kΩ, Rf 1k/5k/10k: −1, −5,
−10 V; non-inverting, 3 V in, 1 kΩ to ground, Rf 1k/2k/3k: 6, 9, 12 V; summing,
9 V and 1 V through 1 kΩ each, Rf 1 kΩ: −10 V (with 4 V: stops at −12 V);
difference, 9 V to + via 470/470 Ω, 3 V to − via 1 kΩ, Rf 1 kΩ: 6 V; tag v1.0
and add a working GitHub Pages link to the README.]
Please add the functions in the files and prompts according to this. The
prompts should be with week 3.
```

**What I got:**

- **New part: Op-Amp** (toolbar button, key 7). Click the middle of the input side, then the output point (at least 3 squares away). The top pin is "−" (inverting) and the bottom pin is "+" when it points right. It can be rotated, moved, deleted, renamed, saved and loaded.
- **Ideal model in the solver:** infinite gain, no input current, V(+) = V(−) while the output is inside its limit. The output limit is ±12 V and can be edited (Properties or the box under the board). When the result would go beyond the limit, the output is held at the limit, the triangle turns red and the label says "SATURATED". The solver checks the state again after each solve until it settles.
- **Error messages:** an op-amp pin that is not wired gives "Op-amp U1: its non-inverting (+) input ... is not connected".
- **Wire currents and the power table** include the op-amp output, so delivered power equals dissipated power (6 mW = 6 mW in the inverting example).
- **Examples 7 to 14** (list "Part 3: Op-amp"): follower on the 12 V divider at taps 6, 3, 2 and 1 V; inverting; non-inverting; summing; difference. Each has a voltmeter M1 on the output. Changing Rf live (for example 1k, 5k, 10k) updates the output.
- **Self-Test** now has 23 circuits (13 new op-amp circuits with hand calculations) and 7 error cases.

**Test (hand calculation vs simulator, all match):**

| # | Circuit | Hand calculation | Simulator |
|---|---------|------------------|-----------|
| 11 | Follower, tap after 6k | 12 − 6 = 6 V | 6 V |
| 12 | Follower, tap after 6k + 3k | 12 − 9 = 3 V | 3 V |
| 13 | Follower, tap after 6k + 3k + 1k | 12 − 10 = 2 V | 2 V |
| 14 | Follower, tap after 6k + 3k + 1k + 1k | 12 − 11 = 1 V | 1 V |
| 15 | Inverting, 1 V, Rin 1k, Rf 1k | −(1k/1k)·1 = −1 V | −1 V |
| 16 | Inverting, Rf 5k | −5 V | −5 V |
| 17 | Inverting, Rf 10k | −10 V | −10 V |
| 18 | Non-inverting, 3 V, Rg 1k, Rf 1k | (1 + 1)·3 = 6 V | 6 V |
| 19 | Non-inverting, Rf 2k | (1 + 2)·3 = 9 V | 9 V |
| 20 | Non-inverting, Rf 3k | (1 + 3)·3 = 12 V (at the limit) | 12 V |
| 21 | Summing, 9 V and 1 V, 1k each, Rf 1k | −1k·(9 mA + 1 mA) = −10 V | −10 V |
| 22 | Summing, 9 V and 4 V | −13 V is beyond the limit, stops at −12 V | −12 V (saturated) |
| 23 | Difference, 9 V (470/470) and 3 V (1k), Rf 1k | 4.5·2 − 3 = 6 V | 6 V |

**Worked?** Yes, with mouse and touch. The Self-Test (23/23 circuits, 7/7 error cases) and the earlier tests still pass. One drawing problem was found and fixed during testing: the "−" sign on the inverting pin was hidden behind the feedback wire in the follower.

**Tag and link:** the GitHub Pages link is in the README. The v1.0 tag is created on GitHub (Releases, Create a new release, tag v1.0).

---

### Prompt 3.2: show the gain of the inverting and non-inverting amplifiers

```
No, the one that also shows the gain of both the inverting and the
non-inverting operational amplifiers.
```

**What I got:** The simulator now recognises the op-amp circuit by itself and shows its gain in three places:

- **On the schematic,** under the op-amp, for example "Gain = −5".
- **A new "Op-Amp Gain" card** with the type of amplifier, the ideal gain from the formula and the measured gain Vout / Vin. Follower: gain 1. Inverting: −Rf/Rin. Non-inverting: 1 + Rf/Rg. Summing: the gain of each input (−Rf/R1, −Rf/R2). When the output is saturated, the card says so and the measured gain is lower than the ideal one.
- **Check My Answer** has a new choice "U1 gain (Vout / Vin)", so I can type my own calculated gain and check it.

**Test (hand calculation vs simulator):**

| Circuit | Ideal gain (formula) | Measured Vout / Vin |
|---------|----------------------|---------------------|
| Inverting, Rin 1k, Rf 1k | −1k/1k = −1 | −1 V / 1 V = −1 |
| Inverting, Rf 5k | −5 | −5 V / 1 V = −5 |
| Inverting, Rf 10k | −10 | −10 V / 1 V = −10 |
| Inverting, Rf 13k (beyond the limit) | −13 | −12 V / 1 V = −12 (saturated) |
| Non-inverting, Rg 1k, Rf 1k | 1 + 1 = 2 | 6 V / 3 V = 2 |
| Non-inverting, Rf 2k | 1 + 2 = 3 | 9 V / 3 V = 3 |
| Non-inverting, Rf 3k | 1 + 3 = 4 | 12 V / 3 V = 4 |
| Follower on the 12 V divider | 1 | 6 V / 6 V = 1 |

Check My Answer: typing −5 for the inverting example and 3 for the non-inverting example both give "Correct", and a wrong answer says "too high" or "too low".

**Worked?** Yes. The Self-Test (23/23 circuits, 7/7 error cases) and the earlier tests still pass.

---

### Prompt 3.3: why is the inverting output negative?

```
Why is the voltage output negative in the inverting amplifier, when in the
file it comes positive? Give me new files according to it.
```

**What I got:** An explanation first. The inverting amplifier flips the sign: the input goes through Rin to the inverting (−) pin with the + pin on ground, so Vout = −(Rf / Rin) × Vin. With Vin = +1 V and Rf = 5k the output is −5 V, and the simulator does show −5 V (voltmeter, node N3 and the "Vout" label). A positive output appears when the source is connected the wrong way round (Vin = −1 V) or when the input goes to the + pin, which makes a non-inverting amplifier. The labels on resistors only show the size of the current and voltage across them, with no sign.

To make this clear in the program, the Op-Amp Gain card now has a sentence about the sign. Inverting: "the output has the opposite sign to the input. Vin = 1 V (positive) gives Vout = −5 V (negative)". If the source is reversed it says the input is negative, so the output is positive, and tells me to check the + end of the source. Non-inverting and follower: "the output has the same sign as the input".

**Test:** Inverting example, Rin 1k, Rf 5k. Hand calculation: Vout = −(5k / 1k) × 1 V = −5 V. Simulator: −5 V and the card says positive input gives negative output. With the source reversed: Vin = −1 V, Vout = +5 V, and the card says the input is negative. Non-inverting, 3 V, Rf 2k: Vout = 9 V, same sign.

**Worked?** Yes. The Self-Test (23/23 circuits, 7/7 error cases) still passes.

---

## Summary so far

| Week | Prompts | Worked |
|------|---------|--------|
| 1 | 1 | 1 |
| 2 | 16 | 16 |
| 3 | 3 | 3 |
