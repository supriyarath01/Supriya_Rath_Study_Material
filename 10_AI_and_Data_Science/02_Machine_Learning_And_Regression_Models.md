# Machine Learning and Regression Models

> **Group:** 10 · AI and Data Science · **Lesson 2 of 5** · **Study time:** about 45 minutes
>
> **You will learn:**
> - how AI, machine learning, deep learning and generative AI relate to each other
> - the main types of machine learning, and the ideas of features, labels, training and testing
> - how linear regression works, and how to judge it with MAE, MSE, RMSE and R²
> - how to train and test a regression model with scikit-learn, and how regression is used in retail forecasting

## 1. The big picture, in plain words

**Machine learning (ML)** is a way to make a computer learn patterns from examples, instead of writing every rule by hand. You show it many past days with their sales, and it learns how sales depend on things like the weekday or a promotion. Then it can predict a day it has never seen.

Your CV lists "Regression Models". Regression is the most common kind of ML for predicting numbers, such as how many units a store will sell tomorrow. Retail forecasting, which feeds the Safety Stock merger in your project, is exactly this kind of prediction.

## 2. AI, ML, deep learning and generative AI

These four terms are nested, each inside the one before:

| Term | Meaning | Example |
|---|---|---|
| **Artificial intelligence (AI)** | Any technique that makes computers act intelligently | Rules, search, ML, chatbots |
| **Machine learning (ML)** | AI that learns patterns from data | A regression model that forecasts sales |
| **Deep learning (DL)** | ML with large neural networks of many layers | A transformer that understands text |
| **Generative AI** | Deep learning that creates new content | A model that writes SQL or answers in English |

The diagram below shows the nesting.

```mermaid
flowchart LR
    A["Artificial intelligence"] -->|"includes"| B["Machine learning"]
    B -->|"includes"| C["Deep learning"]
    C -->|"includes"| D["Generative AI"]
```

## 3. Types of machine learning

| Type | How it learns | Retail example |
|---|---|---|
| **Supervised learning** | From examples with the correct answer (labels) | Predict tomorrow's units sold from past days with known sales |
| **Unsupervised learning** | Finds patterns without any labels | Group stores with similar sales patterns into clusters |
| **Reinforcement learning** | Learns by trial and reward | Adjust prices over time to maximize profit |

Most business ML, including forecasting and intent classification, is supervised learning.

## 4. Features, labels, training and prediction

In supervised learning:

- A **feature** is an input the model uses, such as footfall (customers that day) or a weekend flag.
- The **label** (or **target**) is the answer the model must predict, such as units sold.
- **Training** (or **fitting**) is the step where the model learns from rows that have both features and labels.
- The result is a **model**: a learned formula that turns new features into a **prediction**.

| footfall | is_weekend | units_sold |
|---|---|---|
| 180 | 1 | 14 |
| 200 | 0 | 12 |

Here `footfall` and `is_weekend` are features and `units_sold` is the label.

## 5. Train and test split, overfitting and underfitting

You must check a model on data it has never seen. So you split the data: a **training set** (often 70 to 80%) to learn from, and a **test set** (the rest) to measure how well the model works on new data. A teacher does the same: practice questions in class, but new questions in the final exam.

**Overfitting** means the model learns the training data too closely, including its noise, so it does well in training but badly on new data.

> 💡 **Analogy:** Overfitting is like a student who memorizes last year's answers but fails new questions.

**Underfitting** is the opposite: the model is too simple to capture the real pattern, so it does badly on both training and test data. A straight line for a curved pattern underfits. Comparing the training score with the test score shows which problem you have.

> 📌 **Remember:** Good on training data but bad on test data = overfitting. Bad on both = underfitting.

When you compare several models or settings, keep a third part, the **validation set**, for choosing between them. The test set is then used only once, at the end, for an honest final score. With little data, **k-fold cross-validation** helps: split the data into k parts (often 5), train on k − 1 parts and test on the remaining one, repeat k times, and average the scores.

