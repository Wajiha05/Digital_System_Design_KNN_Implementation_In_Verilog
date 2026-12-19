# KNN Classifier in Verilog (FSM + Datapath)

A hardware implementation of a **K-nearest-neighbours classifier (K = 7)** in Verilog. A controller FSM sequences a datapath that compares a 2-D query point against a stored 64-point dataset, selects the 7 closest points by squared Euclidean distance, and outputs the majority class.

Built as a *Digital System Design* course project and verified in behavioural simulation with Vivado XSim (also reproduced with Icarus Verilog).

## At a glance

| Item | Value |
|---|---|
| Algorithm | K-nearest neighbours, K = 7, majority vote |
| Input features | 2 (`x_in`, `y_in`), 16-bit unsigned each |
| Classes | 2: `0` = Small, `1` = Large |
| Stored dataset | 64 labelled points (32 per class) in `mem_db.mem` |
| Distance metric | Squared Euclidean (the square root is not needed for ranking) |
| Architecture | Top-level wrapper + 7-state controller FSM + datapath |
| Latency | `done` goes high after 6 clock edges, counting the edge that samples `start` |
| Verification | Self-checking testbench, 6 query points |

## Architecture

`knn_top` (`Knn_top.v`) connects the controller (`controller` module in `Knn_controller.v`) to the datapath (`knn_datapath` module in `Knn_datapath.v`). The controller raises one control signal per state; the datapath does the work.

| Port | Dir | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | Clock |
| `rst` | in | 1 | Synchronous, active-high reset |
| `start` | in | 1 | Begin a classification (hold until the FSM leaves `IDLE`) |
| `x_in` | in | 16 | Query point, x coordinate |
| `y_in` | in | 16 | Query point, y coordinate |
| `class_out` | out | 1 | Predicted class (`0` = Small, `1` = Large); holds its value until the next classification |
| `done` | out | 1 | High while the FSM is in `DONE`; `class_out` is valid |

**Usage:** keep `x_in`/`y_in` stable, pulse `start`, wait for `done`, read `class_out`, then drop `start` to return to `IDLE`.

### Datapath

<p align="center">
  <img src="data_path.png" alt="Datapath block diagram" width="520">
</p>

### Controller FSM

<p align="center">
  <img src="controller%20fsm.png" alt="Controller FSM state diagram" width="760">
</p>

| State | Code | Control signal | What the datapath does |
|---|---|---|---|
| `IDLE` | `0000` | none | Waits for `start` |
| `LOAD` | `0001` | `load` | Copies `mem_db` into `data_x[]`, `data_y[]`, `mem_class[]` |
| `COMPUTE` | `0010` | `compute` | For all 64 points: `dx = data_x - x_in`, `dy = data_y - y_in`, `distance = dx² + dy²` |
| `UPDATE_TOPK` | `0011` | `update_topk` | Scans all distances and keeps the 7 smallest in `top_7[]` by evicting the current largest entry when a closer point is found |
| `NEXT` | `0100` | `next` | Counts Small (`class_s`) and Large (`class_lg`) labels among the 7 neighbours |
| `CLASSIFY` | `0101` | `classify` | `class_out = (class_s > class_lg) ? 0 : 1`; sets the result |
| `DONE` | `0110` | `done` | Holds `done` high until `start` is released, then returns to `IDLE` |

Because K = 7 is odd and there are only two classes, the vote can never tie.

## Dataset format (`mem_db.mem`)

Each line is one 33-bit binary word, loaded with `$readmemb`:

```
bit 32      bits 31:16     bits 15:0
class       y              x            (as the RTL reads it)
```

Class `0` points have coordinates between 0 and 108; class `1` points between 304 and 492, giving two well-separated clusters.

> **Note:** the inline comments in `mem_db.mem` list the two coordinate fields in the opposite order (X = bits 31:16). The RTL treats bits 15:0 as `x`. Treat the RTL as the reference until the comments are corrected.

## Repository layout

