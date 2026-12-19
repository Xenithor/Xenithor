<div align="center">

<img src="./assets/name.svg" width="400" alt="Xenithor" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=3400&pause=900&color=57606A&center=true&vCenter=true&width=620&lines=I+build+agents+that+survive+production;Hand-written+loops+first%2C+frameworks+second;Every+release+has+to+pass+an+eval+gate" alt="Typing SVG" />

<img src="./assets/status.svg" width="270" alt="currently: agent reliability and evals" />

[![GitHub](https://img.shields.io/badge/-Xenithor-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Xenithor)
[![Repos](https://img.shields.io/badge/-12%20public%20repos-0969DA?style=flat-square)](https://github.com/Xenithor?tab=repositories)
[![Open to](https://img.shields.io/badge/-open%20to%20internship-0969DA?style=flat-square)](https://github.com/Xenithor)

</div>

---

I'm a software engineering student working on **agent engineering** — the unglamorous half of it: tool calling that fails gracefully, an eval gate before every release, traces you can replay, and a rollback that actually works.

I write the mechanism by hand first (the loop, the tool registry, the failure paths), then adopt a framework only once I can name exactly what it saves me. Most repositories below ship with a reproducible acceptance script or an evaluation set, not just a happy-path demo.

### Things I work with

<p>
  <img alt="C++" src="https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img alt="Linux" src="https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img alt="MySQL" src="https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="Pydantic" src="https://img.shields.io/badge/-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" />
  <img alt="LangGraph" src="https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Git" src="https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

### Selected projects

| Project | Proof |
|:--|:--|
| **[agent-sandbox-code-review](https://github.com/Xenithor/agent-sandbox-code-review)**<br><sub>Multi-agent review (reviewer → verifier → summarizer) that executes every claim in a self-built C++ Linux sandbox — namespaces, pivot_root, cgroup v2, seccomp — so a finding is confirmed by a real exception, not by trust.</sub> | `78.7%` recall · `11/11` isolation attacks contained · `58` unit tests · max `2` re-review rounds |
| **[agent-tool-runtime](https://github.com/Xenithor/agent-tool-runtime)**<br><sub>Tool-calling backend over real APIs (orders, stock, refunds): idempotency key, circuit breaker with fallback model, every call persisted.</sub> | `100/100` success · `1.01` rounds/call · `0%` tool timeout · `95%` self-healing |
| **[Linux_code](https://github.com/Xenithor/Linux_code)**<br><sub>C++ systems and networking lab: TCP/UDP servers (echo, dict, multi-client chat) plus hand-rolled sync primitives — mutex/cond wrappers, thread pool, blocking and ring queue, shared memory, named pipes.</sub> | `68` source files · `TCP / UDP` servers · `thread pool` · `shared memory` · `FIFO` |
| **[agent-ops-platform](https://github.com/Xenithor/agent-ops-platform)**<br><sub>LangGraph agent taken from "it runs" to "it ships": eval gate, event-level trace replay, human approval on risky tools, canary by session hash, one-click rollback.</sub> | `50` graded eval cases · `4` tools · approval via `interrupt()` · `v1/v2` canary |
| **[agent-debug-console](https://github.com/Xenithor/agent-debug-console)**<br><sub>Zero-dependency local console for Python agents: timeline, per-step waterfall, replay, and automatic PASS/FAIL on expected tool chains.</sub> | stdlib only · single-file SQLite · `3` hooks |
| **[prompt-ab-platform](https://github.com/Xenithor/prompt-ab-platform)**<br><sub>Prompt versioning CLI: register → diff → evaluate → release → rollback → verify, with sha256 fingerprints across the whole chain.</sub> | `20`-case A/B at `temperature=0` · refusal `0 → 100%` · tokens `−70%` |
| **[llm-context-trim](https://github.com/Xenithor/llm-context-trim)**<br><sub>Layered context trimming (system → pinned → last 8 turns → rolling summary → drop) with a three-table cost ledger and independent reconciliation.</sub> | `>2%` mismatch alert · Redis-cached summaries · idempotent reruns |

### How I work

- **Hand-written first.** I implemented the same ReAct agent three ways — raw loop, LangGraph, Dify — before deciding which parts I actually want a framework to own.
- **Eval before release.** An agent without a gate is a draft: success rate, rounds, timeout rate and trace coverage all get numbers.
- **Separate the metrics.** TTFT is not total latency, server-side is not client-side, and results from different configs never get compared side by side.

### Elsewhere

<sub>`ReAct-Agent-3-Ways`</sub> one agent, three stacks · <sub>`SSE_rag_chatbot`</sub> streaming chat with a hand-rolled retriever · <sub>`CPP-basic`</sub> C++ practice

### Languages

<p align="center">
  <img width="460" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Xenithor&layout=compact&hide_border=true&langs_count=4&hide=Makefile,Shell&title_color=0969DA&text_color=57606A&bg_color=FFFFFF" alt="Languages I write" />
</p>

<p align="center">
  <sub>Undergrad in software engineering · looking for an internship in AI application development or C++ backend<br/>
  Reach me on <a href="https://github.com/Xenithor">GitHub</a></sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=E6EDF3&height=90&section=footer" width="100%" alt="" />
