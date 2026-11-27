# 🏢 Real Estate Document Intelligence

**An intelligent RAG system for extracting accurate answers from complex real-estate and environmental clearance documents.**

Combines hybrid retrieval, cross-encoder reranking, and streaming LLM generation to turn large PDF documents into searchable knowledge.

<p align="center">
  <a href="https://drive.google.com/file/d/1_CSQqerAGQakDI1dYpmgHvEDOx-PUFk_/view?usp=sharing">🎥 Watch Demo</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-evaluation">Evaluation</a>
</p>

---

## ✨ Features

| Feature | Implementation |
|---|---|
| 📄 Document Parsing | LlamaParse with custom text processing |
| 🔎 Hybrid Retrieval | ChromaDB + BM25 |
| 🎯 Reranking | Cross-Encoder (`ms-marco-MiniLM-L-6-v2`) |
| 🧠 LLM | Llama 3.1 8B via Groq |
| ⚡ Caching | Multi-tier LRU caching |
| 🌊 Generation | Streaming responses |
| 📊 Evaluation | Recall, MRR, nDCG, Top-K accuracy |
| 🚀 Backend | FastAPI |

## 🚨 The Interesting Part: Fixing Broken PDFs

Standard PDF extraction tools can struggle with complex documents, especially those using Identity-H font encoding.

For example, `E-128-Brochure.pdf` contained corrupted text such as:

```text
(cid:48)(cid:68)(cid:72)...
```

This makes conventional text extraction unreliable and produces unusable embeddings.

**My solution:**

1. Detect problematic PDF text extraction.
2. Use LlamaParse to reconstruct document content and structure.
3. Convert Markdown tables into natural-language sentences.
4. Split the cleaned content into structured chunks.
5. Generate embeddings only from the cleaned text.

Run the extraction verification script:

```bash
python check_extraction.py
```

This lets you inspect the actual text passed to the embedding model.

## 🏗️ Architecture

```mermaid
flowchart TD
    A["📄 PDF Documents"] --> B["LlamaParse"]
    B --> C["Custom Text Processing"]
    C --> D["Markdown Table Conversion"]
    D --> E["Header-Aware Chunking"]
    E --> F["Recursive Splitting"]

    F --> G[("ChromaDB")]
    F --> H[("BM25 Index")]

    I["User Query"] --> J{"LRU Cache"}
    J -->|Hit| K["Cached Answer"]
    J -->|Miss| L["Parallel Retrieval"]

    L --> G
    L --> H
    G --> M["Score Fusion"]
    H --> M

    M --> N["Cross-Encoder Reranking"]
    N --> O["Top-K Context"]
    O --> P["Groq LLM"]
    P --> Q["Streaming Answer"]
    Q --> R["Update Cache"]
```

### 🔍 How retrieval works

**1. Hybrid Search**

Two retrieval methods work in parallel:

- Vector Search: Finds semantically relevant chunks using ChromaDB.
- BM25: Finds keyword-based matches, particularly useful for exact names, dimensions, and numerical information.

**2. Score Fusion**

Combines the results from both retrieval methods to produce a unified candidate list.

**3. Cross-Encoder Reranking**

A cross-encoder evaluates the relevance between the query and retrieved chunks, improving the ordering of the final context.

**4. LLM Generation**

The most relevant chunks are passed to Groq's Llama 3.1 8B model for answer generation.

---

## ⚡ Quick Start

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

### 2. Create an environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Configure the LlamaParse API key as well if it is required by your ingestion pipeline.

### 5. Add documents and build indexes

Place your PDF documents in the configured document directory.

```bash
python reindex.py
```

This processes the documents and builds the vector and keyword indexes.

### 6. Start the application

```bash
python main.py
```

Open:

**http://localhost:8000/ui**

---

## 📊 Evaluation & Benchmarking

The system includes dedicated scripts to evaluate both retrieval quality and execution performance.

