# RAG System

This project implements a **Retrieval-Augmented Generation (RAG) system** for answering questions based on a collection of documents. It uses **Sentence Transformers** for embeddings, **FAISS** for vector search, and **TinyLlama** for language model generation.


## Project Structure

Rag_System/
├─ data/                  # Input data
│   ├─ docs.jsonl         # Documents (JSON Lines format)
│   └─ questions.json     # Questions to answer
├─ submissions/           # Generated outputs
│   └─ rag_answers.json   # Answers from RAG system
├─ models/                # Optional folder to store downloaded models
├─ rag_pipeline.py        # Main RAG pipeline script
├─ requirements.txt       # Python dependencies
└─ README.md              # Project documentation



## Dependencies

Install required packages:

```bash
pip install numpy torch sentence-transformers transformers faiss-cpu
```

Python version >= 3.8 recommended.

---

## Data

- **docs.jsonl**: Each line is a JSON object:

## Pipeline Overview

1. **Load documents and questions** from `data/`.
2. **Generate embeddings** for documents using `SentenceTransformer`.
3. **Build FAISS index** for fast similarity search.
4. **Load TinyLlama LLM** for answer generation.
5. **For each question**:
   - Encode question to get query embedding.
   - Retrieve top-k documents from FAISS index.
   - Build a prompt including context and question.
   - Generate a concise answer using TinyLlama.
6. **Save results** to `submissions/rag_answers.json`.


## Usage

1. Place input data in the `data/` folder.
2. Run the pipeline:

```bash
python rag_pipeline.py
```

3. Check results in `submissions/rag_answers.json`.


