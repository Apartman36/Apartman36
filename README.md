## Antonii Sarychev · Applied AI Engineer

LLM systems, MCP tooling and computer-use agents, from production backend to local GPU.
Open to remote worldwide or relocation · UTC+3 · English B1 · [Website](https://apartman36.github.io/sarychev-web/) · antonsarychev.2345@gmail.com

### Production

2+ years of commercial experience. Founding member of a 4-engineer AI team at a 100+ clinic healthcare network (1M+ users), shipped 17+ production services on FastAPI, PostgreSQL and k3s.

- AI clinician recommender with local vLLM: 13x conversion vs control, 1.4 s p50
- Messaging pipeline reliability: cut delivery error rate to <1% with retries, idempotency and provider failover
- Evaluated RAG and a PostgreSQL DWH with Airflow ETL, Langfuse and Grafana observability

### Open Source

**Computer use and MCP**

- [SkyDesk](https://github.com/Apartman36/skydesk) · [case study](https://apartman36.github.io/sarychev-web/en/work/skydesk/): native Windows computer-use driver for Claude Code, Codex, Cursor and local VLMs, locally or over OpenSSH across parallel hosts. 222 KB, no pip dependencies, ~1.2K-token MCP tool context vs ~7-8K in Windows-MCP and DeskDive. On PyPI and the Official MCP Registry
- [mcp-ctx](https://github.com/Apartman36/mcp-ctx): zero-dependency CLI that measures the context token cost, cold start and RAM of any MCP server (`uvx mcp-ctx`)
- [codex-code-search-mcp](https://github.com/Apartman36/codex-code-search-mcp): local-first hybrid code search MCP server with embedded LanceDB, Tree-sitter, CPU embeddings and RRF. No Docker or external database

**LLM training and evals**

- [agro-route-lora-lab](https://github.com/Apartman36/agro-route-lora-lab): CE vs DFT vs GRPO post-training study on Qwen3.5-4B on a single 16 GB GPU. Found why DFT collapses on structured JSON and fixed it with a one-line clamp. A deterministic tool router lifts OOD accuracy from 72% to 99.3% on a synthetic bilingual benchmark. [Write-up](https://dev.to/apartman36/why-pure-dft-collapsed-on-structured-json-and-how-a-1-line-clamp-tool-router-hit-993-ood-on-3e76) · [adapter](https://huggingface.co/Apartman/qwen35-4b-agro-route-lora)
- [sarych-lm](https://github.com/Apartman36/sarych-lm): 30M-parameter decoder-only LM built from scratch in PyTorch: BPE tokenizer, training, SFT and evaluation

All projects are MIT licensed with CI, tests, CodeQL and OpenSSF Scorecard. Published packages ship Sigstore-signed releases with SLSA provenance.

### Upstream

- [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP): 3 merged PRs bounding UIA tree walks, skipping redundant traversal and releasing browser COM references
- [openclaw/acpx](https://github.com/openclaw/acpx): merged fix for Antigravity concurrent-prompt steering

### Stack

- AI: MCP, ACP, PyTorch, LoRA/PEFT, GRPO, vLLM, llama.cpp, RAG, evals, VLMs
- Backend: Python, FastAPI, asyncio, PostgreSQL, Airflow, TypeScript, Node.js, C#/.NET, Win32/UIA
- Infra: Kubernetes (k3s), Docker, Linux, GitHub Actions, GitLab CI, Langfuse, Grafana, Loki

[Articles](https://dev.to/apartman36) · [X](https://x.com/apartmanchik)
