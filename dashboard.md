# Duka Electronics Looker Studio Dashboard

> **Status: not yet published.** The dashboard has to be built and shared from your own Google account, so the link and screenshots below are still to be added. Follow the steps, then replace the two placeholders.

## Public dashboard link

**Link:** `PASTE YOUR LOOKER STUDIO LINK HERE`
Share setting: **Anyone with the link can view** (Share, then Manage access).

## Screenshots

Add at least two screenshots to a `screenshots/` folder and show them here, for example:

```markdown
![Dashboard overview](screenshots/dashboard_overview.png)
![Dashboard filtered to Online orders](screenshots/dashboard_filtered.png)
```

The screenshots should show the scorecards, the trend, the breakdowns and the filter controls, with the controls both at their defaults and with a filter applied.

## Data

`data/duka_dashboard_data.csv` (1,000 orders, created by `board_report.ipynb`). Columns: `order_id`, `order_date` (ISO date), `branch`, `product`, `channel`, `quantity`, `unit_price`, `revenue`.

## How to build it (about 20 minutes)

1. Upload `data/duka_dashboard_data.csv` to Google Sheets (File, then Import).
2. Open [lookerstudio.google.com](https://lookerstudio.google.com), choose **Blank report** and add the Google Sheet as the data source. Check that `order_date` is typed as **Date** and `revenue` as **Number**.
3. Add three scorecards across the top:
   - Total revenue (sum of `revenue`)
   - Number of orders (Count Distinct of `order_id`)
   - Average order value (calculated field: `SUM(revenue) / COUNT_DISTINCT(order_id)`)
4. Add a time-series chart of `revenue` by `order_date` with the date granularity set to **Month**.
5. Add a sorted bar chart of revenue by `branch`, and a second bar chart of revenue by `product`.
6. Add a **date range control** and a **drop-down control** for `channel`, then test that every chart responds to both.
7. Apply the PLP colours (`#8E0000` highlight, `#0BA184` accent), give each chart an insight title and add a source text box ("Source: Duka Electronics sales records, 1 Jan to 29 Jun 2026").
8. Click **Share, then Manage access**, set **Anyone with the link can view**, copy the link and paste it above.

## Insight titles that match the board report

| Chart | Suggested title |
|---|---|
| Revenue by month | Revenue peaked in April at KES 13.5M, then fell 19% by June |
| Revenue by branch | Nairobi delivers 36% of revenue, 1.9 times Mombasa |
| Revenue by product | Laptop and Tablet bring 85% of revenue |
