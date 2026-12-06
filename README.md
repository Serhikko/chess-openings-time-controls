# Chess Opening Performance Across Time Controls

CPU5006 Artificial Intelligence, Assessment S2.

Does chess opening performance vary across time controls, and does the opening improve a machine-learning
prediction of the game result beyond the players' ratings? The study uses 100,000 rated Lichess games from 2025,
25,000 in each of four time controls (Bullet, Blitz, Rapid, Classical).

## Contents

| File or folder | What it holds |
|---|---|
| `chess_openings.ipynb` | the whole project in one notebook |
| `data/games_clean.csv` | the dataset used in the paper, 100,000 games |
| `data/cleaning_steps.csv` | how many games each cleaning rule removed |
| `results/figures/`, `results/tables/` | the figures and tables used in the paper |
| `requirements.txt` | the Python libraries and their versions |

## Data

Lichess Rated Standard Chess Games dataset, published by Lichess on Hugging Face under the CC0 licence:
<https://huggingface.co/datasets/Lichess/standard-chess-games>. One file from each of March, April, May and
June 2025 is used. Usernames and moves are never read.

## How to run

Python 3.12 or newer is needed. From the top folder of the repository:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

On macOS or Linux the first two lines are `python3 -m venv .venv` and `source .venv/bin/activate`. On Windows, if
PowerShell refuses the second line, use the Command Prompt. Also on Windows, keep the repository in a folder with
a short path (for example `C:\chess`), or `pip` can stop with a "long path" error.

Open `chess_openings.ipynb` and choose Run All. It takes about 2 to 4 minutes. The dataset is in the repository,
so nothing has to be downloaded first. Only Part 5, the last part, needs an internet connection.

If `data/games_clean.csv` is deleted, the notebook builds it again from Hugging Face, which takes about 4 to 10
minutes. With duckdb 2.0.1, the rebuilt dataset is the same as the one in the repository, as long as the files on
Hugging Face have not changed. The notebook then prints `same games as in the paper: True`.
