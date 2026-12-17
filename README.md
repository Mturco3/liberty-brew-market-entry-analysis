# Liberty Brew Market Entry Analysis

> Market-entry case for a fictional Ohio craft brewery entering Montgomery County, Maryland, built on an exploratory analysis of the county's alcohol sales data.

## TL;DR
- **Problem:** Liberty Brew, a premium craft brewery with limited capacity, wants to enter Montgomery County, a control jurisdiction where the county (Alcohol Beverage Services) is the only wholesaler.
- **Approach:** exploratory analysis of 307,645 item-month sales records (2017-2020) in pandas: channel split, product mix, seasonality, leading beer suppliers and items, market share over time. The findings feed a positioning, pricing, distribution and promotion plan written up in the report.
- **Result:** the beer market is led by imported premium lagers (Crown Imports, with Corona and Modelo, 1.73 million cases) ahead of Miller (1.49 million) and Anheuser-Busch (1.45 million); demand peaks in late spring and summer. Proposed plan: a premium American craft lager launched in April, on-premise first.
- **Stack:** Python, pandas, matplotlib, seaborn, Jupyter, LaTeX.

## Demo
Full write-up: [report/Report.pdf](report/Report.pdf) (21 pages).

![Top 10 beer suppliers by retail and warehouse sales](Images/2_1_top_7_beer_suppliers.png)

## Data
- **Source:** Montgomery County Alcohol Beverage Services, "Warehouse and Retail Sales", on the [Montgomery County open data portal](https://data.montgomerycountymd.gov/d/v76h-r7br) ([data.gov entry](https://catalog.data.gov/dataset/warehouse-and-retail-sales)). The data was provided by Accenture for the course project; it is the same public dataset.
- **License:** Public Domain (portal metadata).
- **Content:** one row per item per month: year, month, supplier, item code, description, item type, and three volumes measured in **cases of product** (retail sales, retail transfers, warehouse sales). There are no prices.
- **Coverage used:** June-December 2017, January-February 2018, January-November 2019, and January, March, July and September 2020 (307,645 rows). The portal now also holds 2026 data; the notebook keeps years up to 2020.
- **Not in the repo:** the CSV (see How to run). Demographics come from [Census Reporter](https://censusreporter.org/profiles/05000US24031-montgomery-county-md) and appear in the report only.

## Approach
The analysis is in [notebooks/analysis.ipynb](notebooks/analysis.ipynb).
1. **Preparation:** parse the sales columns, keep 2017-2020, drop kegs and non-product categories (dunnage, reference items, store supplies): 296,872 rows remain (beer, wine, liquor, non-alcohol).
2. **Market overview:** retail vs warehouse volume, volume by item type, correlation between categories, monthly seasonality for all products and for beer.
3. **Beer competition:** top suppliers and items by total cases, yearly sales and market share of the top 7 suppliers, average cases per item-month.
4. **Strategy (report only):** product, pricing, distribution and promotion plan. The unit economics (a $22.99 twelve-pack, about 71% gross margin, break-even around 1,805 cases a month) are assumptions worked out in the report, not computed in the notebook.

## Results
| Finding | Value |
|---|---|
| Retail share of retail + warehouse volume | 22% overall, 8% for beer |
| Top beer suppliers (total cases, 2017-2020) | Crown Imports 1.73M, Miller 1.49M, Anheuser-Busch 1.45M, Heineken 0.88M |
| Top beer items | Corona Extra Loose NR (328k cases) and Corona Extra 2/12 NR (258k cases) |
| Miller share within the top 7 suppliers | 25.9% (2017) to 22.1% (2020) |
| Boston Beer share within the top 7 suppliers | 2.7% (2017) to 6.2% (2020) |
| Seasonality | 2019: lowest in January-February, peak in May and July; July 2020 is the highest month in the data |

![Market share of the top 7 beer suppliers](Images/2_5_market_share_top_suppliers.png)

## How to run
```bash
git clone https://github.com/Mturco3/liberty-brew-market-entry-analysis.git
cd liberty-brew-market-entry-analysis
python -m venv .venv
source .venv/Scripts/activate        # Windows (Git Bash); on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

# Download the dataset (about 40 MB)
mkdir -p data/raw
curl -L "https://data.montgomerycountymd.gov/api/v3/views/v76h-r7br/export.csv" -o data/raw/Warehouse_and_Retail_Sales.csv

# Run the notebook (writes the charts to Images/)
cd notebooks
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```
The report is compiled from `report/Report.tex` with LaTeX (for example `latexmk -pdf Report.tex` inside `report/`).

## Project structure
```
.
├── notebooks/analysis.ipynb   # data preparation, EDA and charts
├── Images/                    # charts from the notebook (1_*, 2_*) and Census Reporter charts (3_*)
├── report/
│   ├── Report.tex             # written report (LaTeX source)
│   └── Report.pdf             # compiled report
├── data/raw/                  # dataset (gitignored, download as above)
├── requirements.txt
└── README.md
```

## Limitations and next steps
- The time series has gaps (2 months in 2018, 4 in 2020), so yearly totals are not comparable across years and seasonality rests mainly on 2019.
- Sales are in cases, and cases of different products are not equivalent (a case of single bottles is not a case of 30-packs); there are no prices, so value-based market size and price positioning cannot be measured from this data.
- Market shares are computed within the top 7 suppliers, not over the whole beer market.
- Demographics and the pricing and break-even model come from external sources and assumptions in the report, not from the notebook.
- The presentation deck (about 130 MB) is not in the repo.

## Authors
Group 9, Data Driven Innovation course, LUISS University, 2025-2026, in collaboration with Accenture: Michele Turco, Matilde Marucci, Mattia Cervelli, Amanda Ambrosone, Eliya Allam, Chiara Valentini, Ludovica Congedo.

## License
No license yet.
