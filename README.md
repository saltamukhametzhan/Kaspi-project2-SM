# Project 2 — Kaspi.kz Seller Delivery-Cost Bottleneck

## Research question
Do published Kaspi Delivery tariffs create a higher delivery-fee share for small seller baskets, and is basket tier associated with a negative **estimated** contribution margin?

## Main results (simulated teaching data)
- Small baskets (≤ KZT 5,000): mean delivery-fee share = 7.85% (n=236)
- Large baskets (≥ KZT 10,000): mean delivery-fee share = 5.32% (n=530)
- Welch t-test: t=10.898, p=8.631e-25; difference = 2.52 percentage points (95% CI 2.07 to 2.98)
- Negative estimated contribution-margin rate: small 24.2% vs large 10.9%
- Chi-square test: χ²=21.31, p=3.914e-06

## Important limitation
The order-level dataset is **simulated**, not Kaspi internal data. Public Kaspi delivery tariffs and tax/commission examples are used as inputs. The model assumes an Electronics commission example of 12.5% including VAT and simulated product gross margins of 17–30%; it does not model every product-category commission. These results are scenario outputs, not estimates of actual seller profitability or causal evidence.

## Repository contents
- `data_raw.csv` — 1,050 simulated input rows, including 10 duplicate IDs and 10 missing weights
- `data_clean.csv` — 1,040 cleaned unique orders, 14 columns
- `analysis.ipynb` — executed, reproducible cleaning and two hypothesis tests
- `data_note.pdf` — one-page source, assumptions, data dictionary and limitations note
- `memo.pdf` — one-page business memo
- `hypothesis_results.png` — chart of delivery-fee share by basket size

## Reproduction
Open `analysis.ipynb` in Jupyter or Google Colab. Keep `data_raw.csv` in the same folder and run all cells top to bottom. Required Python packages: pandas, numpy, scipy, matplotlib.

## Public sources
1. Kaspi Partner Guide — delivery tariffs effective 1 Jan 2026: https://guide.kaspi.kz/partner/ru/shop/delivery/shipping/q2288
2. Kaspi Partner Guide — tariff revision rationale: https://guide.kaspi.kz/partner/ru/shop/delivery/shipping/q4440
3. Kaspi Partner Guide — 12.5% Electronics commission example: https://guide.kaspi.kz/partner/ru/shop/conditions/q4467
4. Kazakhstan State Revenue Committee — VAT rate from 1 Jan 2026: https://www.gov.kz/org/kgd-abay/press/news/details/1115507?lang=en
5. Kaspi.kz ESG Report 2025: https://ir.kaspi.kz/media/2025_ESG_Report.pdf
6. Kaspi.kz 2025 Form 20-F: https://www.sec.gov/Archives/edgar/data/1985487/000198548726000008/kspi-20251231.htm
