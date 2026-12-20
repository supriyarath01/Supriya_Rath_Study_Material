# Intent Classification

> **Group:** 10 · AI and Data Science · **Lesson 4 of 5** · **Study time:** about 30 minutes
>
> **You will learn:**
> - what intent classification is, and the intents of an analytics assistant
> - four ways to build an intent classifier, from keyword rules to fine-tuned transformers
> - how to build a labeled dataset and measure a classifier with accuracy, precision, recall, F1 and a confusion matrix
> - how a confidence threshold and a fallback question prevent wrong answers

## 1. The big picture, in plain words

An **intent** is what a user wants to achieve with a message. **Intent classification** is deciding the intent of each message, so the system can send it to the right next step. It is a **classification** task: the answer is one category from a fixed list.

In your ai-analytics-agent, intent classification was the first step. Before writing any SQL, the agent had to know: does the user want a chart, a table, or something the agent cannot help with?

> 💡 **Analogy:** Intent classification is like sorting incoming letters into the right department's tray.

## 2. The intents of an analytics assistant

Your agent used three intents:

| Intent | Meaning | Example questions |
|---|---|---|
| `visualization` | The user wants a chart | "Plot daily sales for store 101" · "Show a bar chart of sales by region" |
| `table_query` | The user wants numbers or rows | "List the top 5 SKUs by sales" · "How many units of bread did store 102 sell?" |
| `out_of_scope` | The question is not about the data | "What is the weather tomorrow?" · "Reset my email password" |

The `out_of_scope` intent matters as much as the other two. Without it, the agent would try to write SQL for "tell me a joke".

## 3. Four ways to build a classifier

| Approach | How it works | Strengths | Weaknesses |
|---|---|---|---|
| **Keyword rules** | "plot", "chart", "graph" → `visualization` | Simple and easy to explain | Brittle: misses new wording; "show" can mean either |
| **TF-IDF + logistic regression** | Word weights fed to a classic ML model | Fast, works with little data | Sees words, not meaning or word order |
| **Fine-tuned transformer** | A pre-trained model such as DistilBERT trained further on labeled questions | Understands meaning; usually the most accurate | Needs labeled data and more computing power |
| **Zero-shot model** | A model picks among label names it was never trained on | No labeled data needed | Slower; weaker on company-specific wording |

Your project used the third approach: DistilBERT from Hugging Face, fine-tuned on about 400 labeled questions. Section 9 shows all three ML approaches in code.

## 4. Building a labeled dataset

A **labeled dataset** is a list of example questions, each with its correct intent. Its quality decides the classifier's quality.

1. **Collect real questions** from business users, analysts and old requests, not only questions you invent.
2. **Write labeling rules**, for example: "'show' with a chart word is `visualization`; 'show' with numbers is `table_query`."
3. **Label consistently.** A second person checks a sample, and you fix disagreements.
4. **Balance the intents**, so no intent has only a handful of examples.
5. **Include hard cases**: very short questions, typos, mixed wording, and plenty of `out_of_scope` examples.

Then split it into three parts. The **training set** (often about 70%) teaches the model. The **validation set** (about 15%) helps you choose settings. The **test set** (about 15%) is used once, at the end, for the honest final score. A **stratified** split keeps the same mix of intents in every part.

> 📌 **Remember:** Never tune your model on the test set. If you do, the final score looks better than the model really is.

## 5. Measuring a classifier

Four outcomes matter for each intent, say `visualization`:

- **True positive (TP):** a chart question predicted as `visualization`.
- **False positive (FP):** another question wrongly predicted as `visualization`.
- **False negative (FN):** a chart question predicted as something else.

From these come the metrics:

| Metric | Formula | Question it answers |
|---|---|---|
| **Accuracy** | correct ÷ all | How often is the model right overall? |
| **Precision** | TP ÷ (TP + FP) | Of the questions put in this tray, how many belong there? |
| **Recall** | TP ÷ (TP + FN) | Of the questions that belong in this tray, how many reached it? |
| **F1 score** | 2 × precision × recall ÷ (precision + recall) | One number that balances precision and recall |

A **confusion matrix** is a table of actual intents (rows) against predicted intents (columns). The diagonal holds the correct answers; everything else is a mistake, and its position tells you which intents get confused.

### A worked example

A test set has 12 questions: 4 `visualization`, 5 `table_query` and 3 `out_of_scope`. The model makes three mistakes: one chart question predicted as a table, one table question predicted as a chart, and one table question predicted as out of scope.

```python
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

labels = ["visualization", "table_query", "out_of_scope"]
y_true = ["visualization"] * 4 + ["table_query"] * 5 + ["out_of_scope"] * 3
y_pred = (["visualization", "visualization", "visualization", "table_query"]
          + ["table_query", "table_query", "table_query", "visualization", "out_of_scope"]
          + ["out_of_scope", "out_of_scope", "out_of_scope"])

print(confusion_matrix(y_true, y_pred, labels=labels))
print(f"accuracy: {accuracy_score(y_true, y_pred):.2f}")
print(classification_report(y_true, y_pred, labels=labels, digits=2))
```