## 6. Regression vs classification

| | Regression | Classification |
|---|---|---|
| Predicts | A number | A category |
| Example | Units of milk sold tomorrow: 11.3 | Intent of a question: `visualization` |
| Typical metrics | MAE, RMSE, R² | Accuracy, precision, recall, F1 |

> ⚠️ **Common mistake:** Calling logistic regression a regression model. Despite its name, **logistic regression** is a classification model: it predicts the probability of a class, such as "stock-out tomorrow: yes or no". You will use it for intents in the next lessons.

## 7. Simple linear regression

**Simple linear regression** predicts a label from one feature with a straight line:

```text
y = m × x + c
```

- `x` is the feature (footfall), and `y` is the prediction (units sold).
- `m` is the **slope**: how much `y` changes when `x` grows by 1.
- `c` is the **intercept**: the value of `y` when `x` is 0.

Training finds the **best-fit line**, the line closest to all the points. "Closest" is measured by **least squares**: for each point, take the vertical distance to the line (the **error**), square it, and add up all the squares. The best line is the one with the smallest total. Squaring stops positive and negative errors from cancelling out, and it makes big errors count more.

> 💡 **Analogy:** Regression is like drawing the best straight line through dots so you can predict the next dot.

A tiny example: on three days, a store had 100, 200 and 300 customers and sold 5, 9 and 10 packets of milk. NumPy's `polyfit` finds the least-squares line:

```python
import numpy as np

customers_hundreds = np.array([1, 2, 3])   # 100, 200 and 300 customers
units = np.array([5, 9, 10])               # packets sold on those days

m, c = np.polyfit(customers_hundreds, units, deg=1)   # least-squares straight line
print(f"slope m = {m:.2f}, intercept c = {c:.2f}")
print("predictions:", m * customers_hundreds + c)
```

**Output:**

```text
slope m = 2.50, intercept c = 3.00
predictions: [ 5.5  8.  10.5]
```

So units = 2.5 × (customers in hundreds) + 3: every 100 extra customers add about 2.5 packets. The errors are −0.5, 1 and −0.5. No other straight line gives a smaller sum of squared errors than 1.5.

## 8. Multiple linear regression

**Multiple linear regression** uses several features at once:

```text
units_sold = c + m1 × footfall + m2 × is_weekend
```

Each feature gets its own slope. Here `m2` answers the question "how many more units do we sell on a weekend, for the same footfall?".

Linear regression works best when a few **assumptions** roughly hold: the relationship is close to a straight line; the errors are independent of each other; the errors have about the same spread everywhere; and the features are not near-copies of each other. You do not need the math in an interview; naming these is enough.

Models also need numbers as input. A category such as the day of the week becomes several 0/1 columns, one per value; this is called **one-hot encoding** (in Pandas, `pd.get_dummies(days, columns=["weekday"])`). Models with penalties, such as Ridge and Lasso (section 11), also need **scaling**: putting features on a similar range, for example a mean of 0 and a standard deviation of 1, so the penalty treats them fairly. Plain linear regression gives the same predictions with or without scaling.

## 9. Measuring a regression model: MAE, MSE, RMSE and R²

| Metric | Meaning | Good value |
|---|---|---|
| **MAE** (mean absolute error) | Average size of the errors, in the label's units | Small |
| **MSE** (mean squared error) | Average of the squared errors; punishes big errors | Small |
| **RMSE** (root mean squared error) | Square root of MSE, back in the label's units | Small |
| **R²** (coefficient of determination) | Share of the label's variation the model explains: 1 is perfect, 0 is no better than always predicting the average | Close to 1 |

Let's work one example by hand. A model predicted units sold for 5 days:

| Day | Actual | Predicted | Error (actual − predicted) | Squared error |
|---|---|---|---|---|
| 1 | 10 | 11 | −1 | 1 |
| 2 | 12 | 12 | 0 | 0 |
| 3 | 9 | 8 | 1 | 1 |
| 4 | 11 | 11 | 0 | 0 |
| 5 | 13 | 15 | −2 | 4 |

