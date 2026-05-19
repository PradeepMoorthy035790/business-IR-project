# Information Retrieval System: Final Project

**Course:** CAP 6776 - Information Retrieval  
**Institution:** University of Florida  
**Semester:** Spring 2026  
**Due Date:** April 23, 2026  

---

## 1. Executive Summary

This project implements and compares four retrieval methods on a financial news corpus: BM25 Default, BM25 Tuned, Semantic Search, and Hybrid Search. Evaluation on 10 queries with 200 relevance judgments shows **BM25 Default outperforms others significantly** (0.988 MAP vs 0.136 for semantic search). The system demonstrates that domain-specific keyword-based ranking is superior for financial information retrieval.

---

## 2. Project Deliverables

| Part | File | Description |
|------|------|-------------|
| A (40%) | Executive_Memo_IR_Final_Project.docx | 6+ page double-spaced memo for C-level audience |
| B (40%) | HW3_Enhanced_Final_Project.ipynb | Working IR system in Jupyter with all 4 methods |
| C (10%) | metrics_comparison_all.csv | Evaluation metrics table (P@10, MAP, nDCG@10) |
| D (10%) | README.md | Project documentation |

---

## 3. System Requirements

```
Python 3.x, pandas, numpy, nltk, rank-bm25, scikit-learn, sentence-transformers
```

Install: `pip install -q rank-bm25 nltk sentence-transformers scikit-learn pandas numpy matplotlib`

---

## 4. Corpus and Evaluation

- **Corpus:** 32,668 financial news documents
- **Queries:** 10 financial information needs
- **Relevance Judgments:** 200 manually-graded assessments (0=not relevant, 1=relevant, 2=highly relevant)
- **Metrics:** Precision@10, Mean Average Precision (MAP), nDCG@10

---

## 5. Retrieval Methods

| Method | Parameters | Description |
|--------|-----------|-------------|
| BM25 Default | k1=1.2, b=0.75 | Industry-standard probabilistic ranking |
| BM25 Tuned | k1=0.9, b=0.3 | Optimized parameters for domain |
| Semantic Search | all-MiniLM-L6-v2 | Transformer embeddings with cosine similarity |
| Hybrid Search | 0.5×BM25 + 0.5×Semantic | Ensemble combining both approaches |

---

## 6. Results

| Method | Precision@10 | MAP | nDCG@10 |
|--------|-------------|-----|---------|
| BM25 Default | **0.990** | **0.988** | **0.836** |
| BM25 Tuned | 0.970 | 0.864 | 0.824 |
| Semantic Search | 0.300 | 0.136 | 0.281 |
| Hybrid Search | 0.880 | 0.638 | 0.748 |

**Key Finding:** BM25 Default achieves 626% better MAP than semantic search, indicating that financial queries require precise terminology and named entities rather than semantic similarity.

---

## 7. System Architecture

**Text Preprocessing Pipeline:**
1. Lowercase normalization
2. Remove non-alphanumeric characters
3. Tokenize and remove stopwords
4. Apply Porter Stemmer

**Ranking Components:**
- BM25: Probabilistic relevance model with TF-IDF weighting
- Semantic: Dense vector embeddings with cosine similarity
- Hybrid: Normalized score combination (0.5/0.5 weights)
- Evaluation: Per-query P@10, MAP, nDCG@10 computation

---

## 8. Usage Instructions

**To Run:**
1. Ensure corpus.csv, queries.csv, qrels.csv are in working directory
2. Open HW3_Enhanced_Final_Project.ipynb in Jupyter
3. Execute cells sequentially from 0 to 8
4. Review metrics_comparison_all.csv for results

**To Reproduce:**
All experimental results are in the notebook. Console output shows per-query and aggregate metrics for each method.

---

## 9. Production Recommendations

**Deploy:** BM25 Default as primary method (99% P@10, 0.988 MAP)  
**Fallback:** Hybrid Search for semantic coverage on edge cases  
**Future:** Fine-tune transformers on financial domain; explore dense retrieval

---

## 10. Acknowledgments

**AI Usage:** Artificial intelligence tools were used in this project to:
- **Error Rectification:** Claude AI was used to identify and fix errors in the Python script while building and refining the retrieval models based on the Canvas-provided template
- **Code Development:** AI assisted in developing and debugging the IR system implementation
- **Grammar and Proofreading:** Grammarly.ai was used to check and improve grammar in the executive memo and documentation

These tools enhanced development efficiency and document quality while the core methodology and experimental design remain the student's original work.

---

## 11. Project Completion Status

- [x] Executive Memorandum (docx)
- [x] Working IR System (Jupyter notebook)
- [x] Evaluation Results (CSV)
- [x] Project Documentation (README)

**Status:** READY FOR SUBMISSION

---

**End of Documentation**