```
.
├── Knn_top.v              # top-level wrapper (module: knn_top)
├── Knn_controller.v       # FSM (module: controller)
├── Knn_datapath.v         # distance, top-7 selection, voting (module: knn_datapath)
├── mem_db.mem             # 64-point dataset, loaded by the datapath
├── tb_knn.v               # self-checking testbench (module: testbench)
├── data_path.png          # datapath block diagram
├── controller fsm.png     # controller FSM state diagram
└── waveform.png           # behavioural simulation waveform
```

## Running the simulation

### Icarus Verilog

Run from the repository root (the folder containing `mem_db.mem`), because the datapath opens `mem_db.mem` by relative path:

```bash
iverilog -g2005 -o knn.vvp *.v
vvp knn.vvp
```

Icarus prints a warning about `$readmemb` array ordering. It can be ignored here, since the classifier does not depend on the order in which points are stored. The testbench also writes `testbench.vcd` for viewing in GTKWave.

### Vivado

Add the three RTL files and `mem_db.mem` as design sources and `tb_knn.v` as a simulation source (top module `testbench`), then run **Behavioral Simulation**.

## Testbench and results

The testbench generates a 20 ns clock, holds reset for 5 cycles, then applies six queries. For each one it pulses `start` for one cycle, waits for `done` (with a 1000-cycle timeout) and compares `class_out` against the expected value.

| # | `x_in` | `y_in` | Expected | `class_out` | Result |
|---|---|---|---|---|---|
| 1 | 98 | 40 | 1 | 1 | PASS |
| 2 | 160 | 80 | 1 | 1 | PASS |
| 3 | 10 | 50 | 0 | 0 | PASS |
| 4 | 100 | 5 | 1 | 1 | PASS |
| 5 | 12 | 30 | 0 | 0 | PASS |
| 6 | 156 | 50 | 1 | 1 | PASS |

![Behavioural simulation waveform](waveform.png)

Each `start` pulse is followed, a few cycles later, by a `done` pulse with the prediction on `class_out`.

## Known limitations

These are documented honestly so the results above are read in context.

1. **Unsigned difference wraps around.** `data_x - x_in` and `data_y - y_in` are 16-bit unsigned. When a stored coordinate is smaller than the query's, the result wraps to a value near 65 536, so that point looks very far away. In a 306-query random sweep (coordinates 0 to 520), the RTL as shipped agreed with a reference software KNN on only 105 queries. Replacing the two lines in `COMPUTE` with an absolute difference made all 306 agree:

   ```verilog
   diff_x[i] = (data_x[i] >= x_in) ? (data_x[i] - x_in) : (x_in - data_x[i]);
   diff_y[i] = (data_y[i] >= y_in) ? (data_y[i] - y_in) : (y_in - data_y[i]);
   ```

   The testbench expectations above were written against the current behaviour. With the fix, queries 1, 2, 4 and 6 classify as `0`, so those expected values would need updating.
2. **No neighbour-by-neighbour loop.** `last_neighbour` is tied to `1` in the controller, so the `NEXT → COMPUTE` branch is never taken. All 64 distances and the top-7 selection happen within single states.
3. **Fixed configuration.** `S_MEM` and `S_TOP` exist as parameters, but several loop bounds in `Knn_datapath.v` are hard-coded to 64 and 7, so changing K or the dataset size means editing the loops as well.
4. **Behavioural style, no implementation results.** The datapath uses blocking assignments and wide `for` loops inside a clocked block. Only behavioural simulation was run; synthesis, timing and area results are not included.
5. **Testbench labels.** The `$display` messages in `tb_knn.v` do not match the vectors actually applied (for example, "Test 1" prints `x=0, y=0` while applying 98, 40). The PASS/FAIL checks themselves compare the applied vectors.

## Possible improvements

- Apply the absolute-difference fix and regenerate the expected values from a software golden model.
- Add a randomised testbench that compares against that model.
- Process one neighbour per cycle using the existing `NEXT` loop, trading latency for area.
- Parameterise K, dataset size and coordinate width.
- Run synthesis and report timing, area and power.

## Author

Wajiha Manaf Sahi: Digital System Design course project.
