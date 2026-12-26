<div align="center">

<!-- Optional: upload your LinkedIn cover as assets/banner.png in this repo and uncomment the line below -->
<!-- <img src="./assets/banner.png" alt="Engineering Measurable LLM & Agentic Systems" width="100%" /> -->

<h1>Erfan Saraee</h1>

<strong>AI Engineer @ Nazmaran Inc</strong> &nbsp;·&nbsp; <strong>B.Sc. Computer Science (5th Sem, GPA 17.5/20) @ IUST</strong>

<p>
Engineering measurable <strong>LLM backends</strong>, <strong>agentic workflows</strong>, and <strong>evaluation pipelines</strong> in <strong>Python</strong> and <strong>Rust (<code>PyO3</code>)</strong> — focused on latency, token cost control, reliability, and guardrails.
</p>

<p>
  <a href="https://www.linkedin.com/in/erfan-saraee">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:erfansaraee4102@gmail.com">
    <img src="https://img.shields.io/badge/Email-1E293B?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Focus-Reliability%20%26%20Guardrails-0F172A?style=flat-square" alt="Focus" />
</p>

</div>

---

### Production Impact — Nazmaran Inc *(Nov 2026 – Present)*

<div align="center">

| **-80%** | **-50% / -25%** | **-40%** | **+30%** |
| :---: | :---: | :---: | :---: |
| **TTFT Latency** | **End-to-End p50 / p95** | **LLM Token Cost** | **RAG + Neo4j Accuracy** |

<sub>All metrics verified on a 60-case golden evaluation dataset for a BI analytics chatbot.</sub>

</div>

<br />

- **Streaming & Concurrency:** Implemented SSE streaming and async concurrency, cutting time-to-first-token (TTFT) by **80%** and end-to-end latency by **50% (p50)** and **25% (p95)**.
- **Cost Control:** Cut LLM token costs by **40%** by replacing redundant query-agent calls with deterministic SQL compilation and a conversation-summarizer service.
- **Systems Performance (`Python` + `Rust`):** Ported CPU-bound backend paths (SQL parsing/compilation, chunking/tokenization, regex filtering, JSON processing, scoring) to a deployed Rust extension built with `PyO3` and `maturin`.
- **Retrieval & Offline Evals:** Combined a `Neo4j` knowledge graph with RAG (**+30%** accuracy) and built an `MLflow` `LLM-as-a-Judge` service to run **offline A/B evaluations** tracking quality, latency, and token cost across updates.

---

### Selected Public Workbenches & Prototypes

<table width="100%">
<tr>
<td width="50%" valign="top">

#### <a href="https://github.com/ErfanSaraee/faultline">Faultline</a>
<sub><code>Offline Evaluation Workbench</code> · <code>Nov – Dec 2026</code></sub>

Offline testing harness for verifying how tool-using AI agents behave under dependency failures without calling live LLMs or external services.

- **Fault Injection:** Scripted `LangGraph` + mock adapters injecting HTTP 429s, timeouts, malformed JSON, and empty/contradictory errors with bounded retry/fallback policies.
- **Regression Gate:** Deterministic assertion scoring, recorded-tool replay with step-level trace diffs, and human-approved release checks.
- **Observability & Privacy:** Recursive PII/API-key redaction before `PostgreSQL` persistence and `OpenTelemetry` span emission.

</td>
<td width="50%" valign="top">

#### <a href="https://github.com/ErfanSaraee/aegis-autonomous-soc-platform">Aegis</a>
<sub><code>Offline Security Prototype</code> · <code>Oct – Nov 2026</code></sub>

Offline security-triage pipeline built to test guardrails against log-embedded prompt injections and unsafe generated remediation scripts.

- **Guardrails & AST Verifier:** Regex + Shannon-entropy log sanitization paired with a Python AST static verifier blocking forbidden imports, `eval`/`exec`, dunder escapes, and unbounded loops.
- **Pipeline & Gateway:** 7-step `LangGraph` + `FastAPI` workflow with a multi-provider gateway (`OpenAI`, `Anthropic`, `Gemini`, `vLLM`, offline fallback) and human approval gating.
- **Detection & Retrieval:** `PyTorch` autoencoder (synthetic telemetry), `XGBoost`, and `Isolation Forest` with in-memory BM25/RRF over 7 MITRE ATT&CK techniques and simulated `FastMCP` tools.

</td>
</tr>
</table>

---

### Engineering Stack

| Lifecycle Tier | Technologies |
| :--- | :--- |
| **Languages & Systems** | `Python` · `Rust (PyO3, maturin)` · `SQL` · `TypeScript` |
| **LLM, Agents & Serving** | `LangGraph` · `LangChain` · `LangSmith` · `FastMCP (MCP)` · `A2A` · `vLLM` · `Ollama` · `RAG` · `Knowledge Graphs` · `LLM Evaluation` · `Offline A/B Evaluation` · `Structured Outputs` · `Tool Calling` |
| **Backend & Retrieval Data** | `FastAPI` · `Pydantic v2` · `Async SQLAlchemy` · `Alembic` · `PostgreSQL` · `pgvector` · `Qdrant` · `Elasticsearch` · `Neo4j` · `Redis` · `Celery` · `REST APIs` · `SSE` |
| **ML, Observability & Infra** | `PyTorch` · `XGBoost` · `Scikit-Learn` · `Pandas` · `NumPy` · `MLflow` · `OpenTelemetry` · `Docker` · `Git` · `Pytest` · `React` · `Streamlit` · `Gradio` |

---

> [!NOTE]
> Open to collaborating with engineering teams on **LLM Backends**, **Agentic AI**, and **Evaluation / Guardrail Systems** — including remote roles and international projects. Reach out via [LinkedIn](https://www.linkedin.com/in/erfan-saraee) or [erfansaraee4102@gmail.com](mailto:erfansaraee4102@gmail.com).
