### Hi, I'm Zhanxin Chen (陈展昕)

**AI / Agent Systems Engineer** · Information & Computing Science @ NUIST (`'27`) · Nanjing, China

I build **verifiable autonomous agent systems** — because long-horizon agents fail when you trust their self-reported completion. My work focuses on externalizing truth into append-only event logs, deterministic verification gates, and structured domain engines.

---

### What I'm Working On

- **Agent Governance & Runtime Boundaries**: replacing LLM self-attestation with mechanical pre-execution gates (`allow | deny | unmeasured`), independent acceptance re-runs, and red-green mutation checks.
- **Memory & Context Engineering**: append-only event spines (`M0`) + git-backed entity pages (`M1–M6`) with read-only SQLite projections and git-freshness-indexed repo experience recall.
- **Deterministic Core + LLM Vertical Systems**: isolating regulatory calculations, standards databases, and coordinate-level provenance in deterministic Python while constraining LLMs to structured prose.

---

### Selected Systems

| Project | Focus | Engineering Signal |
| :--- | :--- | :--- |
| [**dsh-secretary**](https://github.com/CovD831/dsh-secretary) | Autonomous Coding Agent & Governance Harness | `224` TS modules, `90` test suites · `M0–M6` event spine, 3-state `scope.stage` gates, zero-exec coordinator, PixiJS v8 2:1 isometric office |
| [**dsh-agent-teams**](https://github.com/CovD831/dsh-agent-teams) | Evidence-Governed Multi-Agent Teams (`133` commits) | `16` mechanical gates, `58` test files / `816` cases, R5 red-green & mutation verification, caught `571` gate violations in live runs |
| [**AutoResearch**](https://github.com/CovD831/AutoResearch) | Evidence-Bounded Multi-Agent Research Workflow (`134` commits) | `5`-agent LangGraph pipeline with deterministic gate services & gap-honest drafting |
| [**AI-Work-Control-Plane**](https://github.com/CovD831/AI-Work-Control-Plane) | Long-Horizon Coding Agent Control Plane | Externalized task state machine, evidence logging, approval gates & recovery |
| [**repo-experience-layer**](https://github.com/CovD831/repo-experience-layer) | Passive Repository Experience Layer | Git-freshness-indexed exploration signals, pitfall recall & context budget control |
| **ohs-report** *(Private — scrubbing client data for public release)* | Deterministic-First EHS / OHS Evaluation Engine | `SSOT` `CanonicalProjectGraph`, `860` standards / `81,125` clauses KB, coordinate-level `TracedValue` provenance & automated Word export |

---

### Stack

- **Languages**: Python (primary), TypeScript / Node.js, SQL (SQLite / FTS5), Shell
- **Systems & AI**: Multi-Agent Orchestration, LangGraph, Verification Gates & Evals, FastAPI, Pydantic v2, Git Worktrees, Docker
- **UI & Visualization**: React, Vite, PixiJS v8, Tailwind CSS