- MAE = (1 + 0 + 1 + 0 + 2) ÷ 5 = **0.80**
- MSE = (1 + 0 + 1 + 0 + 4) ÷ 5 = **1.20**
- RMSE = √1.20 = **1.10**
- R²: the average actual value is 11. The squared distances of the actual values from 11 add up to 1 + 1 + 4 + 0 + 4 = 10. The squared errors add up to 6. So R² = 1 − 6 ÷ 10 = **0.40**.

RMSE (1.10) is larger than MAE (0.80) because of the one big error of 2 units on day 5. Now let's check with scikit-learn:

```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

actual = [10, 12, 9, 11, 13]       # real units sold on 5 days
predicted = [11, 12, 8, 11, 15]    # what a model predicted

mae = mean_absolute_error(actual, predicted)
mse = mean_squared_error(actual, predicted)
rmse = mse ** 0.5
r2 = r2_score(actual, predicted)
print(f"MAE  = {mae:.2f}")
print(f"MSE  = {mse:.2f}")
print(f"RMSE = {rmse:.2f}")
print(f"R2   = {r2:.2f}")
```

**Output:**

```text
MAE  = 0.80
MSE  = 1.20
RMSE = 1.10
R2   = 0.40
```

> 🎯 **Interview tip:** If asked "MAE or RMSE?", say: "MAE is easier to explain to the business, because it is the average error in units. RMSE punishes big misses more, so I use it when large errors are especially costly, like a stock-out of a key item."

## 10. A regression model in scikit-learn

**scikit-learn** is the standard Python library for classic machine learning. Every model follows the same steps: create it, `fit` it on training data, then `predict`. Let's predict daily Milk 1L units at one store from footfall and a weekend flag.

```python
import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.model_selection import train_test_split

# 12 days at one store: customers that day, weekend flag, and Milk 1L units sold
days = pd.DataFrame({
    "footfall":   [120, 135, 150, 160, 180, 200, 210, 230, 250, 270, 140, 190],
    "is_weekend": [0, 0, 0, 0, 1, 0, 1, 0, 1, 1, 0, 1],
    "units_sold": [8, 9, 10, 10, 14, 12, 15, 14, 17, 19, 9, 15],
})
X = days[["footfall", "is_weekend"]]   # features
y = days["units_sold"]                 # label

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)
print("coefficients:", model.coef_.round(3))
print("intercept:", round(model.intercept_, 3))

pred = model.predict(X_test)
for features, actual, p in zip(X_test.values.tolist(), y_test, pred):
    print(f"footfall={features[0]} weekend={features[1]}  actual={actual}  predicted={p:.1f}")

print(f"MAE  = {mean_absolute_error(y_test, pred):.2f}")
print(f"RMSE = {mean_squared_error(y_test, pred) ** 0.5:.2f}")
print(f"R2   = {r2_score(y_test, pred):.2f}")

new_day = pd.DataFrame({"footfall": [220], "is_weekend": [1]})
print(f"forecast for a weekend day with 220 customers: {model.predict(new_day)[0]:.1f} units")
```

**Output:**

```text
coefficients: [0.047 2.72 ]
intercept: 2.762
footfall=140 weekend=0  actual=9  predicted=9.4
footfall=270 weekend=1  actual=19  predicted=18.2
footfall=120 weekend=0  actual=8  predicted=8.4
MAE  = 0.52
RMSE = 0.56
R2   = 0.99
forecast for a weekend day with 220 customers: 15.8 units
```

Read the model in plain words: units = 2.762 + 0.047 × footfall + 2.72 × is_weekend. Every 100 extra customers add about 5 packets, and a weekend adds about 2.7 packets. `random_state=42` makes the split the same every time you run it. With only 3 test days, these scores are a toy; real models are tested on months of data.

## 11. Beyond the straight line (brief)

