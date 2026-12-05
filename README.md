# Connect Four AI — Minimax + Alpha-Beta Pruning

Depth-limited Minimax with Alpha-Beta pruning and a strategic heuristic
(center control, blocking opponent threes, trap / forced-win detection) for Connect Four.
The notebook also lets you play Human vs Human and Human vs AI.

## Contents

| File | Description |
|---|---|
| `game2-hw-completed.ipynb` | Main notebook (outputs included): board, rules, heuristic, Alpha-Beta, Q1 and Q2 analysis, playable game |
| `environment.yml` | Conda environment (`connect4-ai`) |
| `README.md` | This file |

## Requirements

| Package | Used for |
|---|---|
| Python 3.11 | Interpreter (the notebook was run on 3.11) |
| `numpy` | Board and window arrays |
| `matplotlib` | Drawing the board (`%matplotlib inline`) |
| `ipywidgets` | Column buttons for the playable game |
| `jupyterlab`, `ipykernel` | Running the notebook |

`time` and `IPython.display` come from the standard library / `ipykernel`.

## Installation (Miniforge / conda)

1. Install [Miniforge](https://github.com/conda-forge/miniforge) if you do not have it yet.
2. Open a **Miniforge Prompt** (Windows) or terminal (macOS/Linux) and clone the repository:
   ```bash
   git clone <YOUR-REPOSITORY-URL>
   cd <repository-folder>
   ```
3. Create the environment from the file in the repository root:
   ```bash
   conda env create -f environment.yml
   ```
4. Activate it:
   ```bash
   conda activate connect4-ai
   ```
5. (Optional) Register the kernel so it shows up in Jupyter:
   ```bash
   python -m ipykernel install --user --name connect4-ai --display-name "Python 3 (connect4-ai)"
   ```
6. Start Jupyter and open the notebook:
   ```bash
   jupyter lab game2-hw-completed.ipynb
   ```
7. Run everything with **Kernel > Restart Kernel and Run All Cells**.
   The full run takes roughly one minute (the depth 4–8 timing table in the Q2 experiment is the slowest part).

> The board is drawn with the normal inline matplotlib backend and controlled with `ipywidgets` buttons,
> so it works in JupyterLab, classic Jupyter Notebook and VS Code.
> The last notebook cell is a text-input backup (`play_connect_four_text`) that waits for typed input.
> Keep it commented out when using **Run All**, otherwise the run pauses at that cell.

### Re-creating the environment file

If you change packages, export the environment again with:
```bash
conda env export --from-history > environment.yml
```
Note: `--from-history` only lists packages installed *explicitly with conda*. Anything added with `pip install`
will be missing, so add it by hand under `dependencies:` (or in a `pip:` section).

## How to play

* **Human vs Human** and **Human vs AI** cells: press a numbered button (columns 1–7) under the board to drop a disc.
  Red moves first. **Reset Game** starts over.
* In Human vs AI you are Red and the AI is Yellow. The default is `play_connect_four(mode="ai", depth=4)`;
  change the `depth=` argument to make the AI weaker or stronger.
* Backup without widgets: `play_connect_four_text(mode="ai", depth=4)` (type a column 1–7, `q` to quit).

## Results summary

Node counts are deterministic; times below are from one run of the notebook and will differ on your machine.

| Experiment | Result |
|---|---|
| Depth 5, no pruning | 19,608 nodes, about 9.7 s |
| Depth 5, Alpha-Beta | 664 nodes (**96.6 % fewer**), about 0.28 s, same move and score |
| Depth 4 / 5 / 6 (empty board) | 200 / 664 / 1,657 nodes, about 0.08 / 0.30 / 0.66 s |
| Depth 4 / 5 / 6 (mid-game position) | 505 / 1,767 / 4,977 nodes, about 0.2 / 0.75 / 2.1 s |
| Depth 7 / 8 (mid-game position) | 14,579 / 44,802 nodes, about 6 s / 18 s |
| Delay becomes noticeable | Depth 6 in busy positions (about 2 s); clearly slow from depth 7 |
| Recommended depth limit | **6** as an upper bound for strong play; use 4–5 on slower machines |

Full analysis for Q1 and Q2 is in the notebook.

## Implementation notes

* **Alpha-Beta**: `alpha` = Maximizer's guaranteed floor, `beta` = Minimizer's ceiling; `break` when `alpha >= beta`.
  `use_pruning=False` gives plain Minimax for comparison. Both return the same move.
* **Move ordering**: columns are searched center-first, which produces earlier cut-offs.
* **Heuristic**: symmetric scoring from Red's view; weights for center columns, own 3-in-a-rows / 2-in-a-rows,
  a larger penalty for opponent 3-in-a-rows (blocking), and large bonuses for traps (win-next-move, double threats,
  stacked threats, row-parity threats).
* Terminal wins score `±(1,000,000 + depth)` so the AI prefers faster wins and slower losses.
# Connect_four
