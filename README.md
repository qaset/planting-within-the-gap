# Planting within the Gap

**How much of the Caribbean's food import bill could local farming replace?**

I'm from Jamaica, where a lot of what we eat is imported, and I wanted to know whether the numbers actually support growing more of it ourselves. 

This started as my entry for the CSO 2027 Computer Coding Olympiad and grew into a comparison across six CARICOM countries. It's a linear-programming model that estimates how much of each country's food import bill local production could replace, using FAOSTAT trade, yield and cropland data (2020–2024). Built in Python with pandas and SciPy.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/qaset/planting-within-the-gap/blob/main/notebooks/planting_within_the_gap.ipynb)

## Why this project
CARICOM's "25 by 2025" initiative, since extended as "25 by 2025+5", aims to cut the region's food import bill by 25%. This project asks a practical version of that question: given each country's own farmland and its own crop yields, which imported foods could it grow, and how much of the bill would that replace?

## Countries
Jamaica | Guyana | Belize | Trinidad and Tobago | Barbados | The Bahamas

They were chosen to cover very different farming situations, from countries with large agricultural land to small, heavily import-dependent islands.

## What the model does
1. **Loads** FAOSTAT import, production and cropland data for each country.
2. **Matches** each imported crop to the country's local yield (tonnes per hectare).
3. **Optimises** with `scipy.optimize.linprog` (HiGHS): it chooses how many hectares to plant of each crop so as to **maximise the import value replaced**, subject to:
   - a total land budget (a set share of the country's cropland);
   - a per-crop cap, so no single crop takes over the plan;
   - never growing more of a crop than the country imports.
4. **Reports** the planting mix, the hectares used and the share of the import bill replaced, for each country and side by side.

## Data
All data comes from [FAOSTAT](https://www.fao.org/faostat/en/#data), downloaded December 2026, covering 2020–2024:

| File | FAOSTAT domain | Elements |
|---|---|---|
| `data/raw/trade_CARICOM6.csv` | Crops and livestock products (TCL) | Import quantity, Import value |
| `data/raw/production_CARICOM6.csv` | Production: crops and livestock products (QCL) | Area harvested, Yield, Production |
| `data/raw/cropland_CARICOM6.csv` | Land Use (RL) | Area (Cropland) |

## How to run
Click **Open in Colab** above, then **Runtime → Run all**. The notebook reads the data straight from this repository, so no setup or Drive access is needed. Use the country dropdown and sliders to change the inputs.

## Repository structure
```
├── data/raw/      FAOSTAT CSVs
├── notebooks/     the Colab notebook
└── outputs/       exported charts
```

## Results
*To be added: comparison chart and key figures for each country.*

## Assumptions and limitations
- **Yields are national averages.** They ignore soil, rainfall and farm-level differences.
- **Crops with no local yield** are handled by one consistent rule, stated in the notebook. This affects countries that import crops they don't grow.
- **The land budget is an assumption:** a fixed share of each country's cropland, not a measure of land that is actually available.
- **Countries are national units.** FAO reports Trinidad and Tobago as one country, so results can't be split between the two islands. The same applies to the Bahamas' many islands.
- **Some values are estimated or imputed** by FAO (see the `Flag` column). The notebook counts them for each country.
- **Not modelled:** prices, farming costs, labour, climate risk, seasonality and consumer preferences.

## Future work
- Island-level data for Trinidad and Tobago and the Bahamas
- Cost and price data, to weigh profit as well as import value
- A web front end (Streamlit or Gradio)

## Author
**Queen-Aset Blissett** | BSc Computer Science, The University of the West Indies, Mona | [@qaset](https://github.com/qaset)

## Licence
MIT. See [LICENSE](LICENSE).