- **Polynomial regression** adds powers of a feature, such as footfall², so the model can follow a curve. A high power can overfit easily.
- **Ridge regression** adds a penalty for large coefficients, which keeps them small and reduces overfitting.
- **Lasso regression** uses a slightly different penalty that can push some coefficients to exactly zero, so it also drops features that do not help.

## 12. Regression in retail forecasting

Demand forecasting (see [Forecasting, safety stock and replenishment](../01_Retail_Domain_Basics/02_Forecasting_Safety_Stock_And_Replenishment.md)) is a regression problem:

- **Label:** units sold per store, SKU and day.
- **Features:** day of week, holidays and festivals, price, promotions, recent sales (yesterday, the same day last week), and sometimes weather.
- **Evaluation:** MAE or RMSE per SKU on recent weeks the model has not seen.

Two rules matter for forecasting. First, split by time, not at random: train on the past and test on the most recent weeks, because in real life you always predict the future from the past. Second, compare the model with a simple **baseline**, such as "sell the same as on the same weekday last week". A model is useful only if it beats the baseline.

The predictions come out as long decimals, such as a forecast of 11.276543219876 units in `forecast.csv`. That is why your Safety Stock merger later cuts them to 2 decimals.

## 13. Where this shows up on your CV

> 🧾 **On your CV:** "Regression Models" under Data Science & AI, and "Implemented Precision Truncate in the Safety Stock merger after forecasting".

You can now explain regression end to end: features and labels, a train and test split, the least-squares line, and the metrics. In your Fairway Stores work, the forecasting step that produces demand predictions belonged to the forecasting side; your work started after it, with the Safety Stock merger. Say that clearly, and show that you understand how such forecasts are built and judged. If an interviewer asks you to build a small model, the scikit-learn pattern in section 10 is exactly what to write.

## Quick recap

- AI contains machine learning, which contains deep learning, which contains generative AI.
- Supervised learning learns from labeled examples; regression predicts numbers, classification predicts categories.
- Features are the inputs; the label is the answer to predict.
- Split data into training and test sets; overfitting = good on training, bad on test.
- Linear regression fits the line with the smallest sum of squared errors (least squares).
- MAE and RMSE measure error in the label's units; R² measures how much variation the model explains.
- Logistic regression is a classification model, despite its name.
- Demand forecasting is a regression problem with features such as weekday, price and promotions.

## Check yourself

**1. Is predicting "how many units of rice store 103 sells tomorrow" a regression or a classification problem? Why?**

<details>
<summary>Show answer</summary>

Regression, because the answer is a number. Predicting "will store 103 run out of rice tomorrow: yes or no" would be classification.

</details>

**2. A model scores R² = 0.98 on training data but 0.45 on test data. What is the problem, and what could help?**

<details>
<summary>Show answer</summary>

Overfitting: the model memorized the training data. A simpler model, more training data, fewer features, or regularization such as Ridge or Lasso can help.

</details>

**3. Actual values are 4, 6 and 8; predictions are 5, 6 and 6. What is the MAE?**

<details>
<summary>Show answer</summary>

The errors are 1, 0 and 2. MAE = (1 + 0 + 2) ÷ 3 = 1.0.

</details>

**4. Why does least squares square the errors instead of just adding them?**

<details>
<summary>Show answer</summary>

Positive and negative errors would cancel out, so a bad line could look perfect. Squaring makes every error positive and also makes large errors count more.

</details>

**5. In the scikit-learn example, what does the weekend coefficient of 2.72 mean?**

<details>
<summary>Show answer</summary>

On a weekend day, the model predicts about 2.72 more units than on a weekday with the same footfall.

</details>

---
⬅️ Previous: [Data analytics and Matplotlib](01_Data_Analytics_And_Matplotlib.md) · 🏠 [Group home](README.md) · ➡️ Next: [NLP, transformers and Hugging Face](03_NLP_Transformers_And_Hugging_Face.md)