**Output:**

```text
[[3 1 0]
 [1 3 1]
 [0 0 3]]
accuracy: 0.75
               precision    recall  f1-score   support

visualization       0.75      0.75      0.75         4
  table_query       0.75      0.60      0.67         5
 out_of_scope       0.75      1.00      0.86         3

     accuracy                           0.75        12
    macro avg       0.75      0.78      0.76        12
 weighted avg       0.75      0.75      0.74        12
```

Check the numbers by hand. 9 of 12 are correct, so accuracy is 0.75. For `table_query`, 3 of its 5 questions were found, so recall is 3 ÷ 5 = 0.60. For `out_of_scope`, all 3 were found (recall 1.00), but 4 questions were put in its tray and one of them was a real table question, so precision is 3 ÷ 4 = 0.75. **Support** is the number of true questions of each intent. The **macro average** treats every intent equally; the **weighted average** weights them by support.

Which mistake costs more? An `out_of_scope` false positive refuses a real business question, which annoys users. An `out_of_scope` false negative sends an unrelated question to the SQL generator, which wastes time and can produce nonsense. So look at precision and recall per intent, not only at accuracy.

> ⚠️ **Common mistake:** Reporting only accuracy. With unbalanced intents, a model that never predicts a rare intent can still score high accuracy. Always show per-intent precision, recall and the confusion matrix.

## 6. Confidence threshold and fallback

A classifier gives a **confidence** (a probability) for each intent. If the top confidence is low, the model is guessing. A **confidence threshold** handles this: below it, the agent does not guess. It asks a **fallback question** instead, such as "Would you like a chart or a table?", or it politely says the question is outside its scope.

This trades a little convenience for a lot of trust. A wrong chart for a confident-sounding answer hurts users more than one short follow-up question.

## 7. Example 1: TF-IDF and logistic regression

**TF-IDF** (term frequency–inverse document frequency) turns each question into word weights. A word gets a high weight if it appears in this question but is rare across all questions, like "chart". Common words like "the" get low weights. **Logistic regression** then learns which weights point to which intent. First, the labeled examples:

```python
train = [
    ("plot daily sales for store 101", "visualization"),
    ("show a bar chart of sales by store", "visualization"),
    ("draw a line chart of weekly revenue", "visualization"),
    ("visualize units sold by category", "visualization"),
    ("graph the trend of milk sales this month", "visualization"),
    ("chart sales by region", "visualization"),
    ("list the top 5 skus by sales", "table_query"),
    ("what were total sales yesterday", "table_query"),
    ("how many units of bread did store 102 sell", "table_query"),
    ("give me the stock on hand for each store", "table_query"),
    ("which store had the highest sales in march", "table_query"),
    ("show the sales numbers for store 103", "table_query"),
    ("what is the weather tomorrow", "out_of_scope"),
    ("tell me a joke", "out_of_scope"),
    ("who won the cricket match", "out_of_scope"),
    ("book a meeting room for monday", "out_of_scope"),
    ("what is the capital of france", "out_of_scope"),
    ("reset my email password", "out_of_scope"),
]
```

Then the model, and predictions with a threshold of 0.5:

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

texts = [text for text, _ in train]
intents = [intent for _, intent in train]

# TF-IDF turns each question into word weights; logistic regression learns the intents
model = make_pipeline(TfidfVectorizer(ngram_range=(1, 2)), LogisticRegression(C=10, max_iter=1000))
model.fit(texts, intents)

THRESHOLD = 0.5   # below this, ask the user instead of guessing
for question in ["plot sales by category for march",
                 "list stores with zero stock",
                 "draw a chart of daily units sold",
                 "when does the canteen open",
                 "sales"]:
    probs = model.predict_proba([question])[0]
    best = probs.argmax()
    intent, confidence = model.classes_[best], probs[best]
    if confidence < THRESHOLD:
        intent = "ask_user"
    print(f"{question!r:36} -> {intent:13} ({confidence:.2f})")
```

**Output:**

```text
'plot sales by category for march'   -> visualization (0.73)
'list stores with zero stock'        -> table_query   (0.57)
'draw a chart of daily units sold'   -> visualization (0.85)
'when does the canteen open'         -> ask_user      (0.46)
'sales'                              -> ask_user      (0.45)
```

The first three are right. The canteen question is interesting: the model's top guess (`table_query`, 0.46) is wrong, but the confidence is low, so the threshold catches it. The one-word question "sales" is truly unclear, so asking the user is the right behavior. With only 18 examples, the confidences are modest; your real project used about 400.

## 8. Example 2: fine-tuning DistilBERT

This is how a transformer intent classifier is trained with Hugging Face. It is a sketch to read, not to run on a laptop without a GPU; `intents_train.csv` and `intents_val.csv` are assumed files with the columns `text` and `intent`.

```python
from datasets import load_dataset
from transformers import (AutoModelForSequenceClassification, AutoTokenizer,
                          Trainer, TrainingArguments)

