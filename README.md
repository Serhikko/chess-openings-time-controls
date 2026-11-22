# Chess Opening Performance Across Time Controls

CPU5006 Artificial Intelligence – Assessment S2 (Machine Learning Scientific Paper).

**Research question:** How does chess opening performance vary across Bullet, Blitz,
Rapid and Classical time controls, and does opening information improve
machine-learning predictions of game outcome beyond player ratings?

**Data:** Lichess rated standard games
(<https://huggingface.co/datasets/Lichess/standard-chess-games>).
Only a small sample is stored in this repository.

## Layout

| Folder | Contents |
|---|---|
| `data/sample/` | Small sample of the dataset |
| `notebooks/` | Feasibility check, exploratory analysis, experiments |
| `src/` | Python code (loading, time-control classification, models) |
| `results/` | Figures and tables |

## Setup

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Time-control categories

Lichess rule: estimated duration = initial seconds + 40 × increment seconds.

| Category | Estimated duration |
|---|---|
| Bullet | 30–179 s |
| Blitz | 180–479 s |
| Rapid | 480–1,499 s |
| Classical | 1,500 s or more |
