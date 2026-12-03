# Machine Learning Winter Internship

Weekly projects from my winter internship, using the Titanic passenger dataset with Python (pandas, matplotlib, seaborn).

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

## Dataset

Titanic passenger data (the same dataset as the Kaggle Titanic competition), loaded with `sns.load_dataset('titanic')`. It has 891 rows and 15 columns, including age, sex, passenger class, fare and whether the passenger survived.

## Tools used

- Python 3
- pandas
- matplotlib
- seaborn
- Google Colab

## Files

| File | Description |
|------|-------------|
| `week1/Week1_Explore_Dataset.ipynb` | Week 1 notebook: exploration and charts |
| `README.md` | Project description |
| `requirements.txt` | Libraries needed to run the notebooks |

## How to run

## How to run

**In Google Colab (easiest)**
1. Open the notebook in [Google Colab](https://colab.research.google.com/) (File -> Upload notebook), or use the Colab link below.
2. Run the first cell to install the libraries, then restart the session if asked (Runtime -> Restart session).
3. Click **Runtime -> Run all**.

**On your own computer**
1. Clone or download this repo.
2. Run `pip install -r requirements.txt`
3. Open the notebook in Jupyter or VS Code and run all cells.

**Colab notebook**
- Week 1: [Click Here](https://colab.research.google.com/drive/1vBnJo27pOeypuddBaJ6Urxl1GS-Fgnrk?usp=sharing)

## Article read (Week 1)

[Supervised versus unsupervised learning: What's the difference? (IBM)](https://www.ibm.com/blog/supervised-vs-unsupervised-learning/)

## Author

Aryan Sharma
