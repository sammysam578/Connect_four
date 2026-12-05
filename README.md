# Connect Four AI

This project implements a Connect Four game using the Minimax algorithm with Alpha-Beta Pruning. The AI uses a heuristic to evaluate the board and choose its moves.

The notebook also includes Human vs Human and Human vs AI gameplay.

## Project Files

- `game2-hw-completed.ipynb` – Main notebook containing the game, AI implementation, experiments, and results.
- `environment.yml` – Conda environment and required packages.
- `README.md` – Project instructions.

## Requirements

- Python 3.11
- NumPy
- Matplotlib
- ipywidgets
- JupyterLab
- ipykernel

## Installation

1. Clone the repository:

   ```bash
   git clone <https://github.com/sammysam578/Connect_four.git>
   cd <Connect_four>
   ```

2. Create the Conda environment:

   ```bash
   conda env create -f environment.yml
   ```

3. Activate the environment:

   ```bash
   conda activate connect4-ai
   ```

4. Start JupyterLab:

   ```bash
   jupyter lab
   ```

5. Open `game2-hw-completed.ipynb` and run the notebook.

## How to Play

The notebook supports two game modes:

- **Human vs Human:** Play against another person.
- **Human vs AI:** Play against the AI.

In Human vs AI mode, you play as Red and the AI plays as Yellow. Select a column to drop your disc.

## AI Implementation

The AI uses:
- Minimax with depth-limited search.
- Alpha-Beta Pruning to reduce the number of nodes searched.
- A heuristic evaluation function to choose better moves.

The notebook also compares Minimax with and without Alpha-Beta Pruning.

## Results

Alpha-Beta Pruning significantly reduces the number of nodes searched while producing the same move and score as regular Minimax in the tested position.

The recommended search depth is 4–6, depending on your computer's performance.