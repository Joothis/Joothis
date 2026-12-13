<h1 align="center">Joothiswaran Palanisamy</h1>

<p align="center">
  <b>AI/ML Engineer @ Dataclap</b> · I build LLM agents, RAG and eval pipelines, and I ship them with measured numbers.<br/>
  Coimbatore, India · <a href="https://joothiswaran.in">joothiswaran.in</a> · <a href="https://www.linkedin.com/in/joothiswaran-palanisamy/">LinkedIn</a> · <a href="mailto:joothiswaranpalanisamy2005@gmail.com">Email</a>
</p>

---

### What I work on

Most AI demos stop at "it works on my prompt." I build the part that comes after: **agents that are safe to point at real systems, evals that block a bad release, and benchmarks that show where each approach wins and where it fails.** Every number below comes from a run you can reproduce from the repo.

### Selected work

| Project | What it is | Result |
|---|---|---|
| **[hybrid-ai-moderation](https://github.com/Joothis/hybrid-ai-moderation)** | Moderation pipeline that sends each comment Rules → ML → LLM, stopping at the cheapest layer that's confident | **~78% cheaper** than LLM-only at **2 ms median latency**; F1 matches or beats ML-only on all 3 use cases |
| **[support-evals](https://github.com/Joothis/support-evals)** | LLM eval pipeline with a CI release gate: golden set, calibrated LLM judges, paired-bootstrap CIs, production 👎 → regression cases | Gate correctly **blocked both candidate prompts**, one on a statistically significant −23 pt drop and one on zero-tolerance safety regressions |
| **[KubeTrace](https://github.com/Joothis/kubetrace)** | Read-only Kubernetes root-cause agent (MCP + LangGraph) with a 35-fault benchmark on kind | 14 allowlisted MCP tools, RBAC-enforced read-only access, prompt-injection scenarios; full benchmark run in progress |
| **[Tamil-OCR-fine-tuned](https://github.com/Joothis/Tamil-OCR-fine-tuned)** | LoRA fine-tune of PaddleOCR-VL-0.9B, benchmarked against Tesseract, Surya and Gemini on real Tamil documents | Grapheme-level CER, failure-mode taxonomy, 300k-line synthetic data generator |
| **[knowyourdiff](https://github.com/Joothis/knowyourdiff)** | 60-second comprehension checks for AI-written code before you commit | tree-sitter hunk ranking shipped; LLM judge + MCP server next |
| **[RAG-Assistant](https://github.com/Joothis/RAG-Assistant)** | Enterprise RAG with role-based document access, citations and refusals, fully local | In active development (milestone 1 of 9) |

### How I build

- **Measure before claiming.** Held-out test sets, confidence intervals, ablations, and a published limitations section.
- **Safety is in the design, not the prompt.** RBAC, tool allowlists, redaction, budgets and audit logs on anything an agent can touch.
- **Pick the cheapest model that works.** Routing, caching and local models first; hosted LLMs where they actually earn their cost.
- **Production-shaped.** FastAPI, Docker, Kubernetes, OpenTelemetry tracing, GitHub Actions CI with tests, lint and type checks.

### Stack

**Agents and LLMs:** MCP · LangGraph · tool calling · RAG · LLM-as-judge · Ollama · Anthropic API<br/>
**ML:** PyTorch · scikit-learn · LoRA fine-tuning · PaddleOCR<br/>
**Backend and infra:** Python · TypeScript · FastAPI · Postgres · Qdrant · Docker · Kubernetes · GitHub Actions · OpenTelemetry

### Writing and research

- *Hybrid recommendation systems*, IRJET, Feb 2026
- Write-ups on [dev.to/joothis](https://dev.to/joothis) · answers on [Stack Overflow](https://stackoverflow.com/users/31019849/joothiswaran-palanisamy)

<p align="center"><sub>Open to conversations about agent reliability, LLM evaluation, and AI infrastructure.</sub></p>
