# Data Analytics and Matplotlib

> **Group:** 10 · AI and Data Science · **Lesson 1 of 5** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what data analytics is, and its four types, with retail examples
> - the analytics workflow and the basic statistics of exploratory data analysis (EDA)
> - how to choose the right chart for a question
> - how to draw a bar chart and a line chart with Matplotlib, and which chart mistakes to avoid

## 1. The big picture, in plain words

**Data analytics** is the work of examining data to answer business questions and support decisions. A data engineer delivers clean, reliable data. Analytics turns that data into answers, such as "Which store sold the most?" or "Why did sales fall on Monday?"

Your CV lists "Data Analytics" and "Matplotlib". Your internship project, ai-analytics-agent, was an analytics tool: business users asked questions in plain English and got back a table or a Matplotlib chart. So you need both sides: how analysts think, and how to draw a clear chart in Python.

## 2. The four types of analytics

Analytics questions come in four types, from looking back to deciding what to do.

| Type | Question it answers | Retail example from the practice data |
|---|---|---|
| **Descriptive** | What happened? | Riverside (store 103) had the highest sales over 3 days: 1,590.00 |
| **Diagnostic** | Why did it happen? | Sales on 2025-03-03 fell to 890.00: store 102 had no eggs in stock, and two sales lines were rejected as bad data |
| **Predictive** | What will happen? | Store 101 will sell about 11 packets of Milk 1L tomorrow (the forecast) |
| **Prescriptive** | What should we do? | Send 15 units of eggs to store 102 (the replenishment plan) |

Each type builds on the one before. You cannot explain why sales fell (diagnostic) before you know that they fell (descriptive).

> 📌 **Remember:** Descriptive = what happened; diagnostic = why; predictive = what will happen; prescriptive = what to do.

## 3. The analytics workflow

Most analysis follows the same six steps. The diagram below shows them in order.

```mermaid
flowchart LR
    A["1. Question"] --> B["2. Data"]
    B --> C["3. Clean"]
    C --> D["4. Explore"]
    D --> E["5. Visualize"]
    E --> F["6. Communicate"]
```

1. **Question:** agree on exactly what to answer, such as "total sales per store for the last 3 days".
2. **Data:** find the right tables and columns.
3. **Clean:** remove duplicates, missing values and bad rows, or the answer will be wrong.
4. **Explore:** look at the numbers, their spread and any strange values.
5. **Visualize:** draw a chart that makes the answer easy to see.
6. **Communicate:** state the answer in one or two plain sentences, with the chart.

Your ai-analytics-agent automated steps 2 to 5 for a business user: it found the data with SQL, ran it on clean tables, and drew the chart.

## 4. Exploratory data analysis (EDA)

**Exploratory data analysis (EDA)** is the first look at a dataset: its size, its typical values, its spread and its surprises. It works like a doctor's first check-up: temperature, weight and blood pressure come before any diagnosis.

The basic statistics:

- **Mean:** the average: the sum divided by the count.
- **Median:** the middle value when the values are sorted. A few huge values do not move it much, so it is safer than the mean when data is skewed.
- **Minimum and maximum:** the smallest and largest values.
- **Standard deviation:** how far values typically are from the mean. Small means values are close together; large means they are spread out.
- **Distribution:** the overall shape of the values: where most of them sit, and whether they lean to one side.
- **Outlier:** a value far away from the others. It may be an error (a typo) or a real event (a bulk order). Always check before you remove it.

Let's explore the amounts of the 9 clean sales lines with Pandas. The code applies the three standard cleaning rules first.

```python
import pandas as pd

sales = pd.read_csv("sample_data/sales.csv")
stores = pd.read_csv("sample_data/stores.csv")

# The three standard cleaning rules
clean = sales.drop_duplicates()
clean = clean.dropna(subset=["qty", "amount"])
clean = clean[clean["store_id"].isin(stores["store_id"])]

print(clean["amount"].describe().round(2))

q1, q3 = clean["amount"].quantile([0.25, 0.75])
iqr = q3 - q1
print(f"outlier limits: below {q1 - 1.5 * iqr:.2f} or above {q3 + 1.5 * iqr:.2f}")
```

**Output:**

```text
count      9.00
mean     498.89
std      171.06
min      200.00
25%      360.00
50%      540.00
75%      600.00
max      720.00
Name: amount, dtype: float64
outlier limits: below 0.00 or above 960.00
```

