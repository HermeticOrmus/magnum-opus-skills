<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_philosopher_stone.gif" alt="Magnum Opus Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Magnum Opus Skills</h1>

<p align="center">
  <em>A CLAUDE.md for the seven-stage Magnum Opus engineering workflow — Calcination, Dissolution, Separation, Conjunction, Fermentation, Distillation, Coagulation. Alchemy applied to software.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/magnum-opus-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/magnum-opus-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/magnum-opus-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/magnum-opus-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/magnum-opus-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/magnum-opus-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

**Install in one line:** see [Install](#install).

> **A single `CLAUDE.md` for the seven-stage Magnum Opus engineering workflow. Alchemy applied to software project transformation.**

> *"Solve et coagula."* — Dissolve and coagulate.

## The seven stages

| # | Stage | Operation |
|---|---|---|
| 1 | Calcination 🜂 | Burn what doesn't serve |
| 2 | Dissolution 🜄 | Let understanding flow |
| 3 | Separation 🜁 | Gold from dross |
| 4 | Conjunction ☌ | Unite opposites |
| 5 | Fermentation 🜅 | Trial by failure |
| 6 | Distillation ⊚ | Refine to wisdom |
| 7 | Coagulation 🜍 | Crystallize into form |

The pipeline alternates dissolving (1-3: tear apart the existing form) and coagulating (4-7: build the new form).

Full content: [`CLAUDE.md`](CLAUDE.md).

## When to run the full pipeline

- Project transformation (substantial change in direction)
- Codebase that has accumulated 12+ months of accretion
- Post-acquisition integration
- Major version cuts (v1 → v2 with real changes)
- Strategic pivots that change the project's purpose

## When NOT to run the full pipeline

- Feature work
- Bug fixes
- Routine refactoring

Use individual standalone stages instead. The full pipeline is a transformation discipline, not a maintenance one.

## Individual stages (standalone)

Each stage is also a standalone repo with its own focused CLAUDE.md:

- [`calcinate-skills`](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1

The other six stages (`dissolve`, `separate`, `conjoin`, `ferment`, `distill`, `coagulate`) currently live as Claude Code skills in `~/.claude/skills/` and as the existing slash commands. Future repos may package them individually.

## Install

One line, from a shell. It adds this repo as a plugin marketplace and installs the plugin (Claude Code 2.1.292 or later):

```bash
claude plugin install magnum-opus-skills --marketplace HermeticOrmus/magnum-opus-skills
```

The same in two steps:

```bash
claude plugin marketplace add HermeticOrmus/magnum-opus-skills
claude plugin install magnum-opus-skills@magnum-opus-skills
```

Check what it loaded. The component inventory reads `Skills (1)  magnum-opus`; in a session the skill is `/magnum-opus-skills:magnum-opus`:

```bash
claude plugin details magnum-opus-skills
```

### Manual copy (fallback)

The skill, copied by hand:

```bash
git clone https://github.com/HermeticOrmus/magnum-opus-skills.git
mkdir -p ~/.claude/skills && cp -r magnum-opus-skills/skills/magnum-opus ~/.claude/skills/
```

Or only the `CLAUDE.md`, in your project root:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/magnum-opus-skills/main/CLAUDE.md
```

Or as a [Cursor rule](.cursor/rules/magnum-opus.mdc).

## Why alchemy

The seven stages aren't mystical decoration. They're a tested decomposition of fundamental transformation, refined over centuries of alchemical practice. The framework holds because it describes real properties of transformation, regardless of the source.

If you want the philosophical foundation: [`hermetic-laws-skills`](https://github.com/HermeticOrmus/hermetic-laws-skills).

## See also

- [`calcinate-skills`](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 standalone
- [`hermetic-laws-skills`](https://github.com/HermeticOrmus/hermetic-laws-skills) — the seven Hermetic Principles
- [`riper-workflow-skills`](https://github.com/HermeticOrmus/riper-workflow-skills) — a tactical workflow (within stages)
- [`six-day-cycle-skills`](https://github.com/HermeticOrmus/six-day-cycle-skills) — shipping cadence

## License

MIT.

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [six-day-cycle-skills](https://github.com/HermeticOrmus/six-day-cycle-skills) — Sustainable shipping cadence with mandatory rest
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [calcinate-skills](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 of the Magnum Opus (burn project bloat)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [setup-env-skills](https://github.com/HermeticOrmus/setup-env-skills) — Set up a project's development environment
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
