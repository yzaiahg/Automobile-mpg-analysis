# Automobile Data Analysis and Predictive Modeling in R

ISTA 321: Data Mining

## Research Question
How accurately can vehicle weight, horsepower, and model year predict MPG?

## Data and Methods
The original dataset contains 398 vehicle observations. After removing six rows with missing horsepower 392 vehicles remained for analysis.

The project includes:
- Exploratory data analysis and visualizations
- Data cleaning and predictor selection
- Multiple linear regression and regression decision tree models
- Model evaluation using the same 10 cross - validation folds

## Results
Linear regression achieved an average mean squared error (MSE) of 11.92, compared with 13.61 for the decision tree.

The full data linear regression model explained approximately 80.8% of the variation in MPG. Heavier vehicles generally had lower MPG while vehicles from later model years generally had higher MPG.

## Tools
R, RStudio, R Markdown, tidyverse, caret, rpart, and rpart.plot.

## Files
- automobile_final_project.pdf — Report with methods, code, and findings
- automobile.csv — Original dataset before cleaning

## Data Source
Automobile dataset originally obtained from Kaggle.

## Author
Yzaiah Guillen
