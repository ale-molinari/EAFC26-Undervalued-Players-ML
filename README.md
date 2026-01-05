# EAFC26-Undervalued-Players-ML
Machine learning project to find undervalued players in EA FC 26 Career Mode using regression (R² 0.975) and position/league filters.
# EA FC 26 Bargain Hunter

**Find undervalued players for Career Mode before the market explodes!**

This project uses machine learning to predict the "deserved" Overall Rating (OVR) of players in EA Sports FC 26 based on their attributes, then ranks them by **Value Score** = Predicted OVR - Current OVR.

## Features
- Regression models (Random Forest best performer: R² 0.975)
- Filters: budget (max OVR), position (via dummy columns), league
- Value Score ranking for scouting hidden gems

## Tech Stack
- Python, Pandas, Scikit-learn, RandomForestRegressor
- Notebook: [EA FC 26 Bargain Hunter.ipynb](ea-fc-26-find-the-best-bargains-in-career-mode.ipynb)

## How to use
1. Open the notebook
2. Run all cells
3. Use `recommend_by_budget()` with your filters, e.g.:
   ```python
   recommend_by_budget(df, scaler, best_model, max_ovr_budget=80, position='CB', League='Premier League', top_n=5)
