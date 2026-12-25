# Titanic Survival Prediction (Winter ML Internship)

*Status: All 4 weeks complete*

A machine learning internship project that predicts whether a Titanic passenger survived. It covers the full workflow: exploring the data, preparing it, training and comparing two models, then improving the best one and explaining the results.

**Tools:** Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab

## Progress
- [x] Week 1: Explore a Dataset
- [x] Week 2: Prepare the Data
- [x] Week 3: Train Two Models
- [x] Week 4: Improve and Present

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

## Week 2: Prepare the Data

**Goal:** clean the data and split it for training.

**What I did**

| Step | Why |
|---|---|
| Drop `deck` | About 77% of values are missing, so filling it would invent most of the column. |
| Drop redundant columns (`alive`, `class`, `who`, ...) | They repeat other columns, and `alive` leaks the answer. |
| Fill missing `age` with the median | The median is not pulled by extreme ages. |
| Fill missing `embarked` with the most common port | Only 2 values are missing. |
| Label encode `sex` (male = 0, female = 1) | Two categories only. |
| One-hot encode `embarked` | The ports have no order. |
| Scale numeric columns with `StandardScaler` | Puts the numbers on a similar scale so fare does not dominate. |

- Split 80/20 with `train_test_split` (`random_state=42`, `stratify=y`): **712 training rows and 179 test rows**.
- Split before scaling, so the test data never influences the scaler.
- Explained why we test on data the model has not seen: to get an honest estimate of real-world performance and avoid trusting a model that only memorised the training data (overfitting).

**The 5 features I chose:** `sex`, `pclass`, `fare`, `age`, `family_size`.

[Open the Week 2 notebook in Colab](https://colab.research.google.com/drive/16YNo7WmRGZfhhjUzh0RiSfx8XcYE4dQs?usp=sharing)

## Week 3: Train Two Models

**Goal:** build and compare models with scikit-learn.

The target `survived` is a category, so this is a classification problem. Both models use the same 5 features and the same 80/20 split.

- **Logistic Regression:** a simple, fast model that is easy to explain.
- **Random Forest:** many decision trees combined (`n_estimators=200`, `max_depth=5` to limit overfitting).

**Test set results**

| Model | Accuracy | Precision | Recall | F1 score |
|---|---|---|---|---|
| Logistic Regression | 0.810 | 0.769 | 0.725 | 0.746 |
| Random Forest | 0.804 | 0.804 | 0.652 | 0.720 |

**Overfitting check**

| Model | Train accuracy | Test accuracy | CV accuracy (5-fold) |
|---|---|---|---|
| Logistic Regression | 0.798 | 0.810 | 0.788 |
| Random Forest | 0.860 | 0.804 | 0.819 |

Logistic Regression is slightly better on test accuracy, F1 and survivor recall, and its train and test scores are almost equal. Random Forest has a larger train-test gap (mild overfitting) but the higher cross-validation score, so I carried it into Week 4 to tune further.

[Open the Week 3 notebook in Colab](https://colab.research.google.com/drive/13RXAuXJpRSivkxFPJ2BlFCzmFYQA8eXn?usp=sharing)

## Week 4: Improve and Present

**Goal:** tune the best model, find the features that mattered most, and check where it could go wrong.

**Two improvements to the Random Forest**
1. **GridSearchCV:** best settings `n_estimators=200`, `max_depth=None`, `min_samples_leaf=3`.
2. **New features:** `is_alone`, `fare_per_person`, `is_child`, `embarked_Q`, `embarked_S` (10 features instead of 5).

| Version | CV acc. | Test acc. | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Baseline (before) | 0.826 | 0.799 | 0.789 | 0.652 | 0.714 |
| Improvement 1: tuned settings | 0.834 | 0.799 | 0.780 | 0.667 | 0.719 |
| Improvement 2: new features | 0.817 | 0.799 | 0.811 | 0.623 | 0.705 |
| Both together | 0.836 | 0.810 | 0.807 | 0.667 | 0.730 |

The final model was chosen by cross-validated accuracy ("both together"), so the test set stayed a fair final check. The test gain is only about one point, which is small and may be noise.

**Most important features:** `sex` (0.355), `fare` (0.156), `fare_per_person` (0.152), then `age` and `pclass`.

**Final accuracy:** 81.0% on 179 unseen passengers, give or take about 5.7 points. A model that always guesses "died" would score 61.5%.

**Where it could go wrong**
- Small test set, so the true accuracy could be a few points higher or lower.
- Weakest for first-class passengers (73.3% correct, vs 91.2% for second class and 81.0% for third).
- Survivor recall is 0.67, so it misses about one in three real survivors.
- It learns patterns from one 1912 event and shows links, not causes.

[Open the Week 4 notebook in Colab](https://colab.research.google.com/drive/1R1ECH4JV_IvzpslNB6-MeJ8oDuFddvu6?usp=sharing)

---

**Author:** Aryan Sharma | [GitHub repository](https://github.com/aryan6002261/winter-ml-internship)
