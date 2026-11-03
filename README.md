# finance: earnings-call summaries with a local LLM (2023-2024, frozen)

> **Frozen in time.** Code written by hand between December 2023 and September 2024 and not touched since.
> No coding agent was involved; the commit history carries no agent trailers. In November 2026 this note and
> a LICENSE file were added so the repo could be made public. Nothing else changed, including the pinned
> 2023-era dependencies, which may no longer install cleanly.

**What it was.** My first project with a language model. Earnings-call transcripts and financial ratios come
from the Financial Modeling Prep API into MongoDB. Transcripts are chunked, embedded with MiniLM-L6 and stored
in ChromaDB. A local GPT4All Falcon model (q4_0 GGUF, no GPU) summarises each transcript through a LangChain
map-reduce chain into challenges and positives. The summaries are scored with BERTScore against a LexRank
extractive baseline on the same transcripts.

**What came out.** The local model beat LexRank by a small margin on one setup: F1 0.46 against 0.44 (table
below). That is one run on one model, not a benchmark, and there is no held-out set.

**What it is not.** No tests, no evaluation beyond that table, one model, one prompt. Running it needs an FMP
API key in `API_KEY`, a Mongo connection string in `MONGO_CONNECTION_STRING`, the services in
`docker-compose.yml`, and the GGUF model file under `llm_models/`.

**Why it is public.** It dates the start of my LLM work and shows what the code looked like before any agent
wrote a line of it. The work that followed is on the profile: [github.com/Michiel-DK](https://github.com/Michiel-DK).

---

# Earnings-Call Summarization with a Local LLM

> ⚠️ **Portfolio showcase, illustrative not a benchmark.** The headline BERTScore figure comes from a single transcript (n=1), and the "LexRank baseline" column is actually the local LLM run on lexrank-preprocessed input, not a pure extractive baseline, so it isn't the comparison it appears to be. Read this as a local-LLM/LangChain/Chroma pipeline demo, not a validated result.

An end-to-end pipeline that pulls company earnings-call transcripts, summarizes them with a local LLM (no API costs, data stays on-box), writes the summary to disk, and quantitatively evaluates the summaries against an extractive baseline.

> **Illustrative result (n=1):** on a single transcript, the local LLM (`gpt4all-falcon-q4_0`) on raw input scored BERTScore F1 0.462 vs. 0.437 for the same LLM on lexrank-preprocessed input. This is a pipeline sanity-check on one example, not a benchmark of local-LLM-vs-extractive summarization. See the note above.

---

## Architecture

```
  Transcript source ──▶ ChromaDB ──────▶ LangChain summarizer ──▶ summary .txt ──▶ Evaluation
   (NASDAQ/NYSE/PNK)    (transcripts,     (local GPT4All,          (on disk)        (BERTScore vs
                         vector store)     map-reduce chains)                        LexRank)

  MongoDB holds tabular financials (key metrics, ratios, prices, profiles), separate
  from the transcript-summarization flow above.
```

Four cleanly separated layers, each its own package:

| Layer | Path | What it does |
|---|---|---|
| Ingestion / storage | `finance/mongo/` | Extract, insert, and update tabular financials (key metrics, ratios, prices, company profiles) in MongoDB. `EXCHANGE_LS` lists 11 exchanges (NASDAQ, NYSE, LSE, JPX, HKSE, NSE, ASX, TSX, EURONEXT, XETRA, PNK), but runs use NASDAQ/NYSE/PNK |
| Summarization | `finance/llm/` | Local GPT4All model orchestrated with LangChain map-reduce / stuff document chains to condense long transcripts pulled from ChromaDB |
| Vector store | `finance/chroma/` | Index transcripts and company descriptions in ChromaDB; transcripts are the summarizer's input |
| Evaluation | `finance/llm/evaluation.py` | Score generated summaries with BERTScore against a LexRank baseline |

## Evaluation (BERTScore)

|           | LexRank (baseline) | gpt4all-falcon-q4_0 (local LLM) |
|:----------|-------------------:|--------------------------------:|
| Precision |             0.3856 |                          0.4213 |
| Recall    |             0.5034 |                          0.5115 |
| F1        |             0.4367 |                          0.4621 |

On this single transcript the local-LLM column edges out the other on all three metrics. As flagged in the note at the top, this is n=1 and the two columns are really two runs of the same local model (raw input vs. lexrank-preprocessed input), not the local LLM against a true extractive baseline, so treat it as a sanity check rather than evidence.

## Stack

LangChain · GPT4All (local, quantized GGUF) · MongoDB + mongo-express · ChromaDB · BERTScore · Docker Compose.

## Running it

The whole datastore layer comes up with one command:

```bash
docker-compose up -d          # MongoDB (:27018) + mongo-express UI (:8082) + ChromaDB (:8083)
pip install -r requirements.txt
```

Then set `MONGO_CONNECTION_STRING` in your environment and place the GGUF model under `llm_models/`. Core entry points:

```python
from finance.mongo.extraction import query_mongodb      # pull tabular financials
from finance.llm.summarization import Summarizer         # local-LLM summaries
# evaluation + Chroma insertion in finance/llm and finance/chroma
```

Exploratory notebooks (clustering, LexRank, RAG principles, price analysis) live under `notebooks/`.

## Repo structure

```
finance/
├── mongo/        # tabular-financials ingestion (extraction, insertion, update)
├── llm/          # local-LLM summarization, preprocessing, evaluation
├── chroma/       # vector-store insertion (transcripts & descriptions)
└── params.py     # exchanges, Mongo client, config
docker-compose.yml
notebooks/         # EDA, clustering, RAG experiments
```

---

<sub>Original pipeline (2023–24) written by me; documentation and repo cleanup done with the help of [Claude Code](https://claude.com/claude-code).</sub>