| Script | Purpose |
|---|---|
| `benchmark_latency.py` | Measures average and P95 latency |
| `evaluation_framework.py` | Evaluates retrieval accuracy |
| `run_queries.py` | Tests custom queries |
| `check_extraction.py` | Verifies extracted document content |

Run the benchmarks:

```bash
python benchmark_latency.py
python evaluation_framework.py
```

### Metrics

**Retrieval quality**
- Top-1 and Top-3 accuracy
- Recall
- Mean Reciprocal Rank (MRR)
- nDCG

**Performance**
- Average query latency
- P95 query latency
- Cache hit performance
- Reranking overhead

Results are saved in:

```text
benchmark_latency.json
evaluation_results.json
```

### Evaluation datasets

The system was tested on three distinct real-estate brochure datasets:

- Max House Brochure
- 222 Rajpur Brochure
- Max Towers Brochure

Detailed verification logs:

- `benchmark_latency.txt` – latency comparisons across caching and reranking configurations.
- `evaluation_fin.json` – ground-truth comparisons and retrieved chunk rankings.

---

## ⚖️ Engineering Challenges & Trade-offs

Rather than hiding the limitations, here are some of the engineering decisions made during development.

<details>
<summary><b>1. Retrieval Accuracy vs Latency</b></summary>

Vector search alone struggled with comparison questions involving different properties.

**Solution:** Introduced cross-encoder reranking.

**Trade-off:** Added approximately 150–250 ms of CPU processing overhead.

**Optimization:** LRU caching bypasses retrieval and reranking for repeated queries.

</details>

<details>
<summary><b>2. Vector Suppression of Specific Information</b></summary>

Specific facts, such as the number of townhouse units, could be buried inside large chunks containing unrelated information.

**Experiment:** Tested page-aware chunking to isolate information by physical page.

**Current approach:** Markdown header splitting followed by recursive chunking with a 1200-character limit.

**Remaining limitation:** Some highly specific numerical information may still rank below broader semantically similar chunks.

</details>

<details>
<summary><b>3. Parent-Child Retrieval and Context Bloat</b></summary>

Parent-child retrieval initially injected over 15,000 characters into the LLM context, increasing generation latency by approximately 300–500 ms.

**Optimization:**
- Capped parent text injection at 1500 characters.
- Optimized BM25 tokenization with custom stopword filtering.

BM25 search time was reduced to approximately 0.8 ms in the tested configuration.

</details>

<details>
<summary><b>4. Advanced Query Routing</b></summary>

Techniques such as semantic query routing and multi-query generation were explored as possible ways to improve recall.

However, additional embedding and LLM calls increased latency.

These remain potential improvements for future iterations.

</details>

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Language | Python 3.11 |
| Backend | FastAPI |
| PDF Parsing | LlamaParse |
| Vector Database | ChromaDB |
| Keyword Retrieval | BM25 |
| Embeddings | all-mpnet-base-v2 |
| Reranking | cross-encoder/ms-marco-MiniLM-L-6-v2 |
| LLM | Llama 3.1 8B Instant via Groq |
| Frontend | HTML, CSS, Vanilla JavaScript |

---

## 🔮 Future Improvements

- [ ] Page-aware and hierarchical chunking.
- [ ] Semantic query routing.
- [ ] Multi-query retrieval.
- [ ] Improved numerical fact retrieval.
- [ ] More comprehensive retrieval evaluation.
- [ ] Asynchronous retrieval and reranking optimizations.

---

## 🧪 Experiment Yourself

Want to test the system with your own questions?

Open `run_queries.py`, modify the query list, and execute:

```bash
python run_queries.py
```

Inspect the extracted content, retrieved chunks, and evaluation logs to understand how the retrieval pipeline behaves.

---

## 👨‍💻 Project Focus

This project explores practical challenges in building production-oriented RAG systems, particularly:

**Document Intelligence · Hybrid Retrieval · Information Extraction · Semantic Search · Reranking · LLM Optimization · Retrieval Evaluation**


