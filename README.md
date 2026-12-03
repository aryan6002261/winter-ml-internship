# Machine Learning Winter Internship

Weekly projects from my winter internship, all using the Titanic passenger dataset with Python (pandas, matplotlib, seaborn, scikit-learn).

## Week 1: Explore a Dataset

Loaded and understood the data with pandas, then visualised it.

- Read an article on supervised vs unsupervised learning
- Checked shape, column data types, missing values and basic statistics
- Created 4 charts: age histogram, survival by sex, fare by passenger class, and a correlation heatmap

**Key findings**
- `deck` has the most missing values, followed by `age`
- Women survived much more often than men
- First class passengers paid higher fares and survived more often

**Notebook:** `Week1_Explore_Dataset.ipynb`

## Week 2: Prepare the Data

Cleaned and split the data so it is ready for training.

- **Missing values:** dropped `deck` (about 77% missing), filled `age` with the median and `embarked` with the most common port
- **Encoding:** label encoded `sex`, one-hot encoded `embarked`
- **Feature creation:** added `family_size` from `sibsp` and `parch`
- **Split:** 80/20 train/test split with `stratify` and `random_state=42`
- **Scaling:** `StandardScaler` fitted on the training data only, to avoid data leakage
- **Feature selection:** chose 5 features: `sex`, `pclass`, `fare`, `age`, `family_size`

**Notebook:** `Week2_Prepare_Data.ipynb`

## Dataset

Titanic passenger data (the same dataset as the Kaggle Titanic competition), loaded with `sns.load_dataset('titanic')`. It has 891 rows and 15 columns, including age, sex, passenger class, fare and whether the passenger survived.

## Tools used

- Python 3
- pandas
- matplotlib
- seaborn
- scikit-learn
- Google Colab

## Files

| File | Description |
|------|-------------|
| `Week1_Explore_Dataset.ipynb` | Week 1 notebook: exploration and charts |
| `Week2_Prepare_Data.ipynb` | Week 2 notebook: cleaning, encoding, scaling and splitting |
| `README.md` | Project description |

## How to run

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (File -> Upload notebook), or use the Colab links below.
2. Click **Runtime -> Run all**.
3. If a module is missing, run `%pip install seaborn scikit-learn` in a cell first and restart the session.

**Colab notebooks**
- Week 1: [Click Here](https://colab.research.google.com/drive/1vBnJo27pOeypuddBaJ6Urxl1GS-Fgnrk?usp=sharing)
- Week 2: [Click Here](https://colab.research.google.com/drive/1HTV3Ed2tJdpaqICy6vxg-G6VUhv-cSEI?usp=sharing)

## Article read (Week 1)

[Supervised versus unsupervised learning: What's the difference? (IBM)](https://www.ibm.com/blog/supervised-vs-unsupervised-learning/)

## Author

Aryan Sharma
