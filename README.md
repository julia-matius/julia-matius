## Hi. Welcome to Julia's GitHub.

* I'm interested in Data-Driven Investing and ML Applications to the Alternative Asset Space.

## Skills:

**Programming:**
Python, SQL, Java, C

**Data Science & Machine Learning:**
pandas, NumPy, scikit-learn, PyTorch, TensorFlow

**Statistical & ML Methods:**
Regression (linear, logistic, Ridge/Lasso), tree-based models (random forest, gradient boosting), PCA, clustering, time-series modeling, NLP, transformer models

**Tools & Platforms:**
Git, Docker, Google Cloud Platform, VS Code, PyCharm

## Projects

### Context-Informed Earnings Surprise & Alpha Research

**Status:** In development

An event-driven NLP research pipeline testing whether information in earnings calls and SEC filings predicts post-earnings equity returns, with an emphasis on distinguishing changes in management tone from genuinely unexpected information.

- **Annotation:** Combines FinBERT sentiment classification, Sentence-BERT semantic embeddings, and open-source LLMs to generate structured annotations of management commentary, including sentiment, uncertainty, forward-looking statements, business topics, disclosure specificity, and changes in risk and growth narratives.
- **Aggregation:** Applies hierarchical text-analysis methods to aggregate sentence-level annotations into call-level and firm-level communication signals, measuring shifts in topic emphasis, framing, and management tone across reporting periods and relative to industry peers.
- **Retrieval:** Uses retrieval-augmented workflows built on LangChain, FAISS, and Hugging Face Transformers to contextualize earnings-call statements against prior company disclosures, peer earnings calls, SEC filings, and other public information, identifying novel claims, repeated talking points, and inconsistencies with historical guidance.
- **Contextual surprise features:** Compares current management commentary with each company's historical communication baseline and available pre-announcement expectations, separating incremental information from anticipated or previously disclosed narratives.
- **Evaluation:** Assesses incremental predictive power using CRSP equity returns, market-adjusted cumulative abnormal returns over 1–10 day horizons, Fama–MacBeth cross-sectional regressions, and walk-forward out-of-sample testing against baseline sentiment and conventional earnings-surprise signals.

**Tech stack:** `Python` `Hugging Face Transformers` `FinBERT` `Sentence-BERT` `LangChain` `FAISS` `PyTorch` `CRSP`