labels = ["visualization", "table_query", "out_of_scope"]
id2label = dict(enumerate(labels))
label2id = {name: i for i, name in id2label.items()}

data = load_dataset("csv", data_files={"train": "intents_train.csv", "validation": "intents_val.csv"})
tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
data = data.map(lambda batch: tokenizer(batch["text"], truncation=True), batched=True)
data = data.map(lambda row: {"label": label2id[row["intent"]]})

model = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased", num_labels=3, id2label=id2label, label2id=label2id)

args = TrainingArguments(output_dir="models/intent-distilbert", eval_strategy="epoch",
                         num_train_epochs=3, learning_rate=2e-5,   # common starting values
                         per_device_train_batch_size=16)
trainer = Trainer(model=model, args=args, train_dataset=data["train"],
                  eval_dataset=data["validation"], processing_class=tokenizer)
trainer.train()
trainer.save_model("models/intent-distilbert")
```

The pre-trained DistilBERT gets a new, small **classification head** with 3 outputs, one per intent. Training adjusts the whole model a little, so it learns your company's wording. After training, `pipeline("text-classification", model="models/intent-distilbert")` returns the intent and its confidence for any question.

## 9. Example 3: zero-shot classification

A zero-shot model needs no training data. Descriptive label names work better than short codes:

```python
from transformers import pipeline

zero_shot = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")
labels = ["a request for a chart or graph",
          "a request for a table of data",
          "a question unrelated to sales data"]
result = zero_shot("Plot weekly sales for store 101", candidate_labels=labels)
print(result["labels"][0], round(result["scores"][0], 2))
```

**Example output (yours may look slightly different):**

```text
a request for a chart or graph 0.91
```

Zero-shot is a good way to start before you have labeled data, or to help label data faster. For production, a fine-tuned model is usually more accurate and faster.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Intent Classification" in your skills, and "uses a Hugging Face intent classifier to detect visualization requests".

Your classifier was DistilBERT, fine-tuned on about 400 labeled questions with three intents, `visualization`, `table_query` and `out_of_scope`, and it reached about 90% accuracy on a held-out test set. Interviewers will ask how you measured it. Answer with this lesson: accuracy on a held-out test set, plus per-intent precision and recall and the confusion matrix, and a confidence threshold for unclear questions. The project story is in [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- Intent classification sorts each message into one intent from a fixed list.
- The agent's intents were `visualization`, `table_query` and `out_of_scope`.
- Approaches: keyword rules, TF-IDF + logistic regression, a fine-tuned transformer, or zero-shot.
- A good labeled dataset uses real questions, clear labeling rules, balanced intents and hard cases.
- Split into training, validation and test sets; use the test set only once.
- Precision = TP ÷ (TP + FP); recall = TP ÷ (TP + FN); F1 balances them; the confusion matrix shows which intents get mixed up.
- Below a confidence threshold, ask the user instead of guessing.

## Check yourself

**1. Why does an analytics assistant need an `out_of_scope` intent?**

<details>
<summary>Show answer</summary>

Without it, every message would be forced into "chart" or "table", so the agent would try to write SQL for unrelated questions like "tell me a joke". `out_of_scope` lets it refuse politely.

</details>

**2. The model put 10 questions in the `visualization` tray; 8 of them were chart questions. There were 16 chart questions in total. What are precision and recall?**

<details>
<summary>Show answer</summary>

Precision = 8 ÷ 10 = 0.80. Recall = 8 ÷ 16 = 0.50. The model is usually right when it says "chart", but it misses half of the chart questions.

</details>

**3. What does a confusion matrix show that accuracy does not?**

<details>
<summary>Show answer</summary>

Which intents get confused with which. For example, it shows if table questions are often predicted as charts, so you know where to add training examples.

</details>

**4. A question gets 0.42 for `table_query`, 0.40 for `visualization` and 0.18 for `out_of_scope`. With a threshold of 0.5, what should the agent do?**

<details>
<summary>Show answer</summary>

Ask a fallback question, such as "Would you like a chart or a table?", because the top confidence (0.42) is below the threshold.

</details>

**5. Why use a validation set when you already have a test set?**

<details>
<summary>Show answer</summary>

You use the validation set to choose settings and compare models. The test set stays untouched until the end, so the final score is honest. Tuning on the test set would make the score look better than real performance.

</details>

---
⬅️ Previous: [NLP, transformers and Hugging Face](03_NLP_Transformers_And_Hugging_Face.md) · 🏠 [Group home](README.md) · ➡️ Next: [Text-to-SQL and AI agents](05_Text_To_SQL_And_AI_Agents.md)
