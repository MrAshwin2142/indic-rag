# Research Overview

## Problem Statement

Existing Retrieval-Augmented Generation (RAG) systems perform well in English but struggle significantly with:

- **Low-resource Indian languages** — limited training data, limited embedding coverage
- **Code-mixed queries** — users mixing Hindi, English, and regional languages in one sentence
- **Transliterated inputs** — Indian language words written in Roman script (e.g., "kaise ho" instead of "कैसे हो")

### Real-World Examples

**Kannada farmer query:**
> ಈ ಬೆಳೆಗೆ ಯಾವ ರಸಗೊಬ್ಬರ ಉಪಯೋಗಿಸಬೇಕು?

The relevant answer exists in an English government document. Current systems fail to:
1. Understand the Kannada query semantically
2. Retrieve the correct English document
3. Generate a faithful response back in Kannada

**Code-mixed query:**
> "Meri crop ke liye konsa fertilizer use karoon?"

This mixes Hindi (Devanagari concepts in Roman script) with English — a common pattern for 500M+ Hindi-English bilingual speakers in India.

---

## Proposed Approach

### Pipeline Components

#### 1. Query Normalization Layer
- Detect script type (Devanagari, Roman transliteration, code-mix, pure English)
- Normalize transliterated text back to native script where possible
- Identify language(s) present in the query

#### 2. Code-Mix Aware Encoder
- Fine-tune a multilingual model (MuRIL / LaBSE) on code-mixed Indian data
- Encode query into a language-agnostic embedding space
- Handle mixed-script inputs without losing semantic meaning

#### 3. Cross-Lingual Vector Retrieval
- Index documents in a multilingual vector database (FAISS / Qdrant)
- Retrieve across language and script boundaries
- Return top-K candidates regardless of document language

#### 4. Language-Aware Reranker
- Score retrieved candidates for relevance to the original query
- Account for language mismatch between query and document
- Return a ranked list of the most relevant documents

#### 5. Multilingual Generator
- Use an instruction-tuned multilingual LLM (e.g., IndicBART, Llama with Indic fine-tuning)
- Generate response in the same language/style as the original query
- Faithful to retrieved context, not hallucinated

---

## Target Languages *(planned)*

Hindi, Kannada, Tamil, Telugu, Bengali, Marathi — with code-mix variants of each with English.

---

## Evaluation Plan *(planned)*

- **Datasets:** IndicRAGSuite, custom code-mixed query set (synthetic + collected)
- **Retrieval metrics:** MRR@10, NDCG@10, Recall@K
- **Generation metrics:** BERTScore (multilingual), faithfulness score, language accuracy
- **Baselines:** Standard English RAG, mDPR, multilingual DPR without code-mix handling

---

## Open Questions

- What is the best strategy for encoding transliterated text — normalize first or encode directly?
- Can a single shared embedding space handle all Indian scripts + Roman transliterations?
- How much code-mixed fine-tuning data is needed for reasonable transfer?
- How do we evaluate faithfulness in the output language without native annotators?
