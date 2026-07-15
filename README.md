# Earnings-Call Summarization with a Local LLM

> ⚠️ **Portfolio showcase — illustrative, not a benchmark.** The headline BERTScore
> figure comes from a **single transcript (n=1)**, and the "LexRank baseline" column
> is actually the local LLM run on lexrank-*preprocessed* input — not a pure
> extractive baseline — so it isn't the comparison it appears to be. Read this as a
> local-LLM/LangChain/Chroma pipeline demo, not a validated result. (The class-based
> `Summarizer` entry point is currently broken; use the module's `__main__`.)

An end-to-end pipeline that pulls company **earnings-call transcripts**, summarizes them with a **local LLM** (no API costs, data stays on-box), stores the summaries in a vector database, and **quantitatively evaluates** the summaries against an extractive baseline.

> **Illustrative result (n=1):** on a single transcript, the local LLM
> (`gpt4all-falcon-q4_0`) on raw input scored BERTScore F1 **0.462** vs. **0.437** for
> the same LLM on lexrank-preprocessed input. This is a pipeline sanity-check on one
> example, **not** a benchmark of local-LLM-vs-extractive summarization — see the note
> above.

---

## Architecture

```
  Transcript source ──▶ MongoDB ──▶ LangChain summarizer ──▶ ChromaDB ──▶ Evaluation
   (global exchanges)   (raw text &   (local GPT4All,        (vector      (BERTScore vs
                         metrics)      map-reduce chains)      store)       LexRank)
```

Four cleanly separated layers, each its own package:

| Layer | Path | What it does |
|---|---|---|
| **Ingestion / storage** | `finance/mongo/` | Extract, insert, and update transcripts + financial metrics in MongoDB across 11 exchanges (NASDAQ, NYSE, LSE, JPX, HKSE, NSE, ASX, TSX, EURONEXT, XETRA, PNK) |
| **Summarization** | `finance/llm/` | Local **GPT4All** model orchestrated with **LangChain** map-reduce / stuff document chains to summarize long transcripts |
| **Vector store** | `finance/chroma/` | Index summaries + descriptions in **ChromaDB** for retrieval |
| **Evaluation** | `finance/llm/evaluation.py` | Score generated summaries with **BERTScore** against a LexRank baseline |

## Evaluation — BERTScore

|           | LexRank (baseline) | gpt4all-falcon-q4_0 (local LLM) |
|:----------|-------------------:|--------------------------------:|
| Precision |             0.3856 |                      **0.4213** |
| Recall    |             0.5034 |                      **0.5115** |
| F1        |             0.4367 |                      **0.4621** |

The local LLM wins on all three metrics — a clean demonstration that a small, quantized, self-hosted model is a viable (and free) alternative to cloud APIs for domain summarization.

## Stack

**LangChain** · **GPT4All** (local, quantized GGUF) · **MongoDB** + **mongo-express** · **ChromaDB** · **BERTScore** · Docker Compose.

## Running it

The whole datastore layer comes up with one command:

```bash
docker-compose up -d          # MongoDB (:27018) + mongo-express UI (:8082) + ChromaDB (:8083)
pip install -r requirements.txt
```

Then set `MONGO_CONNECTION_STRING` in your environment and place the GGUF model under `llm_models/`. Core entry points:

```python
from finance.mongo.extraction import query_mongodb      # pull transcripts
from finance.llm.summarization import Summarizer         # local-LLM summaries
# evaluation + Chroma insertion in finance/llm and finance/chroma
```

Exploratory notebooks (clustering, LexRank, RAG principles, price analysis) live under `notebooks/`.

## Repo structure

```
finance/
├── mongo/        # transcript & metrics ingestion (extraction, insertion, update)
├── llm/          # local-LLM summarization, preprocessing, evaluation
├── chroma/       # vector-store insertion & descriptions
└── params.py     # exchanges, Mongo client, config
docker-compose.yml
notebooks/         # EDA, clustering, RAG experiments
```

---

<sub>Original pipeline (2023–24) written by me; documentation and repo cleanup done with the help of [Claude Code](https://claude.com/claude-code).</sub>
