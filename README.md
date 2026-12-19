# Shane Chang

AI agent engineer in Shenzhen. At Superlinear I work on the core agent system behind [Lessie AI](https://lessie.ai/), an AI people-search product. Most of my focus is on durable agent engineering: external verification, minimal foundations, and living Markdown/Git knowledge repos instead of model self-judging or heavier frameworks.

[Website](https://shanezchang.github.io/) · [中文主页](https://shanezchang.github.io/cn/) · [Resume](https://shanezchang.github.io/resume/en/) · [中文简历](https://shanezchang.github.io/resume/zh/) · [X](https://x.com/ShaneZChang) · [LinkedIn](https://www.linkedin.com/in/shanezchang/)

## Publication

**[PeopleSearchBench: Evaluating AI-Powered People Search Platforms with Criteria-Grounded Verification](https://arxiv.org/abs/2603.27476)**  
EMNLP 2026 Industry Track · 4th of 10 authors, corresponding author · [code](https://github.com/LessieAI/people-search-bench) (163 stars, MIT)

An open benchmark of 119 multilingual queries (EN/PT/ES/NL) across recruiting, B2B prospecting, expert search and influencer discovery. Instead of asking an LLM to assign a holistic score, each query is broken into checkable criteria and every returned person is verified against live web evidence. On 200 human-audited person-query pairs: 86.5% three-level agreement, Cohen's κ = 0.84 (95% CI 0.79–0.89; binary κ = 0.88, vs. a double-blind human ceiling of κ = 0.87 / 0.88).

## Open source

### Personal tools

- **[Osko](https://github.com/shanezchang/osko)** ([site](https://osko-mac.vercel.app)): local flight recorder for Windows (Tauri v2) and macOS (SwiftUI) — Rust daemon, SQLite WAL telemetry, power tracking and 3 read-only MCP tools (`v1.8.1`, MIT)
- **[Duologue](https://github.com/shanezchang/meeting-bridge)** ([site](https://duologue-meeting.vercel.app/)): personal Chinese–English meeting interpreter for macOS and Windows (`v1.1.0` public release; `v1.2.0` refactor in progress locally)
- **[Sideword](https://github.com/shanezchang/sideword)** ([site](https://sideword.vercel.app)): offline, keyboard-first English vocabulary practice in the terminal
- **[Plotip](https://github.com/shanezchang/plotip)** ([site](https://plotip.vercel.app)): offline IP geolocation on a MapLibre map and regional CIDR browsing, no paid map APIs
- **[Sayly](https://github.com/shanezchang/sayly)**: scenario-to-natural-English phrasing helper (Next.js + FastAPI, backed by local Claude CLI with no API key)
- **[Watch Face Lab](https://github.com/shanezchang/watchface-lab)**: open-source watchOS watch-face browser and full-screen display app (Objective-C)
- **[mcp-hub](https://github.com/shanezchang/mcp-hub)**: self-hosted remote MCP server serving reusable prompts and conventions by module

### With the Lessie team

- **[people-search-bench](https://github.com/LessieAI/people-search-bench)**: the benchmark, 119 queries and evaluation harness from the paper (163 stars)
- **[lessie-skill](https://github.com/LessieAI/lessie-skill)**: people and company search and enrichment packaged as a skill for Claude Code and Codex (36 stars)
- **[@lessie/cli](https://www.npmjs.com/package/@lessie/cli)** and **[@lessie/mcp-server](https://www.npmjs.com/package/@lessie/mcp-server)**: the same agent capabilities packaged as a CLI and an MCP server

## What I work on

- **Tool calling and context engineering.** Restructured tools, progressive disclosure of skills and middleware context injection took our KOL people-search eval pass rate from 26% to 63%.
- **Agent evaluation.** Criteria-grounded verification against live external evidence as an alternative to holistic LLM-as-judge.
- **Multi-agent systems in production.** LangChain / LangGraph orchestration, model routing and fallback.
- **Agents for internal R&D.** Codex, Claude Code and Hermes wired into code, deploys, logs and support cases through Multica.

## Before agents

Backend engineer at Yangteng, where our 3-person team replaced Odoo with an in-house warehouse system in 3 months, handling 30K+ operations a day and passing a Deloitte IPO audit. Before that, backend and data engineer at **Tencent** (CSIG), on large-scale ad-compliance monitoring built on Kafka and Kubernetes.

B.Sc. in Mathematics, Shenzhen University.
