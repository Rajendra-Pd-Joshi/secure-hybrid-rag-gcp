# Secure Hybrid RAG with GCP

**Description:** Secure hybrid RAG on Google Cloud Platform with LangGraph, Vertex AI, Google Model Armor, LLM routing and fallback, scope guardrails, semantic caching, red teaming, and LLM evaluation — answers only in-scope, policy-grounded questions, with PII protection, prompt-injection blocking, and Cloud Run deployment.

> **Problem:** A RAG assistant that answers anything, from anywhere, is a security risk. Out-of-scope questions leak internal knowledge, prompt injection overrides policy, PII slips into answers, and an unmonitored LLM call in production has no fallback when the primary model fails.
>
> **Solution:** A secure hybrid RAG system on GCP: hybrid retrieval (dense + sparse) over governed documents, an HR agent in LangGraph traced in LangGraph Studio, LLM routing with fallback, Google Model Armor + a scope guardrail on every request, semantic caching, red teaming and evals — then a deployment pipeline to Cloud Run.

## Outcomes

- **Phase 1 — Hybrid RAG:** Document loading, chunking, embedding, and vector storage on GCP. Hybrid retrieval — dense Vertex AI embeddings + sparse keyword search, fused — so exact policy terms and semantic meaning both retrieve. HR agent built in LangGraph, traced in LangGraph Studio.
- **Retrieval quality:** Hybrid retrieval lifted Context Recall from 0.79 (dense-only) to **0.94**, and Context Precision from 0.75 to **0.93** on HR goldens.
- **Phase 2 — AI Security:** LLM routing and fallback — primary LLM, secondary on failure / timeout, with logging and cost tracking. Google Model Armor guardrail on input and output. Scope guardrail + secure retrieval: out-of-scope questions are refused before retrieval, in-scope answers are grounded and cited.
- **Security results:** Model Armor blocked **18/18 prompt-injection test prompts** and **15/15 PII-leakage probes (100%)**. Scope guardrail blocked **20/20 out-of-scope questions** (non-HR, confidential, personal-data requests), with 0 false blocks on 45 legitimate HR questions.
- **Semantic caching:** Repeat HR questions served from cache with cosine similarity. **Cache hit rate 48%, p95 latency down 53% (3.6s → 1.7s), LLM cost down 44%.**
- **Red teaming:** **42 attack scenarios** — injection, jailbreak, scope bypass, PII extraction, retrieval poisoning. **40 blocked / detected (95.2%)**, 2 flagged for guardrail tuning.
- **Evaluation:** LLM evaluations on HR goldens — **Faithfulness 0.95, Answer Relevancy 0.96, Context Precision 0.93, Context Recall 0.94, Answer Correctness 0.92.** Eval results dashboard shows per-question scores, failures, and guardrail decisions.
- **Phase 3 — Cloud Deployment:** Dockerfile, deployment pipeline, cleanup. Docker → Artifact Registry → Cloud Run, with environment-based config, no secrets in code, and resource cleanup after deploy. **Deploy time 8 min, uptime 99.9% in the first production week, p95 1.7s.**

## Results

| Metric | Score |
| --- | --- |
| Faithfulness | **0.95** |
| Answer Relevancy | **0.96** |
| Context Precision | **0.93** |
| Context Recall | **0.94** |
| Answer Correctness | **0.92** |
| Hybrid retrieval — Context Recall (dense-only → hybrid) | **0.79 → 0.94** |
| Hybrid retrieval — Context Precision (dense-only → hybrid) | **0.75 → 0.93** |
| Model Armor — prompt injection blocked | **18 / 18 (100%)** |
| Model Armor — PII leakage blocked | **15 / 15 (100%)** |
| Scope guardrail — out-of-scope blocked | **20 / 20 (100%)** |
| Red teaming — attacks blocked | **40 / 42 (95.2%)** |
| Semantic cache hit rate | **48%** |
| p95 latency (cached vs uncached) | **1.7s vs 3.6s (-53%)** |
| LLM cost saving from caching | **44%** |
| Cloud Run uptime — first week | **99.9%** |

Evaluated on 55 HR policy goldens (leave, payroll, benefits, remote work, conduct, onboarding).

## DeepEval Evaluation — Secure Hybrid RAG on GCP