Read it like an analyst. There are 9 lines. The mean is 498.89 and the median (the 50% row) is 540.00. The mean is a little lower than the median, because a few small lines, such as 200.00, pull it down. The **interquartile range (IQR)** is the distance between the 25% and 75% values: 600.00 − 360.00 = 240.00. A common rule calls a value an outlier if it lies more than 1.5 × IQR outside that range. Every amount here is between 0.00 and 960.00, so there are no outliers.

> ⚠️ **Common mistake:** Deleting outliers automatically. A sale of 50,000.00 might be a typo, or it might be a real bulk order. Check the source first, and only then decide.

## 5. Choosing the right chart

A chart should answer one question at a glance. Pick the chart by the question.

| Your question | Best chart | Example |
|---|---|---|
| Compare categories | Bar chart | Sales by store |
| Show a trend over time | Line chart | Daily sales |
| Show parts of a whole | Stacked bar (pie only for 2 or 3 parts) | Sales share by category |
| Show how values are spread | Histogram or box plot | Sizes of sales lines |
| Show a relationship between two numbers | Scatter plot | Footfall vs units sold |
| Show exact values | Table | A planner's order list |

## 6. Matplotlib basics: Figure and Axes

**Matplotlib** is the most widely used Python library for charts. Two objects matter:

- The **Figure** is the whole image, the canvas you save to a file.
- An **Axes** is one chart inside the Figure, with its own x-axis, y-axis, title and data.

> 💡 **Analogy:** The Figure is a sheet of paper. Each Axes is one drawing on that sheet. A sheet can hold one drawing or several side by side.

The standard way to start is `fig, ax = plt.subplots()`, which creates one Figure with one Axes. You then call methods on `ax` to draw, and on `fig` to save.

## 7. A bar chart: sales by store

```python
import matplotlib.pyplot as plt
import pandas as pd

sales = pd.read_csv("sample_data/sales.csv")
stores = pd.read_csv("sample_data/stores.csv")
clean = sales.drop_duplicates().dropna(subset=["qty", "amount"])
clean = clean[clean["store_id"].isin(stores["store_id"])]

# Total sales per store, with store names for readable labels
by_store = (clean.merge(stores, on="store_id")
                 .groupby("store_name")["amount"].sum()
                 .sort_values(ascending=False))
print(by_store)

fig, ax = plt.subplots(figsize=(6, 4))
bars = ax.bar(by_store.index, by_store.values)
ax.bar_label(bars, fmt="%.0f")            # write the value on top of each bar
ax.set_title("Total sales by store, 2025-03-01 to 2025-03-03")
ax.set_xlabel("Store")
ax.set_ylabel("Sales amount")
fig.tight_layout()
fig.savefig("sales_by_store.png", dpi=150)
```

**Output:**

```text
store_name
Riverside    1590.0
Downtown     1520.0
Lakeside     1380.0
Name: amount, dtype: float64
```

**What the chart looks like:** three blue bars, sorted from highest to lowest: Riverside (1,590), Downtown (1,520) and Lakeside (1,380). Each bar has its value printed on top. The y-axis starts at 0, so the bar heights compare fairly, and the title states the period. Sorting the bars makes the ranking obvious without reading any numbers.

## 8. A line chart: daily sales

```python
import matplotlib.pyplot as plt
import pandas as pd

sales = pd.read_csv("sample_data/sales.csv")
stores = pd.read_csv("sample_data/stores.csv")
clean = sales.drop_duplicates().dropna(subset=["qty", "amount"])
clean = clean[clean["store_id"].isin(stores["store_id"])]

daily = clean.groupby("sale_date")["amount"].sum()
print(daily)

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(daily.index, daily.values, marker="o")
ax.set_title("Daily sales, all stores")
ax.set_xlabel("Date")
ax.set_ylabel("Sales amount")
ax.set_ylim(bottom=0)                     # start at zero so the drop is not exaggerated
ax.grid(True, alpha=0.3)
fig.tight_layout()
fig.savefig("daily_sales.png", dpi=150)
```

**Output:**

```text
sale_date
2025-03-01    1980.0
2025-03-02    1620.0
2025-03-03     890.0
Name: amount, dtype: float64
```

