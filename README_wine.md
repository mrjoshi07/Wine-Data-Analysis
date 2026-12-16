# 🍷 Wine Market Analysis

Exploratory data analysis of an online wine retailer's catalogue using **Python**. The project turns messy text fields (prices like `£12.99 per bottle`, ABV like `ABV 13.5%`) into clean numeric data, then analyzes price, wine type, country, grape, alcohol strength (ABV) and vintage — ending with a one-page dashboard and auto-generated insights.

![Dashboard](wine_dashboard.png)
> Run the notebook once to generate `wine_dashboard.png`, then commit it so it shows here.

## 🚀 What the project does
- **Data cleaning (regex):** extracts numeric price, price basis (bottle / case / each) and ABV; standardizes `Rosé` → `Rose`; extracts vintage year; removes duplicates
- **Careful handling:** per-case prices are excluded from price analysis, and missing ABV is kept as `NaN` instead of `0`, so averages are not distorted
- **Price analysis:** distribution (normal and log scale), price bands, top 5 most expensive / cheapest wines, outlier detection (IQR)
- **Type, country and grape analysis:** counts, average price, average ABV (with minimum-sample filters for fair rankings)
- **ABV analysis:** distribution and ABV-vs-price correlation
- **Vintage trend:** wines per vintage year and median price
- **Country × Type heatmap** of median prices
- **Final dashboard** with KPI cards and 7 charts, plus auto-generated key insights

## 🛠 Tech Stack
Python · Pandas · NumPy · Matplotlib · Seaborn · Google Colab

## ▶️ How to Run
1. Open `Wine_Data_Analysis.ipynb` in Google Colab or Jupyter.
2. Place `WineDataset.csv` in the same folder (Colab will prompt you to upload it if it is missing).
3. Run all cells.

## 📂 Structure
```
├── Wine_Data_Analysis.ipynb
├── WineDataset.csv
├── wine_dashboard.png
└── README.md
```

## 👤 Author
**Vaibhav Joshi** — Junior Data Analyst · [GitHub](https://github.com/mrjoshi07) · [LinkedIn](https://www.linkedin.com/in/vaibhav-joshi-b81533309/)
