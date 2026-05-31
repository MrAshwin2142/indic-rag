# Related Work

Notes on existing systems and papers relevant to this project.

---

## IndicRAGSuite

**Paper:** [researchgate.net/publication/392370863](https://www.researchgate.net/publication/392370863)

**What it does:**
Large-scale benchmark and dataset suite for evaluating RAG systems across Indian languages. Covers multiple Indic languages with question-answer pairs and document corpora.

**Strengths:**
- Comprehensive benchmark across many Indian languages
- Enables systematic evaluation of retrieval and generation quality
- Large-scale — provides enough data for fine-tuning

**Limitations:**
- Benchmark-focused — queries are clean and well-formed
- Does not specifically address code-mixed or transliterated queries
- Real-world noisy inputs are underrepresented

**Relevance to this work:** Primary evaluation benchmark. Will be used alongside a custom code-mixed query set to measure improvement on noisy real-world inputs.

---

## XRAG: Cross-lingual Retrieval-Augmented Generation

**Paper:** [researchgate.net/publication/391776210](https://www.researchgate.net/publication/391776210)

**What it does:**
A cross-lingual RAG framework where queries and documents may be in different languages. Focuses on cross-lingual retrieval using multilingual dense retrievers.

**Strengths:**
- Explicitly addresses cross-lingual query-document mismatch
- Evaluates on multiple language pairs
- Demonstrates that cross-lingual retrieval is feasible with proper embeddings

**Limitations:**
- Tested on clean, single-language queries — not code-mixed
- Limited evaluation on Indian languages specifically
- Transliteration not addressed

**Relevance to this work:** Core related work for cross-lingual retrieval design. The retrieval module here builds on XRAG-style approaches with additional code-mix and transliteration handling.

---

## ACL 2025: Multilingual RAG

**Paper:** [aclanthology.org/2025.findings-acl.219](https://aclanthology.org/2025.findings-acl.219/)

**What it does:**
Multilingual RAG work from ACL 2025 focusing on retrieval and generation quality across languages.

**Strengths:**
- Recent (2025) — reflects state of the art
- Strong retrieval methodology

**Limitations:**
- *Notes to be added after full read.*

**Relevance to this work:** Benchmark methodology and retrieval design reference.

---

## EMNLP 2025: Findings

**Paper:** [aclanthology.org/2025.findings-emnlp.849](https://aclanthology.org/2025.findings-emnlp.849/)

**What it does:**
*Notes to be added after full read.*

**Relevance to this work:** *TBD.*

---

## arxiv 2505.10089

**Paper:** [arxiv.org/pdf/2505.10089](https://arxiv.org/pdf/2505.10089)

**Notes:** *To be read and summarized.*

---

## arxiv 2504.03616

**Paper:** [arxiv.org/pdf/2504.03616](https://arxiv.org/pdf/2504.03616)

**Notes:** *To be read and summarized.*

---

## arxiv 2410.01171

**Paper:** [arxiv.org/pdf/2410.01171](https://arxiv.org/pdf/2410.01171)

**Notes:** *To be read and summarized.*

---

## Gaps Summary

| Gap | This Work's Response |
|---|---|
| Code-mixed queries not addressed | Code-mix aware encoder + query normalization |
| Transliteration robustness weak | Dedicated transliteration detection and normalization |
| Benchmark-focused, not noisy inputs | Custom real-world code-mixed evaluation set |
| Cross-lingual retrieval failures | Cross-lingual embedding + reranking pipeline |
| Indian language response generation | Multilingual generator fine-tuned on Indic data |

---

## Papers To Read Next

- [ ] MuRIL: Multilingual Representations for Indian Languages (Google)
- [ ] LaBSE: Language-Agnostic BERT Sentence Embeddings
- [ ] IndicBERT and AI4Bharat model papers
- [ ] DPR (Dense Passage Retrieval) original paper
- [ ] Axomukha / Aksharamukha transliteration system docs
- [ ] Code-mixing survey papers (Sitaram et al.)