**What the chart looks like:** a single line with a dot on each of the three dates. It falls from 1,980 on 2025-03-01 to 1,620 on 2025-03-02, then drops more steeply to 890 on 2025-03-03. The y-axis starts at 0 and a light grid helps read the values. An analyst's next step is diagnostic: why the big drop on the last day? The answer from section 2 is partly a stock-out and partly rejected data, which shows why data quality matters to analytics.

### Two charts in one figure

`plt.subplots()` can also create several Axes at once. Here, one row holds two charts, reusing `by_store` and `daily` from the code above:

```python
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 4))   # one row, two charts
ax1.bar(by_store.index, by_store.values)
ax1.set_title("Sales by store")
ax2.plot(daily.index, daily.values, marker="o")
ax2.set_title("Daily sales")
ax2.set_ylim(bottom=0)
fig.suptitle("Practice chain, 2025-03-01 to 2025-03-03")
fig.tight_layout()
fig.savefig("sales_overview.png", dpi=150)
print(f"drop from first to last day: {(daily.iloc[0] - daily.iloc[-1]) / daily.iloc[0]:.0%}")
```

**Output:**

```text
drop from first to last day: 55%
```

The saved image shows the bar chart on the left and the line chart on the right, under one shared title. Step 6 of the workflow, communicate, could then sound like this: "Riverside led sales over the three days with 1,590.00. Daily sales fell 55%, from 1,980 to 890, mainly because of a stock-out at store 102 and two rejected sales lines on 2025-03-03."

## 9. Common chart mistakes

- **A bar chart whose y-axis does not start at zero.** A small difference then looks huge.
- **No title, axis labels or units.** The reader must guess what the numbers mean.
- **A pie chart with many slices.** People cannot compare angles well; use a sorted bar chart.
- **A line chart for categories,** such as stores. Lines suggest a trend between points; use bars.
- **Too many colors or 3D effects.** They hide the message instead of showing it.
- **Unsorted bars.** Sort them, so the ranking is visible at once.

> 🎯 **Interview tip:** If asked how you choose a chart, answer with the question first: "Bars to compare categories, lines for trends over time, scatter for relationships, and a table when people need exact numbers." Then mention one rule you follow, such as starting bar axes at zero.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Data Analytics, Matplotlib" in your skills, and in your internship: "renders tabular or Matplotlib-based outputs, enabling faster self-serve analysis for business users without writing code."

In ai-analytics-agent, the agent decided whether a question needed a table or a chart. For a chart, it used Matplotlib, just like the code above: bars for comparisons, lines for trends. The full project story is in [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- Data analytics examines data to answer business questions and support decisions.
- The four types are descriptive, diagnostic, predictive and prescriptive.
- The workflow is question → data → clean → explore → visualize → communicate.
- EDA looks at mean, median, minimum, maximum, standard deviation, distribution and outliers.
- Choose the chart by the question: bars to compare, lines for trends, scatter for relationships.
- In Matplotlib, the Figure is the canvas and an Axes is one chart; start with `plt.subplots()`.
- Label every chart, start bar axes at zero, and sort bars by value.

## Check yourself

**1. "Store 102 sold no eggs on 2025-03-03 because it had none in stock." Which type of analytics is this?**

<details>
<summary>Show answer</summary>

Diagnostic analytics: it explains why something happened.

</details>

**2. The mean of a set of sales lines is much higher than the median. What does that suggest?**

<details>
<summary>Show answer</summary>

A few very large values are pulling the mean up. The data is skewed, so the median is a better "typical" value. It is also worth checking those large values as possible outliers.

</details>

**3. Which chart would you use to show daily sales for one month, and which to compare sales of 10 stores?**

<details>
<summary>Show answer</summary>

A line chart for daily sales over a month, because it shows a trend over time. A sorted bar chart to compare 10 stores, because they are categories.

</details>

**4. What is the difference between a Figure and an Axes in Matplotlib?**

<details>
<summary>Show answer</summary>

The Figure is the whole image that you save. An Axes is one chart inside it, with its own axes, title and data. `fig, ax = plt.subplots()` creates one of each.

</details>

**5. Write the line that adds the value on top of each bar, given `bars = ax.bar(...)`.**

<details>
<summary>Show answer</summary>

```python
ax.bar_label(bars, fmt="%.0f")
```

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Machine learning and regression models](02_Machine_Learning_And_Regression_Models.md)