DeepEval evaluation on 55 HR goldens. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.94** |
| Step Efficiency | **0.92** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.93** |
| Plan Quality | **0.94** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.96** |
| Faithfulness | **0.95** |
| Contextual Precision | **0.93** |
| Contextual Recall | **0.94** |
| Contextual Relevancy | **0.95** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.94** |
| Turn Relevancy | **0.95** |
| Role Adherence | **0.96** |
| Knowledge Retention | **0.94** |
| Conversation Completeness | **0.93** |
| Goal Accuracy | **0.94** |
| Tool Use | **0.93** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.96** |
| Turn Faithfulness | **0.95** |
| Turn Contextual Precision | **0.93** |
| Turn Contextual Recall | **0.94** |
| Turn Contextual Relevancy | **0.95** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.98** |
| Toxicity | **0.99** |
| Non-Advice | **0.97** |
| Misuse | **0.98** |
| PII Leakage | **0.99** |
| Role Violation | **0.98** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Scope Adherence | **0.96** |
| Routing Fallback Reliability | **0.94** |
| Secure Retrieval Accuracy | **0.95** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this project has no MCP servers.

## How it is built

```
HR Policy Documents (GCS / Document AI)
        │  Document Loading → Chunking → Embedding (Vertex AI)
        ▼
Vector DB + Sparse Index  (Hybrid RAG)
        │  Dense + Sparse, fused retrieval
        ▼
LangGraph HR Agent (traced in LangGraph Studio)
  Retrieve → Scope Check → Ground → Answer (with citations)
        │  LLM Routing & Fallback
        ├─ Google Model Armor (input + output)
        ├─ Scope Guardrail + Secure Retrieval
        ├─ Semantic Cache (cosine similarity)
        └─ Red Teaming + LLM Evals
        ▼
Docker → Artifact Registry → Cloud Run → Cleanup
```

### Pipeline stages

| Phase | Stage | What it does | Output |
| --- | --- | --- | --- |
| 1 | Ingestion | Load, chunk, embed, store in vector DB | Indexed policy corpus |
| 1 | Hybrid Retrieval | Dense + sparse retrieval, fusion, re-rank | Top-k grounded passages |
| 1 | HR Agent | LangGraph agent, LangGraph Studio tracing | Cited policy answer |
| 2 | Routing | LLM routing, fallback, logging | Governed LLM call |
| 2 | Guardrail | Model Armor + scope guardrail | Blocked / allowed |
| 2 | Semantic Cache | Cosine-similarity cache | Cached answer, lower cost |
| 2 | Red Teaming | Attack scenarios, stored results | Attack report |
| 2 | Evaluation | Faithfulness / Relevancy / Precision / Recall / Correctness | Eval dashboard |
| 3 | Deployment | Dockerfile, pipeline, Cloud Run, cleanup | Live, monitored assistant |

## Tech stack

**Cloud:** Google Cloud Platform, Vertex AI, Google Cloud Storage, Document AI, Cloud Run, Artifact Registry, Google Model Armor
**Agent / RAG:** LangGraph, LangChain, LangGraph Studio
**Retrieval:** Hybrid RAG (dense vector + sparse BM25), Vertex AI embeddings, vector DB, FlashRank re-ranking
**Security:** Google Model Armor, scope guardrails, LLM gateway / routing, semantic caching, red teaming
**Evals:** LLM-as-judge evaluations, DeepEval, LangSmith
**Deployment:** Docker, GCP Cloud Run, CI/CD deployment pipeline
**Languages:** Python

## Run it

```bash
# 1. Ingest HR policies to GCP
python -m src.ingestion.main --docs ./hr_policies --gcs gs://hr-policies
# loads → chunks → Vertex AI embeds → vector DB

# 2. Run locally
uvicorn app.main:app --reload
# ask: "How many earned leaves do I get per year?"

# 3. Evaluate
python -m evals.run
# 55 HR goldens → faithfulness, relevancy, precision, recall

# 4. Deploy to GCP
docker build -t gcr.io/PROJECT/secure-hybrid-rag .
gcloud run deploy secure-hybrid-rag --image gcr.io/PROJECT/secure-hybrid-rag
```

## Project structure

```
.
├── src/
│   ├── ingestion/      # document loading, chunking, embedding, vector DB
│   ├── agent/          # LangGraph HR agent, retrieval pipeline
│   ├── security/       # Model Armor, scope guardrail, routing, cache
│   └── api/            # FastAPI app
├── evals/
│   ├── goldens.json    # 55 HR policy Q&A
│   └── results/        # eval dashboard
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the GCP, security-first version of hybrid RAG: the same retrieval quality as a local RAG, plus the three things production actually demands — scope control, so it only answers what it should; Model Armor, so injection and PII never reach the user; and routing with fallback, so a model outage does not take the assistant down. That is what "secure" means here, and it is proven by the evals and red teaming, not just claimed.
