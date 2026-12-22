# Shane Chang

AI agent engineer in Shenzhen — working on [Lessie AI](https://lessie.ai/) and [hiCreator](https://hicreator.ai/) at Superlinear, writing local tools in Rust and Python, and publishing open evaluation work.

[Website](https://shanezchang.github.io/) · [中文](https://shanezchang.github.io/cn/) · [Projects](https://shanezchang.github.io/projects/) · [Resume](https://shanezchang.github.io/resume/en/) · [Google Scholar](https://scholar.google.com/citations?user=jES2lKwAAAAJ) · [ORCID](https://orcid.org/0009-0009-2776-7483) · [X](https://x.com/ShaneZChang) · [LinkedIn](https://www.linkedin.com/in/shanezchang/)

## Work (Superlinear)

| | Product | Summary | Links |
| :-: | :--- | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/lessie-dark.svg" /><img src="assets/lessie-light.svg" width="20" height="20" alt="Lessie AI" /></picture> | **[Lessie AI](https://lessie.ai/)** | AI people-search engine — multi-agent core plus `@lessie/cli`, `@lessie/mcp-server`, and `lessie-skill` | [Site](https://lessie.ai/) · [npm](https://www.npmjs.com/package/@lessie/cli) · [Skill](https://github.com/LessieAI/lessie-skill) · [Case](https://shanezchang.github.io/projects/lessie/) |
| <img src="assets/hicreator.svg" width="22" height="22" alt="hiCreator" /> | **[hiCreator](https://hicreator.ai/)** | Global creator marketing AI platform — remote Streamable HTTP MCP (OAuth 2.1) & `hicreator-agent` Skill | [Site](https://hicreator.ai/) · [Skills](https://hicreator.ai/skills) · [Repo](https://github.com/Archivev/hicreator-agent) · [Case](https://shanezchang.github.io/projects/hicreator/) |

## Open Source

| | Project | Summary | Links |
| :-: | :--- | :--- | :--- |
| <img src="assets/unshill.svg" width="22" height="22" alt="Unshill" /> | **[Unshill](https://github.com/shanezchang/unshill)** | Zero-LLM cross-community provenance defense against link-less astroturfing on Reddit & Hacker News, with live Cloudflare screening app (`Python 3.13`, `PG17`, MIT) | [Demo](https://unshill-web.pages.dev) · [Preprint v5.1](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v5.1.pdf) · [Case](https://shanezchang.github.io/projects/unshill/) |
| <img src="assets/osko.png" width="22" height="22" alt="Osko" /> | **[Osko](https://github.com/shanezchang/osko)** | Local hardware flight recorder & power ledger for macOS and Windows in Rust, with read-only MCP (`v1.8.1`, MIT) | [Site](https://osko-app.vercel.app/) · [Case](https://shanezchang.github.io/projects/osko/) |
| <img src="assets/duologue.svg" width="22" height="22" alt="Duologue" /> | **[Duologue](https://github.com/shanezchang/meeting-bridge)** | Real-time Mandarin–English meeting interpreter on your laptop — no bot joins the call (`v1.2.0`, MIT) | [Site](https://duologue-meeting.vercel.app/) · [Case](https://shanezchang.github.io/projects/duologue/) |

<details>
<summary>More small tools &amp; experiments (4)</summary>

| | Project | Summary | Links |
| :-: | :--- | :--- | :--- |
| <img src="assets/plotip.svg" width="20" height="20" alt="Plotip" /> | **[Plotip](https://github.com/shanezchang/plotip)** | Offline IP geolocation and regional CIDR explorer on a self-hosted world map — zero paid map APIs | [Site](https://plotip.vercel.app/) · [Case](https://shanezchang.github.io/projects/plotip/) |
| <img src="assets/sideword.svg" width="20" height="20" alt="Sideword" /> | **[Sideword](https://github.com/shanezchang/sideword)** | Offline, keyboard-first English vocabulary practice in your terminal (`v0.4.0-beta.1`) | [Site](https://sideword.vercel.app/) · [Case](https://shanezchang.github.io/projects/sideword/) |
| <img src="assets/sayly.svg" width="20" height="20" alt="Sayly" /> | **[Sayly](https://github.com/shanezchang/sayly)** | Describe a situation, get natural English via your local Claude CLI with zero extra API keys | [Repo](https://github.com/shanezchang/sayly) · [Case](https://shanezchang.github.io/projects/sayly/) |
| <img src="assets/watchface-lab.png" width="20" height="20" alt="Watch Face Lab" /> | **[Watch Face Lab](https://github.com/shanezchang/watchface-lab)** | Source-built watchOS app for browsing built-in Apple Watch faces (Objective-C) | [Repo](https://github.com/shanezchang/watchface-lab) · [Case](https://shanezchang.github.io/projects/watchface-lab/) |

</details>

## Research

<p>
  <a href="https://aclanthology.org/2026.emnlp-industry.66/">
    <img src="assets/emnlp-2026-badge.png" height="40" alt="EMNLP 2026 Budapest" />
  </a>
</p>

**[PeopleSearchBench: Evaluating AI-Powered People Search Platforms with Criteria-Grounded Verification](https://aclanthology.org/2026.emnlp-industry.66/)**  
EMNLP 2026 Industry Track · Co-author · [ACL Anthology](https://aclanthology.org/2026.emnlp-industry.66/) · [arXiv](https://arxiv.org/abs/2603.27476) · [GitHub](https://github.com/LessieAI/people-search-bench) · [Case](https://shanezchang.github.io/projects/people-search-bench/)

Open benchmark of 119 multilingual queries across recruiting, B2B prospecting, expert discovery, and creator search, replacing holistic LLM scoring with per-criterion live web verification.

**[Unshill: Defending Search-Augmented LLMs Against Link-less Astroturfing via Cross-Community Provenance](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v5.1.pdf)**  
Preprint (v5.1, 2026) · Sole Author · [Live Demo](https://unshill-web.pages.dev) · [Preprint v5.1 PDF](https://github.com/shanezchang/unshill/blob/main/paper/Unshill_Preprint_v5.1.pdf) · [GitHub](https://github.com/shanezchang/unshill) · [LaTeX](https://github.com/shanezchang/unshill/blob/main/paper/main.tex)

Cross-platform Reddit & Hacker News study (`n=1,653` HN accounts / `146k` hydrated items; `1,728` verbatim-logged frontier-LLM RAG trials with negation-aware endorsement parsing) showing link-less astroturfing makes naive URL+keyword filters significantly backfire (`+9.9 pts`, `p=0.0114` on standalone 24 pure-text wild HN threads), and introducing a strictly inductive zero-LLM provenance gate (`70.1%` HN F1 / `0.761` PR-AUC / `1.3%` organic FPR; `−91.0%` Reddit Real-50, `−89.5%` mixed wild HN, and `−77.8%` standalone pure-text wild HN hijacking).

## Background

- <picture><source media="(prefers-color-scheme: dark)" srcset="assets/superlinear-dark.svg" /><img src="assets/superlinear-light.svg" width="15" height="15" align="absmiddle" alt="Superlinear" /></picture>&nbsp; **Superlinear Technology** — AI Agent engineer on [Lessie AI](https://lessie.ai/) and [hiCreator](https://hicreator.ai/): multi-agent architecture, tool & context engineering, evaluation infrastructure, and CLI / MCP / Skill surfaces.
- <img src="assets/yangteng.svg" width="15" height="15" align="absmiddle" alt="Yangteng" />&nbsp; **Yangteng Digital Technology** — Backend engineer; 3-person team shipped an in-house WMS replacing Odoo and passing a Deloitte IPO audit & GDPR.
- <img src="assets/tencent.png" width="16" height="16" align="absmiddle" alt="Tencent" />&nbsp; **Tencent (CSIG)** — Backend & data engineer on internet-scale ad-compliance monitoring and brand protection.
- <img src="assets/szu.png" width="16" height="16" align="absmiddle" alt="Shenzhen University" />&nbsp; **Shenzhen University** — B.Sc. in Mathematics and Applied Mathematics.
