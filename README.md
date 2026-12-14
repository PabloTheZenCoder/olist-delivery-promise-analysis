# Delivering on the Promise

**Delivery accuracy, speed, and customer satisfaction in the Olist Brazilian e-commerce marketplace**

Patrick Lutz · DATA 5150 — Data Visualization for Business · MS Data Analytics, UTC Rollins College of Business · Fall 2026

[View the portfolio case study](https://patricktlutz.com/projects/olist-delivery-analysis) · [Read the final report](reports/Delivering_on_the_Promise_Final_Report_PatrickLutz.pdf) · [Open the R Markdown analysis](Olist_Brazilian_E-Commerce_Marketplace_-_Final.Rmd)

![Mean review score by delivery speed and delay against the estimate](figures/viz2-delay-heatmap.jpg)

## Research question

Does customer satisfaction depend more on **how fast** a package arrives or on whether it arrives **when promised**?

The analysis uses nine relational Olist tables to follow orders from purchase through delivery and review. The final analysis table contains **96,203 delivered orders** purchased between January 2017 and August 2018; **95,560** have reviews.

## Key findings

- **Late deliveries cost about 1.7 stars.** Late orders average **2.57 stars**, compared with **4.30** for early and **4.14** for on-time orders. About **46%** of late orders receive one star.
- **Accuracy matters more than raw speed.** Among orders that were not late, the mean falls from **4.45** for deliveries within five days to **3.67** for deliveries taking 30–60 days—a smaller effect than missing the estimate.
- **Broken promises cluster geographically.** Alagoas (**24%**) and Maranhão (**20%**) have much higher late rates than São Paulo (**5.9%**). Several Amazon states combine slow delivery with low late rates because their estimates are longer.
- **Demand spikes alone do not explain lateness.** November 2017 peaked at **7,288 orders** and **R$988k**, with a **14%** late rate. February and March 2018 were worse at **16%** and **21%** despite lower volume.
- **Revenue does not guarantee satisfaction.** Health and beauty leads revenue at **R$1.22M** with a **4.24** mean score. Office furniture is the outlier at **3.66 stars** and **R$263k**.

## Recommendations

1. Calibrate delivery estimates by region.
2. Monitor carriers in the Northeast and Rio de Janeiro.
3. Track monthly late rate alongside order volume, not peak volume alone.
4. Investigate freight and delivery problems in office furniture.

These are associations, not causal estimates. Late orders also differ by region, category, and seller. Longer estimates may deter buyers at checkout, which this completed-orders dataset cannot measure.

## Repository contents

```text
.
├── Olist_Brazilian_E-Commerce_Marketplace_-_Final.Rmd
├── figures/
│   ├── viz1-delay-bucket-scores.jpg
│   ├── viz2-delay-heatmap.jpg
│   ├── viz3-state-choropleth.jpg
│   ├── viz4-monthly-orders-revenue.jpg
│   └── viz5-category-bubble.jpg
└── reports/
    ├── Delivering_on_the_Promise_Final_Report_PatrickLutz.pdf
    ├── Milestone2_Analysis_Final_PatrickLutz.pdf
    └── Olist_Dataset_Introduction_and_Research_Questions_v2.pdf
```

## Reproduce the analysis

1. Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.
2. Place the nine CSV files in the repository root. Raw CSV files are not committed because of their size and the dataset's CC BY-NC-SA 4.0 license.
3. Install R and the required packages:

```r
install.packages(c(
  "tidyverse", "lubridate", "scales", "patchwork",
  "sf", "geobr", "ggrepel", "rmarkdown", "knitr"
))
```

4. Open and knit `Olist_Brazilian_E-Commerce_Marketplace_-_Final.Rmd`, or run its chunks in RStudio. The script recreates all five visualizations and prints the key numbers cited in the report.

The script expects these files:

- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_products_dataset.csv`
- `olist_geolocation_dataset.csv`
- `product_category_name_translation.csv`

## Source

Olist and André Sionek, *Brazilian E-Commerce Public Dataset by Olist*, Kaggle (2018), CC BY-NC-SA 4.0.
