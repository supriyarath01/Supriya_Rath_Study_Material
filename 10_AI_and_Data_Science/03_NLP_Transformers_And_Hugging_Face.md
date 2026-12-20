# NLP, Transformers and Hugging Face

> **Group:** 10 · AI and Data Science · **Lesson 3 of 5** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how computers turn text into numbers: tokens, tokenization and embeddings
> - what a transformer is, what attention does, and how pre-training and fine-tuning work
> - the difference between encoder, decoder and encoder-decoder models
> - how to use Hugging Face: the Hub, `pipeline()`, tokenizers, model cards, and saving and loading models

## 1. The big picture, in plain words

**Natural language processing (NLP)** is the part of AI that works with human language: reading it, classifying it, translating it and writing it. Your ai-analytics-agent was an NLP system. It read a business user's question in plain English, decided what kind of request it was, and turned it into SQL.

Computers only work with numbers, so every NLP system starts by turning text into numbers. Today, the best models for this are **transformers**, and **Hugging Face** is the main place to find and use them.

## 2. Tokens and tokenization

A **token** is a small piece of text that a model handles as one unit: often a whole word, sometimes part of a word or a punctuation mark. **Tokenization** is cutting text into tokens. A **tokenizer** then maps each token to an ID number from its fixed **vocabulary** (the list of all tokens it knows).

Modern tokenizers use **subwords**. A common word stays whole, while a rare word is split into known pieces. For example, BERT-style tokenizers split "GPU" into `gp` and `##u`, where `##` means "joined to the previous piece". So the model never meets a word it cannot represent.

> 💡 **Analogy:** Tokenization is like cutting a sentence into LEGO bricks. Common words are ready-made bricks; a rare word is built from smaller bricks.

## 3. Embeddings

An **embedding** is a list of numbers (a **vector**) that represents the meaning of a token or a sentence. Models learn embeddings so that texts with similar meanings get similar vectors. Similarity is usually measured with **cosine similarity**: 1.0 means pointing the same way (very similar), and 0.0 means unrelated.

Let's see the idea with tiny, made-up embeddings of only 3 numbers:

```python
import numpy as np

# Made-up 3-number embeddings, only to show the idea (real ones have hundreds of numbers)
emb = {
    "plot":    np.array([0.9, 0.1, 0.0]),
    "chart":   np.array([0.8, 0.2, 0.1]),
    "table":   np.array([0.1, 0.9, 0.2]),
    "weather": np.array([0.0, 0.1, 0.9]),
}

def cosine(a, b):
    """1.0 = same direction (same meaning), 0.0 = unrelated."""
    return float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))

for word in ["chart", "table", "weather"]:
    print(f"plot vs {word}: {cosine(emb['plot'], emb[word]):.2f}")
```

**Output:**

```text
plot vs chart: 0.98
plot vs table: 0.21
plot vs weather: 0.01
```

"Plot" is close to "chart", far from "table", and unrelated to "weather". A real model learns such vectors from huge amounts of text. This is why an intent classifier can tell that "draw a graph of sales" and "plot sales" mean the same thing, even with different words.

> 💡 **Analogy:** Embeddings are like addresses on a map where words with similar meanings live in the same neighborhood.

## 4. Transformers and attention

A **transformer** is a type of neural network introduced in 2017 (in the paper "Attention Is All You Need"). Almost every modern language model is a transformer.

Its key idea is **attention**. When the model reads a word, attention lets it look at every other word in the text and decide which ones matter for understanding this one. Take "Show sales by store and plot them". To understand "them", attention links it strongly to "sales". Take "store" in "sales by store" (a shop) and in "store the file" (save): attention uses the neighboring words to pick the right meaning.

> 💡 **Analogy:** Attention works like a reader with a highlighter. For each word, they quickly highlight the other words in the sentence that explain it.

## 5. Pre-training and fine-tuning

Training a large model from zero needs enormous text and computing power. So we use **transfer learning** in two steps:

