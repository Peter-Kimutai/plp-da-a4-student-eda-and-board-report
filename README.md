# plp-da-a4-student-eda-and-board-report
Two engagements: (1) a county-education EDA identifying who is at risk of poor
performance, and (2) a one-page Duka Electronics H1 2026 board report plus a
live Looker Studio dashboard. Both are in this repository.


## Engagemenrt 1 - County Education Office
## Five key EDA insights
1. Attendance is the dominant driver of average score (r ≈ +0.79). Each 10-point rise in attendance is associated with roughly +3 points in average score; High-attendance learners average ≈ +16 points above Low-attendance learners.

2. Private-school learners average ≈ +4.2 points higher than Public — a gap that persists (+3.6 to +7.8 pts) inside every attendance band and every study-hour quartile, so it is not explained by attendance or effort alone.

3. Study hours are positively but weakly associated with score (OLS slope ≈ +2.12 pts per hour, R² ≈ 0.495). Real but correlational — not a lever you can mandate by itself.

4. At-Risk share varies 22%–30% across counties (Turkana highest at ≈29.6%, Nyeri lowest at ≈21.6%). Because all six counties were drawn from the same generator distribution, this ordering is consistent with sampling variation, not a proven county effect.

5. Gender is not a risk factor — female and male learners differ by ≈ 0.3 points (within noise).

Recommendations: target At-Risk learners in Public schools with attendance < 60% first (largest, most modifiable effect), and fund attendance-first interventions (transport, feeding, community follow-up) rather than study-skills support as the primary lever.


## Engagement 2 — Duka Electronics H1 2026 board report

The board report is a single page with four charts (branch, product, channel,
monthly trend), each carrying an insight title computed in code, KES units, and
a source line. The full analysis, storyboard and before/after makeover live in
board_report.ipynb.

## Board Summary
Duka Electronics generated KES 71,792,500 in H1 2026, but revenue is
concentrated: Nairobi leads the branch mix, Laptop and Phone dominate product
revenue, and In-store carries the majority of sales. Online accounts for
roughly a third of orders — the clearest growth lever. Monthly revenue is
stable within H1, so H2 upside must come from channel mix and branch focus,
not seasonality. Three H2 moves: (1) protect the Nairobi/Laptop revenue base;
(2) invest in Online conversion and fulfilment; (3) run targeted campaigns in
below-average branches (Kisumu, Nakuru, Eldoret). All three are low-risk,
leverage existing demand, and are trackable on the live dashboard. The full
one-page visual report is embedded above and the underlying analysis is in
board_report.ipynb.

## How to run
```bash
pip install -r requirements.txt
python generate_data.py                 # writes student_performance.csv and duka_sales.csv
jupyter nbconvert --to notebook --execute student_eda.ipynb --inplace
jupyter nbconvert --to notebook --execute board_report.ipynb --inplace
