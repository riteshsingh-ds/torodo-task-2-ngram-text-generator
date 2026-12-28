# Task 2: N-Gram Text Generator and Evaluation

A Python-based text generation project that explores how a simple N-Gram language model learns word patterns and generates public-address announcements for Jalrekha River Ferries.

## 📌 Project Overview

Can a computer generate announcements that sound realistic but contain incorrect information?

This project explores that question using a **Bigram (N-Gram) Language Model**.

The model learns which words commonly follow other words in the training dataset. It then uses those patterns to generate new ferry announcements.

The generated sentences are evaluated to understand their readability, repetition, and limitations.

## 🎯 Objectives

- Understand how an N-Gram language model works.
- Load and explore a real text dataset.
- Count word frequencies and consecutive word pairs.
- Generate 10 new announcements using a Bigram model.
- Evaluate generated sentences manually.
- Identify copied text and understand why generated content can be misleading.

## 🛠️ Technologies Used

- Python 3
- Google Colab / Jupyter Notebook
- Collections (`Counter`, `defaultdict`)
- Regular Expressions (`re`)
- Random sampling

No external API or paid service is required.
│  

## ⚙️ How It Works

### 1. Understand the Dataset
Read the original ferry announcement dataset and inspect sample lines.

### 2. Load and Explore Data
Count the total announcement lines, unique words, and word tokens.

### 3. Count Word Pairs
Identify which words frequently follow other words using bigram frequency counts.

### 4. Generate Announcements
Start with a selected word and repeatedly choose the next word based on learned frequencies.

### 5. Evaluate Generated Text
Review 10 generated announcements and classify them as:

- Makes sense
- Almost
- Nonsense

Also check whether any generated announcement exactly matches a training example.

### 6. Understand the Limitations
Explain why a language model can generate realistic-sounding but factually incorrect announcements.

## 🧠 What I Learned

A simple N-Gram model can learn patterns and relationships between nearby words. It can generate sentences that resemble the training examples, but it does not understand their actual meaning.

For example, it might generate a convincing ferry departure announcement with an incorrect departure time.

The model does not have access to live ferry schedules, weather updates, or operational information. This demonstrates why generated text must be checked against reliable sources before being used in real-world situations.

## 🚀 How to Run

1. Clone or download this repository.
2. Open the notebook inside the `notebooks` folder using Google Colab or Jupyter Notebook.
3. Make sure the `data` folder is available.
4. Run all notebook cells in order.
5. Review the generated announcements and complete your evaluations.

## 📚 Project Context

This project was developed as part of the Torodo Generative AI internship task.

**Task:** Task 2 – N-Gram Text Generator and Evaluation

**Domain:** Natural Language Processing (NLP)

**Focus:** Text generation, frequency analysis, and model evaluation.

---

**Learning by building. Understanding AI beyond generated answers.**
