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

### Prompt 2.4: new parts do not connect to an existing circuit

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

### Prompt 2.5: power total shows MW instead of mW

```
[Screenshot of the Power Balance card] Why does it show the total power as
MW? It should show mW. Please help.
```

**What I got:** The calculation was correct (48 mW, matching 12 V x 4 mA). The wrong unit was only a display problem. The "Power Balance" heading is styled in capital letters, and the total badge sits inside that heading, so it inherited the capitals and "mW" appeared as "MW" (which looks like megawatts). The AI added one CSS rule so the badge keeps its original letter case.

**Test:** 12 V source with R1 = 1k and R2 = 2k. Hand calculation: I = 4 mA, P(V1) = 12 V x 4 mA = 48 mW, P(R1) = 4 mA squared x 1k = 16 mW, P(R2) = 4 mA squared x 2k = 32 mW, total 48 mW. The badge now shows "Total: 48 mW".

**Worked?** Yes. Only the display changed; the Self-Test still passes.

---

### Prompt 2.6: instructor feedback, clicking exactly on the end of a part

```
My instructor's feedback says: "When I clicked exactly on the end of a part to
start a new part there, nothing happened; I had to click slightly to one side.
The part's line covers the dot, so let clicks pass through part lines while a
placing tool is chosen." Solve this problem and give me a new index.html with
the same name.
```

**What I got:** The fix from Prompt 2.4 was checked against the instructor's exact case. While a placing tool is active (Wire, Resistor, Switch, Ground, Source), the lines of existing wires and parts ignore clicks, and the grid points stay on top. A click on the exact end of a part now starts the new part there.

**Test:** A circuit with a source, wires, a resistor and a switch. For each of the 5 placing tools, I clicked or tapped the exact end of an existing part at 5 different points, with both mouse and touch (25 checks each).

- Before the fix: 0 of 25 worked (the click landed on the part's line).
- After the fix: 25 of 25 worked, and the new part started exactly on that point.

**Worked?** Yes. The Self-Test and all presets still pass.

---

## Summary so far

| Week | Prompts | Worked |
|------|---------|--------|
| 1 | 1 | 1 |
| 2 | 6 | 6 |
