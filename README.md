# Week 1: Explore a Dataset

Internship project exploring the Titanic passenger dataset with Python (pandas, matplotlib, seaborn).

## Overview

This project covers the basics of loading and understanding a dataset:

- Read an article on supervised vs unsupervised learning
- Loaded the Titanic dataset with pandas in Google Colab
- Checked shape, column data types, missing values and basic statistics
- Created 4 visualisations to understand patterns in the data

## Dataset

Titanic passenger data (the same dataset as the Kaggle Titanic competition), loaded with `sns.load_dataset('titanic')`. It has 891 rows and 15 columns, including age, sex, passenger class, fare and whether the passenger survived.

## What the notebook does

1. **Load data** with pandas
2. **Explore data**: `df.shape`, `df.dtypes`, `df.info()`, missing value counts, `df.describe()`
3. **Visualise data**:
   - Histogram of passenger age
   - Survival count by sex
   - Boxplot of fare by passenger class
   - Correlation heatmap of numeric features

## Key findings

- `deck` has the most missing values, followed by `age`
- Women survived much more often than men
- First class passengers paid much higher fares and survived more often

## Tools used

- Python 3
- pandas
- matplotlib
- seaborn
- Google Colab

## Files

| File | Description |
|------|-------------|
| `Week1_Explore_Dataset.ipynb` | Main notebook with code, outputs and charts |
| `README.md` | Project description |

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com/) (File → Upload notebook), or use the Colab link below.
2. Click **Runtime → Run all**.
3. If seaborn is missing, run `%pip install seaborn` in a cell first.

**Colab notebook:** [Click Here](https://colab.research.google.com/drive/1vBnJo27pOeypuddBaJ6Urxl1GS-Fgnrk?usp=sharing)

## Article read

[Supervised versus unsupervised learning: What's the difference? (IBM)](https://www.ibm.com/blog/supervised-vs-unsupervised-learning/)

## Author

Aryan Sharma
