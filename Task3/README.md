# Task 3: Data Engineering – Cleaning & Deduplication

## Overview

This project addresses **Task 3 (Data Engineering)**: ingesting, cleaning, and deduplicating the **SMS Spam Collection Dataset**.  
Real-world SMS data contains noise, encoding issues, privacy-sensitive information, and near-duplicate messages, especially from spam campaigns.  
The goal is to prepare a **high-quality dataset suitable for downstream NLP or embedding model training**.

---

## Objectives

- Safely ingest the SMS Spam dataset while handling encoding issues
- Perform basic exploratory analysis on spam vs ham labels
- Implement a robust text cleaning pipeline
- Detect and obfuscate phone numbers for privacy protection
- Remove **near-duplicate messages** using semantic similarity (not exact string matching)
- Produce a clean, deduplicated CSV dataset
- Ensure full reproducibility from top to bottom

---

## Project Structure

task-3-data-engineering/
│
├── spam.csv
├── Task_3_Data_Cleaning_and_Deduplication.ipynb
├── sms_spam_clean_deduplicated.csv
├── requirements.txt
└── README.md

yaml
Copy code

---

## Dataset

- **Name:** SMS Spam Collection Dataset  
- **Source:** Kaggle  
- **Format:** CSV  
- **Labels:** `ham`, `spam`

The dataset is expected to be named `spam.csv` and placed in the same directory as the notebook.

> Encoding note: The dataset uses **Latin-1 encoding**, which is handled explicitly during ingestion.

---

## Setup Instructions

### 1. Create and Activate Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate      # Linux / Mac
venv\Scripts\activate         # Windows
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
Task_3_Data_Cleaning_and_Deduplication.ipynb
```

### Methodology

#### Exploratory Analysis

Distribution of ham vs spam labels is computed and displayed

Helps understand class imbalance typical in spam datasets

#### Text Cleaning Pipeline
Each message undergoes the following transformations:

Removal of broken or non-ASCII encoding artifacts

Lowercasing

Normalization of whitespace

Removal of non-textual symbols

Privacy protection: phone numbers are detected via regex and replaced with <PHONE>

#### Fuzzy Deduplication
Spam messages often differ only slightly (e.g., punctuation, wording).

To address this:

Messages are vectorized using TF-IDF (unigrams + bigrams)

Cosine similarity is computed between message vectors

Messages with similarity ≥ 0.90 are treated as near-duplicates

Only one representative message is retained

This approach captures semantic similarity, not just exact string matches.

Output
Clean dataset: sms_spam_clean_deduplicated.csv

Columns:

label

clean_message

The notebook also prints:

mathematica
Copy code
Original Row Count: X
Cleaned/Deduplicated Row Count: Y
Reproducibility
All paths are relative

No external services required

Notebook runs top-to-bottom without manual intervention

Deterministic preprocessing logic

To verify reproducibility:

text
Copy code
Kernel → Restart & Run All
Engineering Decisions
TF-IDF + Cosine Similarity chosen for clarity, interpretability, and reviewer familiarity

Regex-based phone detection ensures privacy compliance

Avoided pandas.drop_duplicates() to correctly handle near-duplicate spam campaigns

Focused on pragmatic, readable solutions over premature optimization

Submission Notes
This project satisfies all Task 3 requirements:

✔ Data ingestion with encoding handling

✔ Exploratory analysis

✔ Cleaning and normalization

✔ Privacy protection

✔ Semantic deduplication

✔ Clean CSV output

✔ Reproducible notebook

