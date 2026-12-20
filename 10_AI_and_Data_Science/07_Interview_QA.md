# AI and Data Science: Interview Questions and Answers

> **Group:** 10 · AI and Data Science · **Study time:** about 30 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is data analytics, and what are its four types?

**Answer:** Data analytics is examining data to answer business questions and support decisions. Descriptive analytics says what happened, like sales per store last week. Diagnostic says why, like a drop caused by a stock-out. Predictive says what will happen, like tomorrow's demand, and prescriptive says what to do, like how much stock to send.

### Q2. What is exploratory data analysis, and what do you check first?

**Answer:** EDA is the first look at a dataset before any modeling or reporting. I check the number of rows, missing values and duplicates, then the mean, median, minimum, maximum and standard deviation of key columns. I look at the distribution and for outliers, for example with the IQR rule, and I check outliers at the source before removing anything.

**If they dig deeper:** The IQR rule: take the 25th percentile (Q1) and the 75th (Q3); IQR = Q3 − Q1. Values below Q1 − 1.5 × IQR or above Q3 + 1.5 × IQR are flagged as possible outliers.

### Q3. When would you use the median instead of the mean?

**Answer:** When the data is skewed or has extreme values. A few very large sales lines pull the mean up, while the median, the middle value, barely moves. So for a "typical" order size, the median is often the more honest number.

### Q4. How do you choose the right chart?

**Answer:** I start from the question. Bars compare categories, like sales by store. Lines show a trend over time, like daily sales. A scatter plot shows the relationship between two numbers, a histogram shows a distribution, and a table is best when people need exact values. I always label axes and start bar charts at zero.

### Q5. What is the difference between a Figure and an Axes in Matplotlib?

**Answer:** The Figure is the whole image, the canvas that I save to a file. An Axes is one chart inside it, with its own axes, title and data. `fig, ax = plt.subplots()` creates one of each, and `plt.subplots(1, 2)` creates two charts side by side.

### Q6. What is the difference between AI, machine learning, deep learning and generative AI?

**Answer:** They are nested. AI is any technique that makes computers act intelligently. Machine learning is AI that learns patterns from data. Deep learning is machine learning with large neural networks, and generative AI is deep learning that creates new content, such as text or SQL.

### Q7. What are supervised, unsupervised and reinforcement learning?

**Answer:** Supervised learning learns from labeled examples, like past days with known sales. Unsupervised learning finds patterns without labels, like grouping similar stores. Reinforcement learning learns by trial and reward, like adjusting prices over time. Forecasting and intent classification are both supervised.

### Q8. What are features and labels?

**Answer:** Features are the inputs a model uses to make a prediction, such as footfall or a weekend flag. The label is the answer the model must predict, such as units sold. During training, the model sees both; when predicting, it sees only the features.

### Q9. What is the difference between regression and classification?

**Answer:** Regression predicts a number, like how many units a store will sell tomorrow. Classification predicts a category, like whether a question asks for a chart or a table. They also use different metrics: MAE and RMSE for regression; accuracy, precision and recall for classification.

### Q10. What is NLP, and what is tokenization?

**Answer:** NLP, natural language processing, is the part of AI that works with human language. Tokenization is the first step: cutting text into tokens, often words or subwords, and mapping each token to an ID number. Subwords let a model handle rare words by building them from known pieces.

### Q11. What is an embedding?

**Answer:** An embedding is a vector of numbers that represents the meaning of a word or a sentence. Models learn them so that similar meanings get similar vectors, measured with cosine similarity. That is how a model knows "plot sales" and "draw a graph of sales" mean nearly the same thing.

**If they dig deeper:** Cosine similarity compares the direction of two vectors, not their length: 1 means the same direction, 0 means unrelated. It is the standard way to compare embeddings, for example to find the stored question most similar to a new one.

### Q12. What is Hugging Face?

**Answer:** Hugging Face is a platform and company for machine learning. Its Hub hosts a huge number of pre-trained models and datasets, each with a model card. Its `transformers` library lets you download, run and fine-tune models in Python, and `pipeline()` runs a task like sentiment analysis in one line.

## Level 2: Working knowledge

### Q13. Explain linear regression and least squares.

**Answer:** Linear regression predicts a number with a straight line, y = m·x + c, or with several features, one slope each. Training finds the line closest to all the data points. Least squares defines "closest": square each point's vertical error, add them up, and pick the line with the smallest total. Squaring keeps errors from cancelling and makes big errors count more.

### Q14. What is the difference between MAE, MSE, RMSE and R²?

**Answer:** MAE is the average size of the errors, in the label's units, so it is easy to explain. MSE averages the squared errors, and RMSE is its square root, back in units; both punish big errors more. R² is the share of the label's variation the model explains: 1 is perfect, and 0 is no better than predicting the average.

**If they dig deeper:** For errors of 1, 0, 1, 0 and 2 units, MAE is 0.80 and RMSE is 1.10. RMSE is higher because of the single error of 2.

### Q15. How do you detect and fix overfitting?

