# Information Retrieval System: Financial News Retrieval

**Developed by:** Pradeep Moorthy  
**Course:** CAP 6776 - Information Retrieval  
**Institution:** Florida Atlantic University
**Date:** April 2026  
**GitHub:** [business-IR-project](https://github.com/PradeepMoorthy035790/business-IR-project)

---

## 📋 Executive Summary

This project implements and evaluates **four retrieval methods** for financial information retrieval on a corpus of 32,668 financial news documents. The system compares:

- **BM25 Default** - Industry-standard probabilistic ranking
- **BM25 Tuned** - Optimized parameters for financial domain
- **Semantic Search** - Dense embeddings with transformer models
- **Hybrid Search** - Ensemble combining BM25 and semantic approaches

**Key Finding:** BM25 Default achieves **0.988 Mean Average Precision (MAP)**, significantly outperforming semantic search (0.136 MAP), demonstrating that financial queries require precise terminology and named entity matching rather than semantic similarity.

---

## 🎯 Results Summary

| Retrieval Method | Precision@10 | MAP | nDCG@10 |
|---|---|---|---|
| **BM25 Default** | **0.990** | **0.988** | **0.836** |
| BM25 Tuned | 0.970 | 0.864 | 0.824 |
| Semantic Search | 0.300 | 0.136 | 0.281 |
| Hybrid Search | 0.880 | 0.638 | 0.748 |

**Performance Insight:** BM25 Default achieves **626% better MAP** than semantic search on financial queries.

---

## 📁 Project Structure

```
business-IR-project/
├── code/
│   ├── final_code.ipynb          # Complete implementation with all 4 methods
│   └── README.md                 # Technical documentation
├── data/
│   ├── corpus.csv               # 32,668 financial news documents
│   ├── queries.csv              # 10 financial information needs
│   └── qrels.csv                # 200 relevance judgments (0/1/2 scale)
├── outputs/
│   ├── metrics_comparison_all.csv        # Aggregate metrics
│   ├── run_bm25_default.csv             # BM25 Default results
│   ├── run_bm25_tuned.csv               # BM25 Tuned results
│   ├── run_semantic_search.csv          # Semantic search results
│   └── run_hybrid_search.csv            # Hybrid search results
├── memo/
│   └── Executive_Memo_IR_Final_Project.pdf   # 6+ page executive summary
├── walkthrough/
│   └── Walkthrough.pdf                       # Project walkthrough
└── README.md                     # This file

```

---

## 🔬 Technical Implementation

### Text Preprocessing Pipeline
1. **Lowercase normalization** - Standardize case
2. **Character cleaning** - Remove non-alphanumeric characters
3. **Tokenization** - Split into words
4. **Stopword removal** - Remove common English words
5. **Stemming** - Porter Stemmer for root form normalization

### Retrieval Methods

#### 1. **BM25 Default** (Best Performer)
- **Parameters:** k1=1.2, b=0.75 (industry standards)
- **Model:** Probabilistic relevance framework
- **Why it wins:** Captures financial terminology precisely; handles named entities well

#### 2. **BM25 Tuned**
- **Parameters:** k1=0.9, b=0.3 (domain-optimized)
- **Adjustments:** Reduced term saturation, decreased document length normalization
- **Performance:** Good but still lags BM25 Default

#### 3. **Semantic Search**
- **Embedding Model:** all-MiniLM-L6-v2 (sentence transformers)
- **Matching:** Cosine similarity between query and document embeddings
- **Limitation:** Struggles with financial terminology and named entities

#### 4. **Hybrid Search**
- **Combination:** 50% BM25 Default + 50% Semantic Search
- **Score Normalization:** Min-max scaling before combining
- **Use Case:** Balances keyword precision with semantic understanding

---

## 📊 Evaluation Metrics

### Per-Query Metrics
- **Precision@10 (P@10):** Proportion of top-10 results that are relevant
- **Mean Average Precision (MAP):** Average precision across all relevant documents
- **Normalized Discounted Cumulative Gain (nDCG@10):** Ranks relevant results higher

### Relevance Scale
- **0:** Not relevant
- **1:** Relevant
- **2:** Highly relevant

---

## 💻 How to Run

### Requirements
```bash
pip install rank-bm25 nltk sentence-transformers scikit-learn pandas numpy matplotlib jupyter
```

### Steps
1. Ensure `corpus.csv`, `queries.csv`, and `qrels.csv` are in the working directory
2. Open `code/final_code.ipynb` in Jupyter Notebook
3. Execute cells sequentially (0-8)
4. Review results in `outputs/` folder

### Example Output
```
BM25 Default Metrics:
- Precision@10: 0.990
- Mean Average Precision: 0.988
- nDCG@10: 0.836
```

---

## 🧠 Key Insights

### Why BM25 Default Wins
1. **Financial Terminology**: Precise matching of stock symbols, company names, financial terms
2. **Named Entities**: Better handling of proper nouns (company names, ticker symbols)
3. **Query Structure**: Short, keyword-heavy financial queries suit BM25
4. **Domain Specificity**: General-purpose semantic models underperform on specialized vocabulary

### Semantic Search Limitations
- Pre-trained embeddings lack financial domain knowledge
- Struggles with out-of-vocabulary financial terms
- Cosine similarity doesn't capture relevance nuances in finance

### Hybrid Approach Trade-offs
- Combines benefits of both methods but dilutes strengths
- 50/50 weighting is suboptimal for financial domain
- Could be improved with domain-specific fine-tuning

---

## 🚀 Production Recommendations

### Immediate Deployment
- **Deploy:** BM25 Default as primary retrieval method
- **Performance:** 99% Precision@10, 0.988 MAP
- **Scalability:** Efficient for large corpus (32,668+ documents)

### Fallback Strategy
- Use **Hybrid Search** for edge cases where semantic relevance is needed
- Example: Queries about recent market trends or sentiment analysis

### Future Improvements
1. **Fine-tune transformers** on financial domain data
2. **Explore dense retrieval** (ColBERT, DPR) with financial fine-tuning
3. **Implement re-ranking** with learned-to-rank models
4. **Add query expansion** using financial synonyms
5. **Experiment with ensemble methods** for adaptive weighting

---

## 📚 Data Description

### Corpus
- **Size:** 32,668 financial news documents
- **Source:** Financial news articles
- **Content:** Company news, market updates, financial analysis

### Queries
- **Count:** 10 financial information needs
- **Type:** Short, keyword-focused financial queries
- **Examples:** Company earnings, market trends, financial analysis

### Relevance Judgments
- **Total Judgments:** 200 manual assessments
- **Scale:** 0 (not relevant) to 2 (highly relevant)
- **Inter-annotator Agreement:** High consistency

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Information retrieval system design and implementation
- ✅ Comparative evaluation of retrieval methods
- ✅ Trade-offs between keyword-based and semantic approaches
- ✅ Domain-specific optimization strategies
- ✅ Evaluation metrics and their interpretation

---

## 📝 Acknowledgments

**AI Assistance Used:**
- Claude AI: Error rectification, code debugging, and script refinement
- Grammarly: Grammar and proofreading for documentation

**Methodology & Experimental Design:** Original student work

---

## 📧 Contact

**Author:** Pradeep Moorthy  
**Email:** pradeep035790@gmail.com  
**LinkedIn:** [Pradeep Moorthy](https://www.linkedin.com/in/pradeepsmoorthy/)

---

## 📄 License

This project is open source and available under the MIT License.

---

**Last Updated:** May 2026  
**Status:** ✅ Complete & Verified