1. **Pre-training:** a company or lab trains a model on a huge amount of general text. BERT, for example, learned by guessing hidden words in sentences from books and Wikipedia. The model learns grammar, word meanings and common facts.
2. **Fine-tuning:** you take that pre-trained model and train it a little more on your own small, labeled dataset for one task, such as sorting questions into intents.

> 💡 **Analogy:** Fine-tuning is like hiring an experienced chef and teaching them your restaurant's menu in a week. You do not teach cooking from the beginning.

This is how your intent classifier was built: a pre-trained DistilBERT model, fine-tuned on about 400 labeled example questions.

A **large language model (LLM)** is a very large transformer, with billions of numbers inside, trained on huge amounts of text, which can follow instructions and generate text, code and SQL. ChatGPT and Claude are assistants built on LLMs.

## 6. Encoder, decoder and encoder-decoder models

Transformers come in three families. Knowing which family fits which task is a common interview question.

| Family | How it works | Good at | Examples | In your project |
|---|---|---|---|---|
| **Encoder-only** | Reads the whole text at once, in both directions | Understanding: classification, finding names in text | BERT, DistilBERT | DistilBERT intent classifier |
| **Decoder-only** | Writes text one token at a time, left to right | Generation: chat, writing, code | GPT-style models | Not used |
| **Encoder-decoder** | The encoder reads the input; the decoder writes new output | Turning one text into another: translation, summaries, text-to-SQL | T5, BART | T5-based text-to-SQL model |

**DistilBERT** is a smaller, faster version of BERT: about 40% smaller and 60% faster, while keeping most of BERT's accuracy. That makes it a good choice for a classifier that must answer quickly.

> 📌 **Remember:** Encoders understand (classify), decoders generate, and encoder-decoders transform one text into another (question → SQL).

## 7. Hugging Face

**Hugging Face** is a company and a community platform for machine learning. Its main parts:

- **The Hub** (huggingface.co): a huge public library of pre-trained models and datasets, each with a page and a model card.
- **`transformers`**: the Python library to download, run and fine-tune transformer models.
- **`datasets`**: a Python library to load and prepare datasets, for example `load_dataset("csv", data_files="intents.csv")`.

The easiest way to use a model is **`pipeline()`**, which bundles the tokenizer, the model and the post-processing into one call:

```python
from transformers import pipeline

sentiment = pipeline("sentiment-analysis",
                     model="distilbert/distilbert-base-uncased-finetuned-sst-2-english")
print(sentiment("The new store layout makes shopping so easy!"))

zero_shot = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")
result = zero_shot("The milk was sour when I opened it",
                   candidate_labels=["product quality", "price", "delivery"])
print(result["labels"][0], round(result["scores"][0], 2))
```

**Example output (yours may look slightly different):**

```text
[{'label': 'POSITIVE', 'score': 0.9998}]
product quality 0.93
```

The first call downloads a model fine-tuned for positive and negative reviews. The second is **zero-shot classification**: the model sorts text into labels it was never trained on, using only the label names. You will use it for intents in the next lesson.

## 8. A tokenizer in action

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")

