# Worldwide Earthquakes 2015-2024

Final project - Programming for Data Science (Hugo Alatrista-Salas)

Repository: https://github.com/JRF-cell/earthquake-analysis

Team:
- Jawed Ferhat (team head)
- Yanice Hennouche
- Roman Pons-Bouregba
- Badis Hamouri

## Goal
We follow the KDD process on a real dataset with a time, a space and an analytical dimension,
and we show the results in a Dash dashboard.

## Data
- **USGS Earthquake Catalog**: 17,003 earthquakes of magnitude 5 or more, from 2015 to 2024.
  Source: https://earthquake.usgs.gov/fdsnws/event/1/
- **World Bank population 2023** (second dataset, bonus): population of each country.
  Source: https://data.worldbank.org/indicator/SP.POP.TOTL

The two files are in the `data/` folder.

## Queries
- **Q1 - Grouping:** areas with the most earthquakes. Indonesia is first (1,739 earthquakes).
- **Q2 - Frequent patterns (Apriori):** Fiji -> deep earthquake, confidence 69%, lift 17.9.
- **Q3 - Forecasting (ARIMA):** about 141 earthquakes per month. ARIMA is not better than the average.
- **Q4 - Clustering (DBSCAN):** 24 seismic zones, they follow the tectonic plates.
- **Bonus:** Indonesia, Japan and the Philippines have many earthquakes and many inhabitants.

## Files
- `Ferhat_notebook.ipynb`: the code (functions + main) and the explanations
- `Ferhat_slides.pdf`: the slides
- `data/`: the two datasets
- `results/`: the result tables (csv) and `Ferhat_dashboard.html` (copy of the dashboard)
- `requirements.txt`: the libraries

## How to run
```
pip install -r requirements.txt
jupyter notebook Ferhat_notebook.ipynb
```
Then run all the cells. `main()` runs every step and starts the dashboard at http://127.0.0.1:8050.
We used Python 3.12.
