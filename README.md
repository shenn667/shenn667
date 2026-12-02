# shenn667 — AI Systems & Tooling Engineer

I build deterministic tooling for AI systems: context infrastructure, eval gates, and verifiable RAG.

Focus: MCP servers, LLM CI, offline retrieval. Python, PyPI-published, test-driven.

## Open Source

**1. [agent-context-bridge](https://github.com/shenn667/agent-context-bridge)** — Inter-agent memory and context bridge (atomic 0600 persistence, XDG state, rejected_patches, MCP readonly).
PyPI 0.4.0. Listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/) (`io.github.shenn667/agent-context-bridge`) and [Glama](https://glama.ai/mcp/servers/shenn667/agent-context-bridge) (Discovery 92%).

**2. [llm-eval-ci](https://github.com/shenn667/llm-eval-ci)** — Deterministic offline CI gates for LLMs (atomic append-only audit, secret redaction, fail-open OTLP).
PyPI 0.2.0. Includes check-text CLI. Blocks regressions before merge.

**3. [cited-rag](https://github.com/shenn667/cited-rag)** — Local cited RAG, zero hallucination by design (continuous progress score, rejection memory, SHA-256 circuit-breaker, index best-snapshot restore).
PyPI 0.2.0. Offline hybrid RAG (BM25 + TF-IDF + RRF) with citations. No external API required.

**4. [claude-verified-agent](https://github.com/shenn667/claude-verified-agent)** — End-to-end verified agent combining all 3 pillars (watchdog wrapper, 3-trial verifier, action_gate exit codes).
PyPI 0.2.0. Offline demo, no API key required.

**5. [secops-brain-rag](https://github.com/shenn667/secops-brain-rag)** — RBAC-filtered SecOps RAG with secret redaction, fail-closed timeout, and OTLP telemetry.
PyPI 0.1.0.

## Benchmarks, Registry & Writing

- **Site & Eval Benchmarks**: [shenn667.github.io](https://shenn667.github.io/) · [Eval benchmarks](https://shenn667.github.io/eval/)
- **Dataset (Hugging Face)**: [SHENNN667/cited-rag-golden-52](https://huggingface.co/datasets/SHENNN667/cited-rag-golden-52)
- **Official MCP Registry**: [io.github.shenn667/agent-context-bridge](https://registry.modelcontextprotocol.io/) · **Glama**: [shenn667/agent-context-bridge](https://glama.ai/mcp/servers/shenn667/agent-context-bridge)
- **Technical article (DEV.to)**: [Zero-Dependency Verified Agents: Cited or Refused, Gated in CI](https://dev.to/shenn667/zero-dependency-verified-agents-cited-or-refused-gated-in-ci-3fnh)

## Contact

Open to AI infrastructure and tooling roles. Reach via GitHub.
