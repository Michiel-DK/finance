# finance: earnings-call summaries with a local LLM (2023-2024, frozen)

> **Frozen in time.** Code written by hand between December 2023 and September 2024. In 2026 a small number
> of clean-up commits were made with the help of Claude Code: one code line in `finance/llm/summarization.py`,
> the Pillow pin in `requirements.txt`, notebook edits, removed output files, the README, this note and the
> licence. The other pinned dependencies are from that period and may no longer install cleanly.
> An API key was once committed in the notebook history; it has been revoked.

**What it was.** My first project with a language model. Tabular data (key metrics, ratios, prices, company
profiles) comes from the Financial Modeling Prep API into MongoDB. Earnings-call transcripts come from the same
API and go straight into ChromaDB as whole documents, one per quarter, embedded with MiniLM-L6. At summarisation
time a transcript is split into chunks and a local GPT4All Falcon model (q4_0 GGUF, no GPU) summarises it through
a LangChain map-reduce chain into challenges and positives. A summary is scored with BERTScore against the
original transcript.

**What came out.** One comparison on one Tesla (TSLA) transcript: the local model on the raw transcript scored
F1 0.462, the same model on LexRank-shortened input scored 0.437 (table below). That is not a comparison against
a LexRank baseline. It is one run on one model, not a benchmark, and there is no held-out set. The table cannot
be re-derived from this repo: the two summary files it was computed from were removed in the 2026 clean-up, and
only the stored output of `notebooks/evaluation.ipynb` remains.

**What it is not.** No tests, no evaluation beyond that table, one model, one prompt. Running it needs an FMP
API key in `API_KEY`, a Mongo connection string in `MONGO_CONNECTION_STRING`, the services in
`docker-compose.yml`, and the GGUF model file under `llm_models/`.

**Why it is public.** It dates the start of my LLM work and shows code I wrote by hand, before I worked with
coding agents; the 2026 clean-up is listed in the note at the top. The work that followed is on the profile: [github.com/Michiel-DK](https://github.com/Michiel-DK).

---

# Earnings-Call Summarization with a Local LLM

> ⚠️ **Portfolio showcase, illustrative not a benchmark.** The headline BERTScore figure comes from a single transcript (n=1), and the LexRank column is the local LLM run on lexrank-preprocessed input, not a pure extractive baseline, so it isn't a local-LLM-vs-extractive comparison. Read this as a local-LLM/LangChain/Chroma pipeline demo, not a validated result.

An end-to-end pipeline that pulls company earnings-call transcripts, summarizes them with a local LLM (no API costs, data stays on-box), writes the summary to disk, and scores the summary with BERTScore against the original transcript.

> **Illustrative result (n=1):** on a single transcript, the local LLM (`gpt4all-falcon-q4_0`) on raw input scored BERTScore F1 0.462 vs. 0.437 for the same LLM on lexrank-preprocessed input. This is a pipeline sanity-check on one example, not a benchmark of local-LLM-vs-extractive summarization. See the note above.

---

## Architecture

```
  Transcript source ──▶ ChromaDB ──────▶ LangChain summarizer ──▶ summary .txt ──▶ Evaluation
   (NASDAQ/NYSE/PNK)    (transcripts,     (local GPT4All,          (on disk)        (BERTScore vs the
                         vector store)     map-reduce chains)                        original transcript)

  MongoDB holds tabular financials (key metrics, ratios, prices, profiles), separate
  from the transcript-summarization flow above.
```

Four cleanly separated layers, each its own package:

| Layer | Path | What it does |
|---|---|---|
| Ingestion / storage | `finance/mongo/` | Extract, insert, and update tabular financials (key metrics, ratios, prices, company profiles) in MongoDB. `EXCHANGE_LS` lists 11 exchanges (NASDAQ, NYSE, LSE, JPX, HKSE, NSE, ASX, TSX, EURONEXT, XETRA, PNK), but runs use NASDAQ/NYSE/PNK |
| Summarization | `finance/llm/` | Local GPT4All model orchestrated with LangChain map-reduce / stuff document chains to condense long transcripts pulled from ChromaDB |
| Vector store | `finance/chroma/` | Index transcripts and company descriptions in ChromaDB; transcripts are the summarizer's input |
| Evaluation | `finance/llm/evaluation.py` | Score a generated summary with BERTScore against the original transcript |

## Evaluation (BERTScore)

|           | Local LLM on LexRank-shortened input | Local LLM on raw transcript (gpt4all-falcon-q4_0) |
|:----------|-------------------------------------:|--------------------------------------------------:|
| Precision |                               0.3856 |                                            0.4213 |
| Recall    |                               0.5034 |                                            0.5115 |
| F1        |                               0.4367 |                                            0.4621 |

On this single transcript (TSLA) the raw-input column edges out the other on all three metrics. As flagged in the note at the top, this is n=1 and the two columns are two runs of the same local model (raw input vs. lexrank-preprocessed input), each scored against the original transcript, not the local LLM against a true extractive baseline, so treat it as a sanity check rather than evidence.

The table cannot be re-derived from this repo. The two summary files it was computed from (`output_lexrank.txt` and `output_raw_llm.txt`) were removed in the 2026 clean-up; the figures are the stored output of the last cell of `notebooks/evaluation.ipynb`.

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

Exploratory notebooks (clustering, LexRank, price analysis) live under `notebooks/`.

## Repo structure

```
finance/
├── mongo/        # tabular-financials ingestion (extraction, insertion, update)
├── llm/          # local-LLM summarization, preprocessing, evaluation
├── chroma/       # vector-store insertion (transcripts & descriptions)
└── params.py     # exchanges, Mongo client, config
docker-compose.yml
notebooks/         # clustering, LexRank, prices, evaluation
```

---

<sub>Original pipeline (2023–24) written by me; documentation and repo cleanup done with the help of [Claude Code](https://claude.com/claude-code).</sub>
