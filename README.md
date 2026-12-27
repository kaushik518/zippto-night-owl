# Zippto Night Owl: Late-Night Grocery Delivery Analysis

## Project Overview

Zippto is a 10-minute grocery delivery platform that launched midnight-to-4 AM delivery across four cities. This project investigates whether late-night operations are financially sustainable and whether free delivery encourages customer activity and repeat purchases.

The analysis focuses on business performance, contribution margins, customer behaviour and a free-delivery experiment.

## Business Objectives

1. Evaluate late-night order performance.
2. Calculate contribution margin after operating costs.
3. Compare night and daytime customer behaviour.
4. Investigate the impact of free delivery.
5. Provide data-driven recommendations for business decisions.

## Dataset

The project uses the Zippto Night Owl dataset, containing order records, customer information, stores, riders, experiment assignments and operating cost information.

**Dataset source:** [Download the dataset](https://d2ufls9ug2ki79.cloudfront.net/uploaded/1797833337810-zippto_night_owl_v1.1.zip)

The original dataset is not included in this repository.

## Project Structure

```text
zippto-night-owl/
│
├── 01_dataset_exploration.ipynb
├── README.md
├── data/
│   ├── raw/
│   └── processed/
├── sql/
├── reports/
└── dashboard/
```

## Analysis Methodology

The project investigates:

- Missing values and duplicate records.
- Inconsistent city names.
- UTC and IST timestamp differences.
- Test orders and refunded transactions.
- Night versus daytime performance.
- Contribution margin by city and hour band.
- Customer repeat behaviour.
- Free-delivery experiment outcomes.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- SQL
- Power BI / Dashboard tools

## Current Progress

Initial dataset exploration has been completed in the Jupyter notebook.

The raw orders dataset contains 340,249 rows and 15 columns. Initial checks identified repeated order IDs, inconsistent city spellings, mixed timestamp formats, test orders and missing delivery-time values.

Further cleaning, validation and business analysis are in progress.

## Important

All business conclusions and recommendations will be based on validated calculations. Unverified results will not be presented as final findings.

## Author

Kaushik Prajapati

GitHub: [kaushik518](https://github.com/kaushik518)
