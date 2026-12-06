# Hi, I'm Xiongtai Yang 👋

🎓 M.S. student in Computer Science at **Sichuan University**  
🤖 Focused on **LLM Agents, Agent Evaluation, RAG, and Multimodal Learning**  
🛠️ Building agent systems with durable state, controlled tool use, and traceable evidence.

## Featured Projects

### 🧠 [Job Agent · Stateful & Evidence-Grounded Workbench](https://github.com/lhuowang681-cpu/stateful-job-agent)

A long-horizon job-search and interview workbench built with **React, FastAPI, and LangGraph**, connecting resume facts, job requirements, project code, and interview feedback.

- Resume import, fact review, constrained rewriting, versioned PDF export, and application tracking.
- Public-knowledge and code-aware retrieval with source, snapshot, hash, and quotation checks.
- Bounded agent execution with tool permissions, budgets, checkpoint / resume, and background-task recovery.
- Reproducible tests and frozen evaluation artifacts, with retrieval results separated from factual support and model quality.

[Source & quick start](https://github.com/lhuowang681-cpu/stateful-job-agent#快速体验) · [Current specification](https://github.com/lhuowang681-cpu/stateful-job-agent/blob/main/docs/tech-specs/CURRENT_SPEC.md)

### 🧪 [Agent Eval · Trajectory Evaluation & Failure Attribution](https://github.com/lhuowang681-cpu/agent-eval-project)

A trajectory-driven evaluation and diagnosis project connecting **agent runs, execution traces, evidence review, and failure analysis**.

- Implemented PostgreSQL trace extraction, versioned asynchronous diagnostic jobs, worker leases, and structured Python results.
- Integrated five-dimensional evidence review into the default diagnosis flow, with per-observation acceptance and candidate audit records.
- Connected confirmed observations to event deduplication, six-dimensional failure-pattern grouping, TF-IDF / Medoid representative traces, and interactive Run / Case reports.
- Fixed execution snapshots, multi-sample rubric aggregation, grader configuration errors, and asynchronous run completion. Added a configurable semantic generator with per-job budgets.
- Built a diagnostic evaluation dataset with **126 canonical trajectories**, **140 candidate-review views**, source lineage, and template-family dev/test splits.
- Completed **390 core TypeScript regressions**, **164 offline checks**, and **15 real PostgreSQL integration scenarios**; preserved per-case review comparisons and six historical real-model development requests.

[Architecture & results](https://github.com/lhuowang681-cpu/agent-eval-project) · [Diagnostic dataset](https://github.com/lhuowang681-cpu/agent-eval-project/tree/main/datasets/diagnostic_eval_v1) · [Integration report](https://github.com/lhuowang681-cpu/agent-eval-project/blob/main/docs/diagnosis/CONVERGENCE_REPORT.md)

### ⚡ AscendC Operator Optimization

Two NPU operator projects from the preliminary and final rounds, with curated source, reference implementations, and archived results.

- **[AddRmsNormBias · Preliminary](https://github.com/lhuowang681-cpu/cann-addrmsnormbias)** — fused residual addition, RMS normalization, and channel bias; historical **15/15 Pass, 85.22 points**. One archived evaluation point improved from **8.72 to 4.73 µs (1.84×)** relative to an earlier submission. [Results & numerical limits](https://github.com/lhuowang681-cpu/cann-addrmsnormbias/blob/main/docs/PERFORMANCE.md).
- **[SinkhornNorm · Finals](https://github.com/lhuowang681-cpu/cann-sinkhornnorm)** — iterative row/column normalization; **7th place in the Southwest regional finals**. A historical public evaluation point decreased from **32.96 to 28.73 µs (12.83% lower latency)** across two official submissions. [Versions & results](https://github.com/lhuowang681-cpu/cann-sinkhornnorm/blob/main/docs/PERFORMANCE.md).

### 🖼️ Multimodal Learning Research

Working on **multi-turn multimodal reasoning and visual grounding**.

- Built a benchmark for state-dependent visual instance grounding.
- Fine-tuned **Qwen3-VL** with LoRA and conducted controlled evaluation.
- 📄 [First-author preprint on arXiv](https://arxiv.org/abs/2608.14148)

## Current Interests

- **LLM Agents** — runtime control, tool use, memory, and long-horizon workflows.
- **Agent Evaluation** — trace analysis, evidence review, failure attribution, and reproducible comparisons.
- **RAG & Grounding** — code-aware retrieval, provenance, quotation verification, and factual support.
- **Multimodal Learning** — visual grounding, stateful interaction, and parameter-efficient fine-tuning.

## Tech Stack

| Area | Tools |
| --- | --- |
| Languages & application | Python · TypeScript · React · Next.js · FastAPI · Pydantic |
| Agents & retrieval | LangGraph · MCP · FAISS · Qwen Embedding · BM25 · RRF |
| State & engineering | SQLite · PostgreSQL · Redis · asyncio · Git · Linux |
| Multimodal research | PyTorch · Transformers · PEFT · LoRA |

## Engineering Principles

- Keep candidate generation separate from evidence verification.
- Treat state transitions, recovery, and tool side effects as explicit contracts.
- Compare systems under the same inputs and preserve failures alongside successful runs.
- State what was tested: unit, integration, synthetic evaluation, or real-model execution.

## Contact

- 📧 Email: `1114869935@qq.com`
- 💻 GitHub: [@lhuowang681-cpu](https://github.com/lhuowang681-cpu)
