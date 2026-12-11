# plp-da-a4-student-eda-and-board-report
Two engagements: (1) a county-education EDA identifying who is at risk of poor
performance, and (2) a one-page Duka Electronics H1 2026 board report plus a
live Looker Studio dashboard. Both are in this repository.


## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Deterministic generators (students seed 55, Duka seed 2026) |
| `student_performance.csv` | 1,200-row learner dataset (generated) |
| `duka_sales.csv` | 1,000-order H1 2026 sales dataset (generated) |
| `student_eda.ipynb` | Engagement 1 — full EDA (Structure → Findings) |
| `board_report.ipynb` | Engagement 2 — storyboard, charts, before/after, one-page assembly |
| `figures/` | 4 EDA charts, 4 board charts, `before.png`, `after.png`, dashboard screenshots |
| `reports/duka_board_report.png` | The one-page Duka board report |
| `dashboard.md` | Public Looker Studio link + 2 dashboard screenshots |
| `requirements.txt` | pandas, numpy, matplotlib, seaborn |


## How to run
```bash
pip install -r requirements.txt
python generate_data.py                 # writes student_performance.csv and duka_sales.csv
jupyter nbconvert --to notebook --execute student_eda.ipynb --inplace
jupyter nbconvert --to notebook --execute board_report.ipynb --inplace
