# Digital Marketing Campaign Performance Dashboard
An interactive Power BI dashboard analyzing digital marketing campaign performance across four channels — Display, Search, Email, and Social — covering revenue, spend, ROI, and conversion efficiency. Built on a public [Kaggle](https://www.kaggle.com/) digital marketing campaign dataset. Campaign, channel, and performance metrics (clicks, conversions, CPC, spend, revenue) are sourced from this dataset; all analysis and visuals are original work.

## What the dashboard says -
**KPI Overview**
- Total Revenue: $178.45K
- Total Spend: $54.75K
- Blended ROI: 226.0%
- Total Conversions: 1,904

**Visuals**
- **Revenue Trend (Monthly)** — revenue tracked over time to surface seasonality and campaign-period performance
- **ROI Trend (Monthly)** — month-over-month return on ad spend
- **Revenue by Channel** — total revenue contribution per channel
- **ROI by Channel** — return on spend per channel, to compare efficiency rather than just volume
- **Conversions by Channel** — total conversions generated per channel
- **Channel Efficiency (Cost vs. Conversion)** — a scatter visual plotting CPC against conversion volume per channel, used to identify which channels convert efficiently versus which are expensive relative to output

**Filters**
- Date range slicer (monthly)
- Channel slicer

## Tools
- **Power BI** — report design and visuals
- **DAX** — custom measures for time-intelligence calculations (monthly trends, ROI, cost-efficiency ratios)

