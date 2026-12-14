# Task 2: Exploratory Data Analysis (EDA)

Dataset: Titanic (`data/titanic.csv`)
Tools: Pandas, Matplotlib, Seaborn

## What I did
1. Loaded the data and generated summary statistics (mean, median, std, quartiles, missing values).
2. Made histograms and boxplots for `Age`, `Fare`, `SibSp`, `Parch` and checked skewness.
3. Made a correlation matrix and a pairplot to see how features relate.
4. Looked for patterns and anomalies (survival by sex, class, embarkation port, age; very high and zero fares).
5. Wrote the inferences at the end of the notebook.

## Main findings
- Only 38.4% of passengers survived.
- Sex is the strongest factor: 74% of women survived vs 19% of men.
- Higher class means higher survival (63% / 47% / 24% for 1st / 2nd / 3rd).
- `Fare` is heavily right-skewed with extreme outliers (max 512).
- `Pclass` and `Fare` are strongly negatively correlated (-0.55). No serious multicollinearity.
- Children under 13 survived more (58%) than other passengers (37%).

## Files
- `eda_titanic.ipynb` - the notebook
- `data/titanic.csv` - dataset
- `images/` - saved plots

## Run
- pip install pandas matplotlib seaborn jupyter
- jupyter notebook eda_titanic.ipynb

