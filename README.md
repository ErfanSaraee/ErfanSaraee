### Erfan Saraee — AI Engineer

**AI Engineer @ Nazmaran Inc** · **B.Sc. Computer Science (5th Sem, GPA 17.5/20) @ IUST**  
Engineering measurable LLM backends, agentic workflows, and evaluation pipelines in **Python** and **Rust (`PyO3`)** — focused on latency, token cost control, reliability, and guardrails.

[LinkedIn](https://www.linkedin.com/in/erfan-saraee) · [Email](mailto:erfansaraee4102@gmail.com)

---

#### Production Impact — Nazmaran Inc *(Nov 2026 – Present)*

| Area | Architecture & Engineering Change | Verified Impact *(60-case golden set)* |
| :--- | :--- | :--- |
| **Latency & Streaming** | SSE streaming and async concurrency for BI analytics chatbot | **-80%** TTFT · **-50%** p50 · **-25%** p95 |
| **Cost Control** | Deterministic SQL compilation + conversation-summarizer service | **-40%** LLM token cost |
| **Retrieval Accuracy** | Neo4j knowledge graph combined with RAG query workflow | **+30%** analytical answer accuracy |
| **Systems & Evals** | Deployed Rust extension (`PyO3`, `maturin`) for CPU-bound paths; MLflow `LLM-as-a-Judge` service | Offline A/B regression tracking (quality, latency, cost) |

---

#### Selected Public Workbenches & Prototypes

| Repository | Scope | Architecture & Key Mechanisms |
| :--- | :--- | :--- |
| **Faultline** | Offline Agent Fault-Injection & Eval Workbench | Scripted LangGraph + mock adapters, tool-boundary fault injection (HTTP 429, timeouts, malformed/contradictory outputs), bounded retry/fallback policies, deterministic assertion scoring, recorded-tool replay with trace diffs, PII/API-key redaction before PostgreSQL persistence, OpenTelemetry spans |
| **Aegis** | Offline Security-Triage & AST Playbook Verifier | 7-step LangGraph + FastAPI pipeline, multi-provider gateway (OpenAI, Anthropic, Gemini, vLLM, offline fallback), regex + Shannon-entropy sanitization, Python AST static verifier blocking unsafe constructs, PyTorch autoencoder + XGBoost + Isolation Forest, BM25/RRF over 7 MITRE ATT&CK techniques, simulated FastMCP tools |

---

#### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | `Python` · `Rust (PyO3, maturin)` · `SQL` · `TypeScript` |
| **Backend & Data** | `FastAPI` · `Pydantic v2` · `Async SQLAlchemy` · `Alembic` · `PostgreSQL` · `pgvector` · `Qdrant` · `Elasticsearch` · `Neo4j` · `Redis` · `Celery` · `REST APIs` · `SSE` |
| **LLM, RAG & Agents** | `LangGraph` · `LangChain` · `LangSmith` · `FastMCP (MCP)` · `RAG` · `Knowledge Graphs` · `LLM Evaluation` · `Offline A/B Evaluation` · `Structured Outputs` · `Tool Calling` |
| **ML, Infra & Tools** | `PyTorch` · `XGBoost` · `Scikit-Learn` · `Pandas` · `NumPy` · `MLflow` · `OpenTelemetry` · `Docker` · `Git` · `Pytest` · `React` · `Streamlit` · `Gradio` |

---

Open to collaborating with engineering teams on **LLM Backends**, **Agentic AI**, and **Evaluation / Guardrail Systems** (including remote roles and international projects).
