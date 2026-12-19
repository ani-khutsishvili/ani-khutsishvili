# Hi, I'm Ani Khutsishvili

2nd-year BSc Computer Science & AI student at **Business and Technology University (BTU)** in Tbilisi, Georgia.

I build practical ML pipelines, grounded RAG applications, and clean FastAPI services—with a focus on reproducible evaluation and straightforward deployment.

---

## Featured Projects

### [study-rag-api](https://github.com/ani-khutsishvili/study-rag-api)
Grounded PDF Q&A Retrieval-Augmented Generation (RAG) API and minimal web UI with inline `[Page X]` citations, prompt-injection defense, and out-of-context refusal.
- **Stack:** Python, `pypdf`, ChromaDB (cosine HNSW, local `all-MiniLM-L6-v2` ONNX embeddings), Gemini (`gemini-3.8-flash` via `google-genai`), FastAPI, Pydantic, HTML/CSS/JS
- **Pipeline:** Page-aware chunking (1,000 chars / 200 overlap), deterministic `upsert()` IDs, top-4 retrieval, transient 5xx retry handling, and `/`, `/health`, `/ask` endpoints
- **Measured evaluation (30 pages, 123 chunks):** 6/8 (75.0%) Hit@4 · 6/8 (75.0%) answers with `[Page X]` citations · 2/2 (100.0%) unanswerable questions refused

### [ml-price-api](https://github.com/ani-khutsishvili/ml-price-api)
Containerized machine learning API for housing price prediction on the California Housing dataset.
- **Stack:** Python, scikit-learn (`Ridge` vs `HistGradientBoostingRegressor`), FastAPI, Pytest, Docker
- **Highlights:** Model comparison workflow, typed API serving, automated tests, and reproducible Docker setup

---

## Skills & Foundations

- **Languages & Web:** Python, HTML/CSS/JS, FastAPI, Pydantic
- **AI / ML & RAG:** scikit-learn, ChromaDB, Gemini API (`google-genai`), `pypdf`, retrieval evaluation (Hit@K, grounding/refusal checks)
- **Engineering & Tooling:** Docker, Pytest, Git/GitHub, Linux (GitHub Codespaces)
- **Math Foundations:** Calculus, Linear Algebra, Probability & Statistics

---

## Currently Exploring

- Improving retrieval quality on technical and math-heavy PDFs (hybrid search, reranking, chunking strategies)
- Full-stack AI engineering and ML/data engineering workflows

---

## Connect

- **GitHub:** [github.com/ani-khutsishvili](https://github.com/ani-khutsishvili)
- **LinkedIn:** [https://www.linkedin.com/in/ani-khutsishvili25](https://www.linkedin.com/in/ani-khutsishvili25)
