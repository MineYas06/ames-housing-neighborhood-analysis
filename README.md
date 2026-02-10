# ames-housing-neighborhood-analysis

# Analysis of Ames Housing Prices by Neighborhood

This project analyzes the Ames Housing dataset with a focus on how sale prices vary across neighborhoods. It includes exploratory data analysis, neighborhood-level statistics, visualizations, and normality tests for selected areas.

## Dataset

- Source: Ames Housing CSV file (`AmesHousing.csv`)
- Loaded and analyzed in the Jupyter notebook `Projet-Collecte-3.ipynb`.
- Main variables used: `SalePrice`, `Neighborhood`, and related housing features.

## Features of the analysis

- Import and cleaning of the Ames Housing dataset.
- Exploration of neighborhood frequencies (`Neighborhood` value counts).
- Descriptive statistics of sale prices for selected neighborhoods (e.g., NAmes and CollgCr).
- Visualizations of distributions (histograms and CDFs).
- Normality checks (e.g., Shapiro–Wilk test) on neighborhood sale prices.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scipy

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy
