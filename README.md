# Student Performance EDA and Duka Board Report (PLP Data Analytics, Week 4 Assignment)

Two engagements in one repository: finding the story in a dataset, and telling it to a board.

1. **County education office:** an exploratory data analysis (EDA) of 1,200 students to show who is most at risk of poor performance and what goes with better results.
2. **Duka Electronics board:** a one-page visual report for the H1 2026 review, a chart makeover, and a Looker Studio dashboard.

## Engagement summaries

### 1. Student performance EDA (`student_eda.ipynb`)

The notebook follows five EDA steps: **Structure, Univariate, Bivariate, Multivariate and Hypotheses**, and ends with **Findings**, **Recommendations** and **Limitations**. It creates `average_score` (mean of maths, English and science) and `performance_band` (At Risk below 60, Meeting 60 to 74, Exceeding 75 and above), reports Pearson and Spearman correlation matrices, tests whether the school-type gap holds across attendance bands and study-hour quartiles with pivot tables, and fits a trend line of `average_score` against `study_hours` (slope 2.12 points per hour, R² 0.50) with its limitation. Five charts are saved in `figures/`.

### 2. Duka board report (`board_report.ipynb`)

The notebook starts with the storyboard (audience, decision, Big Idea and SCR) before any plotting code. It then builds the chart makeover (`figures/before.png` and `figures/after.png`) with an explanation of each design change, builds every chart for the one-page report with insight titles calculated in code, checks that each chart supports its title, and exports the one-page report to `reports/duka_board_report.png` (and `.pdf`). It also exports `data/duka_dashboard_data.csv` for the Looker Studio dashboard (see `dashboard.md`).

## Five key EDA insights

1. **Study time is the strongest factor.** Study hours correlate 0.70 with average score, and each extra hour goes with about 2.1 more points. 21% of learners in the lowest study quartile are At Risk, against 0.3% in the highest.
2. **Public-school learners are far more likely to be At Risk.** Private-school learners average 76.0 against 70.5. 10.9% of public-school learners are At Risk against 1.5% in private schools, and the gap holds in every attendance band and study quartile.
3. **Attendance matters most at the low end.** The At Risk rate is 24% below 70% attendance, 6% at 70 to 85% and 2.6% above 85%.
4. **Risk is concentrated.** Only 99 of 1,200 learners (8.2%) are At Risk. 59 learners combine the lowest study time with attendance below 70%, and 59% of them are At Risk. Public-school learners in the two lowest study quartiles hold 86% of all At Risk learners.
5. **County and gender do not separate learners.** The At Risk share runs from 6.4% (Nakuru) to 9.2% (Nairobi), which permutation tests show is within chance, and the gender gap in scores is under 0.2 points.

**Recommendations:** (1) target learners in the lowest study quartile with attendance of 85% or below (183 learners, 30% of them At Risk), prioritising public schools, and do not target by county; (2) pair study support with attendance follow-up as a pilot with a comparison group. All findings are associations, not proof of cause.

## Final one-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics sold KES 71.8 million across 1,000 orders in the first half of 2026. Nairobi brought in 36% of that money, and Laptops and Tablets together brought in 85%. These are the core of the business.

The worry is the trend. Monthly sales peaked in April at KES 13.5 million and fell 19% by June. The number of orders stayed about the same, but Laptop sales dropped 30%, so customers spent less per order.

We recommend three things for July to December. First, find out why sales fell after April by checking stock, prices and promotions in May and June. Second, keep Laptops and Tablets well stocked, especially in Nairobi and Mombasa. Third, grow online sales. An online order is worth about the same as an in-store order, around KES 71,000, and online is already almost a third of revenue. These steps aim to win back April's level of sales.

## Dashboard

The Looker Studio dashboard link and screenshots are in [`dashboard.md`](dashboard.md).

## How to run

The raw CSVs are not committed. `generate_data.py` recreates them from the fixed seeds (55 for the student data, 2026 for Duka).

```bash
# 1. Install the libraries (Python 3.10 or newer)
pip install -r requirements.txt
pip install jupyter            # only needed to open or run the notebooks

# 2. Regenerate the raw data: student_performance.csv and duka_sales.csv
python generate_data.py

# 3. Run each notebook top to bottom
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace board_report.ipynb
```

Or open each notebook in Jupyter or VS Code and choose **Restart Kernel and Run All**. Both notebooks recreate the raw CSVs by calling `generate_data.py` if they cannot find them. `student_eda.ipynb` writes its charts to `figures/`. `board_report.ipynb` writes `figures/before.png`, `figures/after.png`, `reports/duka_board_report.png` and `data/duka_dashboard_data.csv`.

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged (student performance seed 55, Duka seed 2026) |
| `student_eda.ipynb` | Engagement 1: Structure, Univariate, Bivariate, Multivariate, Hypotheses, Findings, Recommendations, Limitations |
| `board_report.ipynb` | Engagement 2: storyboard, makeover, charts, one-page report |
| `figures/` | EDA charts, plus `before.png` and `after.png` from the chart makeover |
| `reports/duka_board_report.png` | The one-page board report (also as `.pdf`) |
| `data/duka_dashboard_data.csv` | Duka data prepared for the Looker Studio dashboard |
| `dashboard.md` | Looker Studio dashboard link, screenshots and build notes |
| `requirements.txt` | Python libraries used |

## Notes

- The student and Duka datasets are synthetic. The student data has no dates, so the trend analysis is a fit of score against study hours, not a trend over time.
- The repository holds no personal data. Raw generated files are excluded by `.gitignore`.
