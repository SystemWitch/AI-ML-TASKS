# Task 3: Linear Regression

Dataset: House price data (King County, 21,613 houses) in `data/house_data.csv`
Tools: Scikit-learn, Pandas, Matplotlib

## What I did
1. Loaded the data, checked for nulls, dropped unneeded columns (`id`, `date`, `zipcode`, `lat`, `long`) and removed wrong bedroom values.
2. Split the data into train (80%) and test (20%) sets.
3. Simple linear regression: `sqft_living` -> `price`.
4. Multiple linear regression: 9 features (bedrooms, bathrooms, sqft_living, floors, waterfront, view, condition, grade, yr_built).
5. Evaluated both models with MAE, MSE and R2.
6. Plotted the regression line and actual vs predicted prices, and interpreted the coefficients.

## Results
| Model | MAE | MSE | R2 |
|---|---|---|---|
| Simple (sqft_living) | 170,824 | 6.71e10 | 0.51 |
| Multiple (9 features) | 136,804 | 4.61e10 | 0.66 |

## Files
- `linear_regression.ipynb` - the notebook
- `data/house_data.csv` - dataset
- `images/` - saved plots

## Run
```
pip install pandas matplotlib scikit-learn jupyter
jupyter notebook linear_regression.ipynb
```