print(tokenizer.tokenize("I have a new GPU!"))
encoded = tokenizer("Show total sales by store")
print(tokenizer.convert_ids_to_tokens(encoded["input_ids"]))
print(encoded["attention_mask"])
```

**Example output (yours may look slightly different):**

```text
['i', 'have', 'a', 'new', 'gp', '##u', '!']
['[CLS]', 'show', 'total', 'sales', 'by', 'store', '[SEP]']
[1, 1, 1, 1, 1, 1, 1]
```

Notice three things. The "uncased" tokenizer lowercases everything. The tokenizer adds two special tokens: `[CLS]` at the start (ID 101; a classifier reads its final embedding to decide the class) and `[SEP]` at the end (ID 102). The **attention mask** marks real tokens with 1 and padding with 0; padding is added when short texts are batched with longer ones.

## 9. Model cards, and local vs hosted inference

A **model card** is the documentation page of a model on the Hub. It describes what the model does, the data it was trained on, its intended uses and its limits, how well it scored, and its license. Read it before you use a model: a model trained on movie reviews may do poorly on retail questions.

**Inference** means using a trained model to make predictions. You can run it in two places:

| | Local inference | Hosted inference |
|---|---|---|
| Where the model runs | On your own laptop, server or cluster | On a provider's servers, through an API |
| Data privacy | Data never leaves your systems | Data is sent to the provider |
| Effort | You manage hardware and updates | Little setup |
| Cost | Your own machines | Pay per use |

For company data, such as sales questions, local inference or an approved provider is the safe choice.

## 10. Saving and loading models

After fine-tuning, you save the model and its tokenizer to a folder, and load them later in your application:

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer, pipeline

# After training: save both parts to one folder
model.save_pretrained("models/intent-distilbert")
tokenizer.save_pretrained("models/intent-distilbert")

# Later, in the application: load them again
model = AutoModelForSequenceClassification.from_pretrained("models/intent-distilbert")
tokenizer = AutoTokenizer.from_pretrained("models/intent-distilbert")
classifier = pipeline("text-classification", model=model, tokenizer=tokenizer)
```

The folder holds the model's settings, its learned weights and the tokenizer's vocabulary, so the application does not need internet access to run the model.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Hugging Face, Intent Classification, Text-to-SQL" in your skills, and in your internship: "uses a Hugging Face intent classifier to detect visualization requests, converts natural-language questions into SQL queries on Google BigQuery".

Your agent used both kinds of model from section 6. The intent classifier was an encoder, DistilBERT, fine-tuned on about 400 labeled questions. The SQL generator was an encoder-decoder, a pre-trained T5-based text-to-SQL model, given the question together with the table and column names. When asked why you chose each, use this lesson's table: encoders are fast and accurate for classification, and encoder-decoders are built to turn one text into another. The full story is in [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- NLP is AI for human language; every NLP system first turns text into numbers.
- A tokenizer cuts text into tokens (often subwords) and maps them to IDs.
- Embeddings are vectors that place similar meanings close together; cosine similarity measures closeness.
- Transformers use attention to let each word look at the words that explain it.
- Pre-training learns general language; fine-tuning adapts the model to your task with a small labeled set.
- Encoders classify (DistilBERT), decoders generate (GPT-style), encoder-decoders transform (T5).
- Hugging Face gives the Hub, `transformers`, `datasets` and the one-line `pipeline()`.
- Read the model card first, and save models with `save_pretrained()` to load them later.

## Check yourself

**1. Why do modern tokenizers split rare words into subwords?**

<details>
<summary>Show answer</summary>

So that the model can represent any word, even one it has never seen, by building it from known pieces. It also keeps the vocabulary at a manageable size.

</details>

**2. What does attention help a model do? Give an example.**

<details>
<summary>Show answer</summary>

It lets the model use the other words in a sentence to understand each word. In "Show sales by store and plot them", attention links "them" to "sales".

</details>

**3. Why fine-tune a pre-trained model instead of training a new one from zero?**

<details>
<summary>Show answer</summary>

The pre-trained model already knows the language from huge amounts of text. Fine-tuning needs only a small labeled dataset, such as about 400 questions, and much less time and computing power.

</details>

**4. Which model family would you choose for intent classification, and which for text-to-SQL? Why?**

<details>
<summary>Show answer</summary>

An encoder such as DistilBERT for intent classification, because it is fast and strong at understanding and classifying text. An encoder-decoder such as T5 for text-to-SQL, because the task turns one text (the question) into another (the SQL).

</details>

**5. What is a model card, and why read it before using a model?**

<details>
<summary>Show answer</summary>

It is the model's documentation: what it does, its training data, intended uses, limits, scores and license. It tells you whether the model fits your task and whether you are allowed to use it.

</details>

---
⬅️ Previous: [Machine learning and regression models](02_Machine_Learning_And_Regression_Models.md) · 🏠 [Group home](README.md) · ➡️ Next: [Intent classification](04_Intent_Classification.md)
