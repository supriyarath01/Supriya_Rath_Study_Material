# AI and Data Science: Cheat Sheet

> **Group:** 10 · AI and Data Science · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Data analytics

| Type | Question | Retail example |
|---|---|---|
| Descriptive | What happened? | Riverside sold the most: 1,590.00 |
| Diagnostic | Why? | 2025-03-03 fell to 890.00: stock-out + rejected lines |
| Predictive | What will happen? | Store 101 sells about 11 Milk 1L tomorrow |
| Prescriptive | What should we do? | Send 15 eggs to store 102 |

- **Workflow:** question → data → clean → explore → visualize → communicate.
- **EDA:** mean, median (barely moved by a few big values), min/max, standard deviation (spread), distribution, outliers (IQR rule: outside Q1 − 1.5×IQR or Q3 + 1.5×IQR).
- **Practice data (9 clean amounts):** mean 498.89 · median 540.00 · std 171.06 · no outliers.
- **Charts:** compare → bar · trend → line · relationship → scatter · spread → histogram/box · exact values → table.
- **Mistakes:** bar axis not at zero, no labels or units, pie with many slices, lines for categories, unsorted bars.

```python
fig, ax = plt.subplots(figsize=(6, 4))          # Figure = canvas, Axes = one chart
bars = ax.bar(by_store.index, by_store.values); ax.bar_label(bars, fmt="%.0f")
ax.plot(daily.index, daily.values, marker="o"); ax.set_ylim(bottom=0)
ax.set_title("..."); ax.set_xlabel("..."); ax.set_ylabel("...")
fig.tight_layout(); fig.savefig("chart.png", dpi=150)
```

## Machine learning and regression

- **AI ⊃ ML ⊃ deep learning ⊃ generative AI.**
- **Supervised** (labels) · **unsupervised** (patterns, clusters) · **reinforcement** (trial and reward).
- **Features** = inputs · **label** = answer · **training** = learning · **model** = learned formula.
- **Split:** train (learn) · validation (choose settings) · test (final score, once) · k-fold cross-validation for small data · split by time for forecasts.
- **Overfitting** = good on train, bad on test · **underfitting** = bad on both.
- **Regression** predicts a number; **classification** predicts a category; **logistic regression is classification**.
- **Linear regression:** y = m·x + c; least squares minimizes the sum of squared errors.
- **Polynomial** fits curves · **Ridge** shrinks coefficients · **Lasso** can drop features · one-hot encode categories · scale for Ridge/Lasso.
- **Forecasting:** label = units per store-SKU-day; features = weekday, holidays, price, promotions, recent sales; beat a simple baseline.

| Metric | Formula | Practice example |
|---|---|---|
| MAE | mean of absolute errors | 0.80 |
| MSE | mean of squared errors | 1.20 |
| RMSE | √MSE (punishes big errors) | 1.10 |
| R² | 1 − (sum of squared errors ÷ total squared spread) | 0.40 |

```python
model = LinearRegression().fit(X_train, y_train)
pred = model.predict(X_test)
mean_absolute_error(y_test, pred); mean_squared_error(y_test, pred) ** 0.5; r2_score(y_test, pred)
```

## NLP, transformers and Hugging Face

| Term | One line |
|---|---|
| Token / tokenizer | Piece of text / cuts text into tokens and maps them to IDs (subwords: `gp`, `##u`) |
| Embedding | Vector of numbers; similar meanings are close (cosine similarity) |
| Transformer | Network built on attention (2017) |
| Attention | Each word looks at the words that explain it ("them" → "sales") |
| Pre-training / fine-tuning | General language from huge text / adapt to your task with a small labeled set |
| LLM | Very large transformer that follows instructions and generates text, code, SQL |
| Encoder (BERT, DistilBERT) | Understands: classification |
| Decoder (GPT-style) | Generates text |
| Encoder-decoder (T5, BART) | Transforms text: translation, summaries, text-to-SQL |
| `[CLS]`, `[SEP]`, attention mask | Start token (101), end token (102), 1 = real token, 0 = padding |
| Model card | Model documentation: uses, data, limits, scores, license |
| Local vs hosted inference | Data stays in your systems vs easy API, data leaves |

```python
pipeline("sentiment-analysis", model="distilbert/distilbert-base-uncased-finetuned-sst-2-english")
pipeline("zero-shot-classification", model="facebook/bart-large-mnli")(text, candidate_labels=[...])
tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
model.save_pretrained("models/intent-distilbert"); AutoModelForSequenceClassification.from_pretrained("models/intent-distilbert")
```

## Intent classification

- **Intents:** `visualization` (chart) · `table_query` (numbers) · `out_of_scope` (not about the data).
- **Approaches:** keyword rules → TF-IDF + logistic regression → fine-tuned transformer (your choice: DistilBERT) → zero-shot.
- **Dataset:** real questions, labeling rules, consistent labels, balanced intents, hard cases, stratified split.
- **Threshold:** low confidence → ask "chart or table?" instead of guessing.

| Metric | Formula |
|---|---|
| Accuracy | correct ÷ all |
| Precision | TP ÷ (TP + FP): of those put in the tray, how many belong |
| Recall | TP ÷ (TP + FN): of those that belong, how many arrived |
| F1 | 2 × P × R ÷ (P + R) |
| Confusion matrix | Rows = actual, columns = predicted; diagonal = correct |

Worked example: 12 questions, 9 correct → accuracy 0.75; `table_query` recall 0.60; `out_of_scope` precision 0.75, recall 1.00.

## Text-to-SQL and agents

- **Hard because:** ambiguity, schema knowledge, invented columns, dialect, safety, cost.
- **Schema-aware prompt:** tables + column descriptions + few-shot examples.
- **Guardrails:** SELECT-only · one statement · allow-listed tables · add LIMIT · dry run · `maximum_bytes_billed` · timeout · read-only account.
- **Repair loop:** feed the error back to the model; limit attempts (for example, 3).
- **Evaluation:** exact match (strict) vs **execution accuracy** (compare results; fairer).
- **Agent** = model + tools + memory + loop (plan → act → observe) · **tool calling** = model asks, app runs · **routing** = intent picks a fixed path · human-in-the-loop for risky actions.

```python
config = bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)
client.query(sql, job_config=config).total_bytes_processed
bigquery.QueryJobConfig(maximum_bytes_billed=1_000_000_000); job.result(timeout=60).to_dataframe()
```

## Your ai-analytics-agent in numbers

Question → DistilBERT intent classifier (about 400 labeled questions, 3 intents, about 90% accuracy on a held-out test set) → T5-based Text-to-SQL (question + tables + friendly column descriptions) → checks (SELECT-only, known tables, LIMIT, dry run) → BigQuery → Pandas table or Matplotlib chart. Validated on about 50 questions with known answers.

## Must remember

- Pick the chart by the question; start bar axes at zero.
- Report MAE and RMSE in units; R² is the share of variation explained.
- Never tune on the test set.
- Encoders classify, decoders generate, encoder-decoders transform.
- Always show per-intent precision and recall, not only accuracy.
- Every generated query passes guardrails before it runs.
- The forecasting models in your project belonged to the forecasting side.

---
⬅️ Previous: [Text-to-SQL and AI agents](05_Text_To_SQL_And_AI_Agents.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](07_Interview_QA.md)
