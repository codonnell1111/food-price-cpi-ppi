# Food Price Changes: CPI vs PPI (2023–2026)

This project analyzes consumer and producer food price changes using CPI and PPI data from data.gov. It computes **annual percent changes** for 2023–2026 (with 2025–2026 using **forecast midpoints** where available), compares the averages, and visualizes the results.

## Key Question
> What was the average annual increase in food prices for **consumers** vs **producers** from 2023–2026, and how do they differ?

## Headline Findings
- CPI (All Food) average, 2023–2026: **~3.3%**  
- PPI (avg of farm/wholesale food items) average, 2023–2026: **~-0.61%**  
- Difference (CPI avg - PPI avg): **~3.91 percentage points**

> Note: 2025–2026 are forecasts (midpoint of prediction interval). The PPI forecast midpoints are available for farm-level and wholesale food items; we take an unweighted average across those items to proxy a producer-level index.

## Repository Structure
```
.
├── data/
│   ├── CPIForecast.csv
│   └── PPIForecast.csv
├── outputs/
│   ├── cpi_all_food_2023_2026.png
│   ├── ppi_food_avg_2023_2026.png
│   └── avg_comparison_cpi_vs_ppi_2023_2026.png
├── analysis_food_prices_cpi_ppi_2023_2026.ipynb
└── README.md
```

## How to Run
1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies:
   ```bash
   pip install pandas matplotlib numpy
   ```
3. Place the raw CSVs in `./data/`:
   - `CPIForecast.csv`
   - `PPIForecast.csv`
4. Open and run the notebook:
   ```bash
   jupyter notebook analysis_food_prices_cpi_ppi_2023_2026.ipynb
   ```
5. Outputs (plots) will be saved to `./outputs/`.

## Methodology
- **CPI**: Use the `Top-level == "All food"` series and take:
  - `Annual 2023`, `Annual 2024`, `Mid point of prediction interval 2025`, `Mid point of prediction interval 2026`.
- **PPI**: Use all items that provide `Mid point of prediction interval 2025` (13 farm/wholesale food series) and compute an **unweighted mean** across items for each of:
  - `Annual 2023`, `Annual 2024`, `Mid point of prediction interval 2025`, `Mid point of prediction interval 2026`.
- Compute simple averages across the four annual values to get 2023–2026 means, then compare.

## Reproducibility
All logic to reproduce the numbers and plots is contained in the notebook. If you want to adapt the method (e.g., use a different PPI basket or weights), update the selection logic in the notebook.

## License
MIT (adjust as needed).
