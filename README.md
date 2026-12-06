 # Room Occupancy Estimation Using Environmental Sensor Data

**Course:** Introduction to Data Analytics — Final Project  
**Team Members:** Fiona Marie Banzon, Angel Mae Bitoon, Jelhean Caballero, Althea Jesse Ibot

## Project Overview
This project analyzes high-frequency indoor environmental sensor logs to estimate room occupancy (`0` to `3` people) without cameras. By examining CO2 concentration, ambient light intensity, sound, temperature, and PIR motion readings, we evaluate how indoor conditions differ across occupancy levels and test how accurately a supervised machine-learning classifier can predict headcount compared to a majority-class baseline.

## Repository Structure
- `data/raw/` — Original `Occupancy_Estimation.csv` dataset from the UCI Machine Learning Repository (10,129 rows × 19 columns).
- `occupancy_cleaned.csv` — Cleaned and chronologically sorted dataset with standardized `Datetime` timestamps.
- `01_clean_and_explore.ipynb` — Data inspection, cleaning documentation, IQR outlier evaluation, and exploratory visualizations.
- `02_analysis_and_modeling.ipynb` — Statistical hypothesis testing (normality and Levene's assumption checks, One-Way ANOVA, Kruskal-Wallis test), stratified train/test modeling, baseline comparison, and evaluation charts.
- `requirements.txt` — Python libraries required to reproduce the analysis.

## How to Run
1. Clone or download this repository and place `Occupancy_Estimation.csv` in the same folder as the notebooks.
2. Install the required Python dependencies:
   ```bash
   pip install -r requirements.txt
