# ATS Resume Assistant — Setup & Usage Guide

## 📁 Project Structure

```
your_project/
│
├── ats_analyzer.py       ← Core ATS scoring engine
├── job_recommender.py    ← Real-time job recommendations
├── app.py                ← Streamlit web UI
├── requirements.txt      ← Python dependencies
│
├── (optional) phrasing_model/    ← Your local T5 model
├── (optional) jobrec_model/      ← Your local SentenceTransformer
├── (optional) jobrec_index.jsonl ← Local job corpus index
├── (optional) jobrec_embeddings.npy
└── reports/              ← Auto-created output folder
```

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

For T5 rewriting support:
```bash
pip install torch transformers
```

---

## 🚀 Running the Web App

```bash
streamlit run app.py
```

Open your browser at http://localhost:8501

---

## 🔑 API Keys (for real-time jobs)

### JSearch API (LinkedIn · Indeed · Glassdoor · Naukri aggregator)
1. Go to https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch
2. Sign up for a free account (500 requests/month free)
3. Copy your API key

```bash
# Windows
set JSEARCH_API_KEY=your_key_here

# Mac / Linux
export JSEARCH_API_KEY=your_key_here
```

### Adzuna API (free India / global fallback)
1. Go to https://developer.adzuna.com/
2. Sign up for a free account (1,000 calls/month free)
3. Get your App ID and App Key

```bash
export ADZUNA_APP_ID=your_app_id
export ADZUNA_APP_KEY=your_app_key
```

> **Without API keys:** The app still works with your local job corpus
> (if present) and provides full resume ATS analysis.

---

## 🖥️ CLI Usage

### Resume Analysis
```bash
python ats_analyzer.py \
  --resume path/to/resume.pdf \
  --job "paste job description here or path/to/jd.txt" \
  --out reports/
```

### Job Recommendations
```bash
python job_recommender.py \
  --resume path/to/resume.pdf \
  --query "NLP Engineer Python" \
  --location "Bangalore, India" \
  --top_k 15 \
  --internships
```

---

## 📊 ATS Scoring Formula

The ATS score (0–100) is computed as a weighted sum of:

| Signal                 | Weight | Description |
|------------------------|--------|-------------|
| Cosine Similarity      | 35%    | TF-IDF similarity between resume and JD |
| Skill Coverage         | 25%    | % of JD skills found in resume |
| Keyword Coverage       | 20%    | % of top JD TF-IDF keywords found in resume |
| Section Completeness   | 10%    | Experience, Education, Skills, Projects, etc. |
| Writing Quality        | 10%    | Action verb density + quantified metrics |
| ML Prior (optional)    | +10%   | If `ats_model.joblib` is present |

Score interpretation:
- **70–100**: Strong match — apply with confidence
- **45–69**: Decent match — tailor your resume
- **0–44**: Needs work — significant gaps to address

---

## 🤖 Using Your Own Trained Models

### ATS Scoring Model
Train a regression model on (resume_text → ATS_score) and save:
```python
import joblib
joblib.dump(your_model,    "ats_model.joblib")
joblib.dump(your_vectorizer,"ats_vectorizer.joblib")
```

### T5 Phrase Rewriter
Train a T5 model on (weak_bullet → improved_bullet) pairs and save
the model + tokenizer to `phrasing_model/`. Enable with `--use_t5` flag.

### Local Job Corpus
Build a JSONL file at `jobrec_index.jsonl` where each line has:
```json
{"job_title": "...", "company": "...", "location": "...", "job_posting": "...", "url": "..."}
```
Then build embeddings:
```python
from sentence_transformers import SentenceTransformer
import json, numpy as np

docs = [json.loads(l) for l in open("jobrec_index.jsonl")]
model = SentenceTransformer("all-MiniLM-L6-v2")
texts = [d["job_posting"][:512] for d in docs]
embs  = model.encode(texts, normalize_embeddings=True, batch_size=64)
np.save("jobrec_embeddings.npy", embs)
model.save("jobrec_model")
```

---

## 📝 Environment Variables Summary

| Variable              | Description                          | Default |
|-----------------------|--------------------------------------|---------|
| `JSEARCH_API_KEY`     | RapidAPI JSearch key                 | ""      |
| `ADZUNA_APP_ID`       | Adzuna application ID                | ""      |
| `ADZUNA_APP_KEY`      | Adzuna application key               | ""      |
| `ATS_MODEL_PATH`      | Path to trained ATS joblib model     | `ats_model.joblib` |
| `ATS_VECTORIZER_PATH` | Path to trained vectorizer           | `ats_vectorizer.joblib` |
| `PHRASING_MODEL_DIR`  | Path to T5 phrasing model directory  | `phrasing_model` |
| `SBERT_MODEL`         | SentenceTransformer model name       | `all-MiniLM-L6-v2` |
| `JOBREC_INDEX`        | Local job corpus JSONL path          | `jobrec_index.jsonl` |
| `JOBREC_EMB`          | Local corpus embeddings .npy         | `jobrec_embeddings.npy` |
| `ATS_REPORT_DIR`      | Output directory for reports         | `reports/` |
