# Shane Chang

AI agent engineer in Shenzhen — building [Lessie AI](https://lessie.ai/) at Superlinear, publishing at EMNLP, and crafting quiet local software in Rust and Python after hours.

[Website](https://shanezchang.github.io/) · [中文主页](https://shanezchang.github.io/cn/) · [Projects](https://shanezchang.github.io/projects/) · [Writing](https://shanezchang.github.io/writing/) · [Resume](https://shanezchang.github.io/resume/en/) · [X](https://x.com/ShaneZChang) · [LinkedIn](https://www.linkedin.com/in/shanezchang/)

## Things I built

| | Project | What it does | Links |
| :-: | :--- | :--- | :--- |
| <img src="assets/unshill.svg" width="24" height="24" alt="Unshill" /> | **[Unshill](https://github.com/shanezchang/unshill)** | Zero-LLM upstream provenance defense against undisclosed Reddit astroturfing — cuts live 4-family RAG shill hijacking 91.1% rel. (`Python 3.13+`, `PostgreSQL 17`, MIT) | [Repo](https://github.com/shanezchang/unshill) · [Preprint](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v3.0.pdf) |
| <img src="assets/osko.png" width="24" height="24" alt="Osko" /> | **[Osko](https://github.com/shanezchang/osko)** | Persistent local flight recorder for macOS & Windows in Rust, with read-only MCP (`v1.8.1`, MIT) | [Site](https://osko-mac.vercel.app/) · [Case](https://shanezchang.github.io/projects/osko/) |
| <img src="assets/duologue.svg" width="24" height="24" alt="Duologue" /> | **[Duologue](https://github.com/shanezchang/meeting-bridge)** | Real-time Mandarin–English meeting interpreter on your own laptop — no bot joins the call (`v1.1.0` public; `1.2.0` in progress locally) | [Site](https://duologue-meeting.vercel.app/) · [Case](https://shanezchang.github.io/projects/duologue/) |
| <img src="assets/plotip.svg" width="22" height="22" alt="Plotip" /> | **[Plotip](https://github.com/shanezchang/plotip)** | Offline IP geolocation and regional CIDR explorer on a self-hosted world map — zero paid map APIs | [Site](https://plotip.vercel.app/) · [Case](https://shanezchang.github.io/projects/plotip/) |
| <img src="assets/sideword.svg" width="22" height="22" alt="Sideword" /> | **[Sideword](https://github.com/shanezchang/sideword)** | Quiet, offline, keyboard-first English vocabulary practice in your terminal | [Site](https://sideword.vercel.app/) · [Case](https://shanezchang.github.io/projects/sideword/) |
| <img src="assets/sayly.svg" width="24" height="24" alt="Sayly" /> | **[Sayly](https://github.com/shanezchang/sayly)** | Describe a situation, get natural English via your local Claude CLI with zero extra API keys | [Repo](https://github.com/shanezchang/sayly) · [Case](https://shanezchang.github.io/projects/sayly/) |
| <img src="assets/watchface-lab.png" width="24" height="24" alt="Watch Face Lab" /> | **[Watch Face Lab](https://github.com/shanezchang/watchface-lab)** | Source-built watchOS app for browsing and displaying built-in Apple Watch faces (Objective-C) | [Repo](https://github.com/shanezchang/watchface-lab) · [Case](https://shanezchang.github.io/projects/watchface-lab/) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/lessie-dark.svg" /><img src="assets/lessie-light.svg" width="20" height="20" alt="Lessie AI" /></picture> | **[Lessie CLI / MCP / Skill](https://github.com/LessieAI/lessie-skill)** | Production people-search agent packaged for terminals, Claude Desktop, and coding agents | [npm](https://www.npmjs.com/package/@lessie/cli) · [MCP](https://www.npmjs.com/package/@lessie/mcp-server) |

## Research & publications

<p>
  <a href="https://aclanthology.org/2026.emnlp-industry.66/">
    <img src="assets/emnlp-2026-badge.png" height="44" alt="EMNLP 2026 Budapest" />
  </a>
</p>

> **EMNLP** (organized by ACL's SIGDAT) is one of the world's premier international conferences in AI and natural language processing. Its **Industry Track** spotlights peer-reviewed systems and benchmarks built for real-world deployment.

**[PeopleSearchBench: Evaluating AI-Powered People Search Platforms with Criteria-Grounded Verification](https://aclanthology.org/2026.emnlp-industry.66/)**  
EMNLP 2026 Industry Track · Co-author · [ACL Anthology](https://aclanthology.org/2026.emnlp-industry.66/) · [arXiv](https://arxiv.org/abs/2603.27476) · [GitHub](https://github.com/LessieAI/people-search-bench) · [Story](https://shanezchang.github.io/projects/people-search-bench/)

Built and open-sourced the first public benchmark designed specifically for AI people-search agents across recruiting, B2B prospecting, expert discovery, and creator search — replacing subjective model grading with verifiable real-world evidence.

**[Unshill: Auditing and Defending LLM Market Intelligence Against Undisclosed Astroturfing on Reddit](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v3.0.pdf)**  
Preprint (v3.0, 2026) · Sole Author · [Preprint PDF](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v3.0.pdf) · [GitHub](https://github.com/shanezchang/unshill) · [LaTeX Source](https://github.com/shanezchang/unshill/blob/main/paper/main.tex)

Audited 16,883 multi-year Reddit items showing link-less brand pitches overtook URLs in 2026 and cause naive URL/keyword filters to *backfire* in live RAG (78.5% -> 82.7% SRR across 3/4 frontier labs); built a deterministic zero-LLM account-graph provenance gate achieving 62.8% stealth F1 (3.0% pure-organic FPR at 0.67 ms) and cutting live RAG hijacking by 91.1% relative across 912 trials.

## Background

- <picture><source media="(prefers-color-scheme: dark)" srcset="assets/superlinear-dark.svg" /><img src="assets/superlinear-light.svg" width="15" height="15" align="absmiddle" alt="Superlinear" /></picture>&nbsp; **Superlinear Technology** — Core AI Agent engineer behind [Lessie AI](https://lessie.ai/): multi-agent architecture, tool & context engineering, evaluation infrastructure, and CLI / MCP / Skill developer surfaces.
- <img src="assets/yangteng.svg" width="15" height="15" align="absmiddle" alt="Yangteng" />&nbsp; **Yangteng Digital Technology** — Backend engineer; 3-person team shipped an in-house WMS replacing Odoo and passing a Deloitte IPO audit & GDPR.
- <img src="assets/tencent.png" width="16" height="16" align="absmiddle" alt="Tencent" />&nbsp; **Tencent (CSIG)** — Backend & data engineer on internet-scale ad-compliance monitoring and brand protection.
- <img src="assets/szu.png" width="16" height="16" align="absmiddle" alt="Shenzhen University" />&nbsp; **Shenzhen University** — B.Sc. in Mathematics and Applied Mathematics.
