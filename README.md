# Titanic Survival Prediction (Winter ML Internship)

*Status: Weeks 1-3 of 4 complete*

A machine learning internship project that uses the Titanic passenger dataset. So far it covers exploring the data, preparing it, and training and comparing two models.

**Tools:** Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab

## Progress
- [x] Week 1: Explore a Dataset
- [x] Week 2: Prepare the Data
- [x] Week 3: Train Two Models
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

---

**Author:** Aryan Sharma | [GitHub repository](https://github.com/aryan6002261/winter-ml-internship)
