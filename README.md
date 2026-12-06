# Titanic Survival Prediction (Winter ML Internship)

*Status: Week 1 of 4 complete*

A machine learning internship project that uses the Titanic passenger dataset. So far it covers exploring the data with pandas and visualising it.

**Tools:** Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab

## Progress
- [x] Week 1: Explore a Dataset
- [ ] Week 2: Prepare the Data
- [ ] Week 3: Train Two Models
- [ ] Week 4: Improve and Present

---

## Week 1: Explore a Dataset

**Goal:** load and understand the data with pandas.

**Dataset:** Titanic passenger data (891 rows, 15 columns), loaded with `seaborn.load_dataset('titanic')`.

**What I did**
- Read an article on supervised vs unsupervised learning ([IBM](https://www.ibm.com/blog/supervised-vs-unsupervised-learning/)) and wrote a short explanation with two real examples of each.
- Showed the shape, column data types, missing values and basic statistics.
- Made 4 charts with seaborn and matplotlib: an age histogram, survival by sex, fare by passenger class, and a correlation heatmap.

**Findings**
- `deck` is missing 77.2% of values, `age` 19.9%, and `embarked` / `embark_town` only 0.2% each.
- Most passengers were aged roughly 20 to 40.
- Far more women than men survived.
- First class fares were much higher and more spread out than second and third class.
- Passenger class is negatively related to both fare and survival.

[Open the Week 1 notebook in Colab](https://colab.research.google.com/drive/1vBnJo27pOeypuddBaJ6Urxl1GS-Fgnrk?usp=sharing)

---

**Author:** Aryan Sharma | [GitHub repository](https://github.com/aryan6002261/winter-ml-internship)
