# Car Fuel Efficiency Predictor
Predicts a car's mileage (mpg) from engine and weight features.

## Question
Can I predict a car's mpg from its engine and weight?

## Data
Auto MPG dataset (398 cars, 1970-1982), loaded via seaborn.

## What I did
- Cleaned missing horsepower values (median fill)
- Explored patterns with groupby and charts
- Compared baseline, linear regression, decision tree and random forest
- Checked results with 5-fold cross-validation

## Results
Random forest was the best model. In 5-fold cross-validation its average error was
1.98 mpg, compared with 6.54 mpg for a baseline that always guesses the average
(about 70% lower). On a single train/test split it reached an error of 1.65 mpg
and R² of 0.91.

## Limitations
Small, older dataset; no turbo or hybrid cars.

## How to run
Open the notebook in Google Colab and run all cells.