**Answer:** I compare the training score with the validation or test score. If the model is excellent on training data but much worse on new data, it is overfitting. Fixes are a simpler model, fewer features, more training data, or regularization like Ridge or Lasso. Underfitting is the opposite: poor scores everywhere, which needs a richer model or better features.

### Q16. Why split data into training, validation and test sets?

**Answer:** The training set teaches the model, the validation set helps me choose between models and settings, and the test set gives one honest final score on unseen data. If I tuned on the test set, the score would look better than reality. With little data, k-fold cross-validation gives a more stable estimate.

**If they dig deeper:** For forecasting, I split by time: train on the past and test on the most recent weeks, because random splits leak future information into training.

### Q17. Is logistic regression a regression model?

**Answer:** No, despite the name, it is a classification model. It predicts the probability that an example belongs to a class, such as "stock-out tomorrow: yes or no", and picks the class with the higher probability. With several classes, like three intents, it gives one probability per class.

### Q18. What is a transformer, and what does attention do?

**Answer:** A transformer is the neural network design behind almost all modern language models, introduced in 2017. Attention lets the model, for each word, weigh every other word in the text and use the important ones to understand it. In "Show sales by store and plot them", attention links "them" to "sales".

### Q19. What is the difference between pre-training and fine-tuning?

**Answer:** Pre-training teaches a model general language from a huge amount of text, which is expensive and done once by a lab. Fine-tuning takes that pre-trained model and trains it a little more on a small labeled dataset for one task. This transfer learning is how a few hundred labeled questions can give an accurate classifier.

**If they dig deeper:** For classification, a small new layer, the classification head, is added on top of the pre-trained model, with one output per class. Fine-tuning trains this head and adjusts the rest of the model slightly, usually for a few passes over the data.

### Q20. What are encoder, decoder and encoder-decoder models?

**Answer:** Encoders, like BERT and DistilBERT, read the whole text at once and are best at understanding tasks such as classification. Decoders, like GPT-style models, generate text one token at a time. Encoder-decoders, like T5, read an input and write a new output, which fits translation, summaries and text-to-SQL.

### Q21. What does `pipeline()` in Hugging Face do?

**Answer:** It bundles the tokenizer, the model and the post-processing for a task into one call. For example, `pipeline("sentiment-analysis")` takes text and returns a label and a score. Zero-shot classification, text classification and many other tasks work the same way. I pass the model name explicitly, so results do not change when defaults change.

### Q22. Explain precision, recall and F1.

**Answer:** Precision is the share of predictions for a class that are correct: of the questions I labeled "chart", how many really were. Recall is the share of real members of a class that I found: of all chart questions, how many I caught. F1 is the harmonic mean of the two, a single score that is high only when both are high.

**If they dig deeper:** If the model puts 10 questions in the chart tray and 8 are real chart questions, precision is 0.80. If there were 16 chart questions in total, recall is 8 ÷ 16 = 0.50, and F1 is 2 × 0.8 × 0.5 ÷ 1.3 = 0.62.

### Q23. What is a confusion matrix, and why use it?

**Answer:** It is a table of actual classes in the rows against predicted classes in the columns. The diagonal shows correct predictions, and every other cell shows a specific mistake, such as table questions predicted as charts. It tells me exactly which classes get mixed up, so I know where to add training examples.

### Q24. What is TF-IDF?

**Answer:** TF-IDF turns text into numbers by weighting each word: how often it appears in this text, multiplied by how rare it is across all texts. Common words like "the" get low weights, and telling words like "chart" get high ones. It is a fast, simple input for models like logistic regression, but it ignores word order and meaning.

**If they dig deeper:** `TfidfVectorizer(ngram_range=(1, 2))` also uses word pairs such as "bar chart", which keeps a little word order. A logistic regression on top then learns one weight per word or pair for each intent.

### Q25. What is Text-to-SQL, and why is it hard?

**Answer:** Text-to-SQL turns a plain-English question into a SQL query. It is hard because questions are ambiguous, the model must know the real table and column names, it may invent columns, each database has its own dialect, and a careless query can be unsafe or expensive. Schema-aware prompts and strict guardrails handle most of these problems.

### Q26. What is an AI agent, and what is tool calling?

**Answer:** An agent is a model that decides which actions to take to reach a goal. It has tools it can call, memory of the conversation and results, and a loop: plan, act, observe, repeat. Tool calling is how it acts: the model returns a structured request, such as "call `run_sql` with this query", and the application runs the tool and sends back the result.

**If they dig deeper:** A router agent follows a fixed path chosen by the intent, so it is predictable and easy to test. A free-form agent lets the model choose any tool at each step, which is more flexible but harder to test and control.

## Level 3: Advanced and scenario questions

### Q27. Your intent classifier scores 95% accuracy, but users say chart requests often come back as tables. What is going on?

**Answer:** Accuracy can hide a weak class. If most test questions are table questions, a model can miss many chart questions and still score high overall. I would check per-intent recall and the confusion matrix, which would show chart questions predicted as tables. Then I would add more chart examples, especially with tricky wording like "show", and retrain.

