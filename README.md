# Video Game Sales Analysis — Planning a 2017 Campaign

Analysis of historical video game sales for the online store *Ice*, to find what makes a game successful and where to focus the 2017 advertising budget.

## What I did
- Standardized column names and converted data types (e.g. `user_score` "TBD" → missing, `year_of_release` → integer)
- Handled missing values and calculated total sales across all regions
- Studied release trends and platform lifecycles, and chose **2012–2016** as the period that reflects today's market
- Compared platforms, genres and review scores (critic and user) against sales
- Built user profiles for **North America, Europe and Japan**: top platforms, top genres and the effect of ESRB ratings
- Tested two hypotheses with t-tests (α = 0.05)

## Key findings
- **PS4 and Xbox One** are the most promising platforms for 2017; older platforms are declining.
- **Action and Shooter** are the strongest genres by total and average sales.
- **Critic scores** have a moderate positive link to sales (r ≈ 0.41 on PS4); **user scores** show almost none.
- **Japan is a different market:** Nintendo platforms and RPGs lead there, while NA and EU favor PS4 and Xbox One.
- Xbox One vs. PC user ratings: **no significant difference** (fail to reject H₀).
- Action vs. Sports user ratings: **significantly different** (reject H₀).

**Recommendation:** focus 2017 advertising on PS4 and Xbox One, and on Action and Shooter titles. Use critic scores as one signal of a game's potential, and tailor campaigns to each region.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
The notebook expects the data at `/datasets/games.csv`. The data belongs to TripleTen, so it isn't included here.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, SciPy, Jupyter Notebook

## Files
- `requirements.txt`: Python packages needed
- `notebook.ipynb`: the full analysis with charts

---
*Completed as part of the TripleTen bootcamp. The dataset was provided by TripleTen and is not included in this repository.*
