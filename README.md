# PRISM Marketing Investigation, 2023

Revenue at PRISM, a simulated e-commerce company, more than doubled between the third and fourth quarters of 2023. This project looks at which marketing channels were behind it and where to spend next. It was built on the IO-Sphere data bootcamp in March 2026.

**Tools:** SQL (BigQuery), Power BI, PowerPoint

![Power BI dashboard](Marketing%20Dashboard.png)

## Findings

- **Google was the strongest channel.** It brought in the largest share of marketing revenue, and its return on ad spend rose through the year while Meta and RTB House stayed flat.
- **The Q4 jump came with more traffic at a lower cost.** Google's cost per click fell 15%, website sessions rose sharply and new customers were up 74% on the previous quarter.
- **Meta got clicks but few sales.** It had the highest click-through rate shown (4%), yet brought in very little revenue.
- **Most visitors left before adding anything to their basket.** About 8% of product views led to an add to cart, and about 1% to a purchase.

These patterns happened together, which makes Google the most likely driver, but the data can't prove it caused the increase.

## Corrections

Two points on the slides don't match the data, and the findings above leave them out:

- **Revenue growth of 31.7%.** The quarterly chart on the dashboard shows revenue going from under £1M to over £2M, so growth was well over 100%.
- **"Customers make one purchase and stop."** This came from comparing lifetime value with order value. The KPI data shows about 1.9 orders per customer a year, so the comparison doesn't support it.

## Recommendations

1. Increase the Google budget by 20%, watching for diminishing returns.
2. Cut spend on the weakest channels by 10%, and use it to test how to turn Meta clicks into sales.
3. Try email and loyalty offers to bring the new Q4 customers back.

## Files

- `Marketing Dashboard.png`: dashboard image
- `Marketing Investigation 2023.pptx`: presentation with findings and budget recommendations

The KPI definitions come from the earlier [PRISM KPI report](https://github.com/Mahir-100/PRISM_KPI_Performance_Report).