### Q28. The model generated SQL with a column that does not exist. How do you handle it?

**Answer:** The BigQuery dry run catches it before anything runs, because it validates tables and columns. Then the error-repair loop sends the error message back to the model with the schema and asks for a corrected query, a few times at most. To prevent it, I give the model the exact column names with clear descriptions and good examples.

**If they dig deeper:** I limit the repair loop to a few attempts, and if it still fails, the agent asks the user to rephrase. I also log every failure with the question and the error, because those logs show which column descriptions or examples to improve.

### Q29. A user types "delete last week's sales data" into the agent. What happens?

**Answer:** Several layers stop it. The intent classifier should mark it out of scope. Even if SQL were generated, the guardrails allow only single SELECT statements on allow-listed tables, so a DELETE is rejected. And the agent's BigQuery account is read-only, so it could not change data anyway.

### Q30. A generated query would scan a huge table. How do you control cost?

**Answer:** The dry run tells me the bytes a query would process before it runs, so I can reject expensive ones. I set `maximum_bytes_billed`, so BigQuery refuses to run anything above the limit. I point the agent at partitioned tables and small prepared views. Note that a LIMIT does not reduce bytes scanned in BigQuery; filters on the partition column do.

### Q31. How do you evaluate a Text-to-SQL system?

**Answer:** I build a test set of questions with known correct answers. For each, I run the generated SQL and the expected SQL and compare the results; that is execution accuracy, which is fairer than comparing SQL text. I also review the failures by type, such as wrong filters, wrong joins or invented columns, to know what to fix.

### Q32. How should the agent handle a vague question like "sales"?

**Answer:** It should not guess. The classifier's confidence will be low, so a confidence threshold sends it to a fallback: a short question back to the user, such as "Do you want a chart or a table, and for which stores and dates?" A quick clarification is better than a confident but wrong answer.

### Q33. When would you use a zero-shot model, and when a fine-tuned one?

**Answer:** Zero-shot is good for a quick start when I have no labeled data, or to pre-label data faster. A fine-tuned model is better for production: it learns the company's own wording, is usually more accurate on it, and a small model like DistilBERT is faster. So I often start zero-shot and move to fine-tuning once labeled examples exist.

### Q34. How would you forecast daily demand per store and SKU with regression?

**Answer:** The label is units sold per store, SKU and day. Features include the day of week, holidays and festivals, price, promotions and recent sales, like the same day last week. I split by time, train on the past and test on recent weeks, and compare MAE and RMSE with a simple baseline. The model is useful only if it beats that baseline.

## Questions about your CV

### Q35. Walk me through ai-analytics-agent.

**Answer:** It was an AI-assisted analytics tool in Python that I built as a Data Engineer Intern at Juvennilia Technology. Business users asked questions in plain English and got answers without writing SQL. A Hugging Face intent classifier decided whether the question wanted a chart or a table, a Text-to-SQL model turned it into BigQuery SQL, and checks made sure the SQL was safe. The agent ran it on BigQuery and showed a Pandas table or a Matplotlib chart.

### Q36. Why did you choose DistilBERT for the intent classifier?

**Answer:** Intent classification is an understanding task, so an encoder model fits. DistilBERT is a smaller, faster version of BERT that keeps most of its accuracy, so it answers quickly. And as a pre-trained model, it fine-tunes well with a few hundred labeled examples, which matched the size of my dataset, about 400 questions.

### Q37. How did you build and evaluate the intent classifier?

**Answer:** I fine-tuned a pre-trained DistilBERT model from Hugging Face on about 400 labeled example questions with three intents: `visualization`, `table_query` and `out_of_scope`. I kept a held-out test set aside, and the model reached about 90% accuracy on it. Beyond accuracy, I looked at the per-intent results, because mixing up charts and tables is what users notice.

### Q38. How did you make sure the generated SQL was safe and correct?

**Answer:** For safety, every query went through checks before running: SELECT-only, only known tables, a LIMIT, and a BigQuery dry run. For correctness, the model got the question together with the table and column names, with friendly column descriptions. Then I validated the agent with a test set of about 50 questions with known correct answers, comparing its SQL results with the expected results and checking the charts.

### Q39. What did your data preparation for the agent involve?

**Answer:** I wrote Python scripts and BigQuery SQL to extract, clean and prepare the tables the agent queried. I gave columns clear names and built simple views, so the Text-to-SQL model could understand the schema and write simpler queries. Clean, simple tables were as important for the agent's accuracy as the models themselves.

### Q40. Your CV lists regression models. Where have you used regression?

**Answer:** Regression is part of my data science skills: I can build, train and evaluate a regression model in scikit-learn, with a proper split and MAE, RMSE and R². In my retail work, it sits right next to my pipelines: the forecasting step before my Safety Stock merger predicts daily demand per store and SKU. Those forecasting models belonged to the forecasting side, so my part was the data around them and the merger after them.

---
⬅️ Previous: [Cheat sheet](06_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Java](../11_Java/README.md)
