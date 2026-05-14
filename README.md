# Assessment-_Report_14_May_2025

# Context-Aware Retrieval Engine (Semantic RAG)

### 🎯 Project Objective

The objective of this project is to design and implement a localized **Retrieval-Augmented Generation (RAG)** pipeline that demonstrates senior-level proficiency in semantic search and vector database management. The engine evaluates the effectiveness of **Query Expansion** in bridging the "vocabulary gap" between user queries and technical documentation.

---

### 🏗️ Architecture & Technical Stack

The system is built with a modular, production-ready architecture designed for seamless migration to Google Cloud Platform:

* **Embedding Engine:** Utilizes `sentence-transformers` (all-MiniLM-L6-v2) to simulate the high-dimensional output of Vertex AI's *textembedding-gecko*.


* **Vector Database:** Powered by **FAISS** (Facebook AI Similarity Search) using an `IndexFlatIP` configuration for high-speed retrieval.


* **Orchestration:** A Python-based orchestrator that manages data ingestion, embedding generation, and the dual-retrieval strategy logic.


* **Mocking Layer:** Fully mocked Vertex AI SDK (`TextEmbeddingModel` and `GenerativeModel`) to satisfy production simulation requirements.



---

### 📊 Benchmarking: Strategy A vs. Strategy B

A critical component of this engine is the comparison of two retrieval methodologies:

1. **Strategy A (Raw Vector Search):** Traditional similarity search based directly on the user's input embedding.


2. **Strategy B (AI-Enhanced Retrieval):** Uses a (mocked) LLM to rewrite and expand the user query with technical synonyms (e.g., mapping "peak load" to "auto-scaling" and "HPA") before searching.



**The Verdict:** While Strategy A is effective for keyword-aligned queries, **Strategy B** provides superior architectural intent capture, ensuring the most relevant technical chunks are retrieved even when terminology differs.

---

### 💡 Design Decisions

* **Similarity Metric:** I chose **Cosine Similarity** (via $L_2$ normalized Inner Product). Unlike Euclidean distance, Cosine Similarity focuses on the semantic *angle* (intent) rather than vector magnitude (text length), making it ideal for technical RAG.


* **Production Migration:** This project is architected for an easy transition to **Vertex AI Vector Search (Matching Engine)** for managed, serverless, and billion-scale production deployments.



---

### 📂 Repository Contents

* `engine/`: Core logic for Embeddings, Storage, and Retrieval Orchestration.


* `tests/`: Pytest suite verifying the pipeline and GCP SDK mocks.


* `retrieval_benchmark.md`: Detailed performance report comparing both strategies.


* `senior_genai_assessment_report.pdf`: Formal PDF version of the final benchmark findings.



---

**Author:** Anoop Mishra | NIT Jaipur |
