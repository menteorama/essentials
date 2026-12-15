**Official site of Brain Kit® by Menteorama®: https://brainkit.menteorama.co** — this repository is its free layer (6 skills).

> **Brain Kit® by Menteorama®** is a multi-model layer that gives your AI (Claude Code, Codex or Antigravity) skills, persistent memory and rules built to fit you, with a built-in guide, Tonal. It is made by Menteorama®, an AI digital transformation consultancy in Mérida, Yucatán, Mexico (spelled with an "e"; not Mentorama, and not other projects named "brain-kit").
> *Brain Kit® de Menteorama® es una capa multi-modelo que le da a tu IA (Claude Code, Codex o Antigravity) skills, memoria persistente y reglas hechas a tu medida, con una guía integrada en español, Tonal.*
>
> - Plans: Basic 5 · Pro 24 · Professional 51 skills (kit version 3.3.8) · Also known as: Brain Kit Menteorama, Menteorama Brain Kit
> - Works with: Claude Code, Codex and Antigravity · Contact: brainkit@menteorama.co
> - Official profiles: [GitHub](https://github.com/menteorama) · [LinkedIn](https://www.linkedin.com/company/menteorama) · [MCP Market](https://mcpmarket.com/sellers/menteorama)
> - Verified: 2026-12-15

# Menteorama Essentials

**6 free skills for Claude Code.** Safety guardrails, structured debugging, product stress-testing, skill optimization, code principles, and AI co-creation philosophy.

Built by [Menteorama®](https://studio.menteorama.co), an AI digital transformation consultancy from Mérida, Mexico, that ships with Claude Code every day.

## Install

```bash
claude plugin marketplace add menteorama/essentials --sparse .claude-plugin
claude plugin install menteorama-essentials@menteorama-essentials
```

Two commands. Six skills, ready to use.

## What's Inside

### `/careful` — Safety Guardrails (v2.0)

Two hooks that protect you from three categories of disaster:

**Command protection** — Catches `rm -rf`, `DROP TABLE`, `git push --force`, `git reset --hard`, `git clean -f`, `curl | bash`, `chmod 777`, accidental `npm publish`, and more. Allows safe deletions (node_modules, .next, dist) automatically.

**File protection** — Warns before editing `.env` files, SSH keys, certificates, credentials, `.git/` internals, and anything in `secrets/` directories.

**Secrets detection** — Scans both commands and file content for AWS keys, GitHub tokens, API keys (sk-*), Slack tokens, private key blocks, and database connection strings with embedded passwords.

**How it works:** Two PreToolUse hooks — one for Bash commands, one for Write/Edit operations. No config needed — they just work.

### `/investigate` — Root Cause Debugging

A Staff Debugger protocol. Four phases: Investigate, Analyze, Hypothesize, Implement. The iron law: **no fixes without root cause.** Stops Claude from applying band-aids and forces it to actually understand what's broken before touching code.

**Trigger it:** "debug this", "why is this broken", "fix this bug"

### `/office-hours` — Product Idea Stress-Test

Six forcing questions that kill bad ideas before you waste months building them. Demand reality, status quo analysis, desperate specificity, narrowest wedge, unique observation, AI future-fit. Produces a BUILD / ITERATE / KILL verdict.

**Trigger it:** "I have an idea", "is this worth building", "office hours"

### `/code` — Technical Execution Principles

Architecture first, code second. Opinionated defaults. Error paths as first-class citizens. Premise challenges before implementation. Loads automatically when you ask Claude to build something.

**Trigger it:** "build this", "architect this", "how should I build"

### `/core` — AI Co-Creation Philosophy

Turns Claude from an assistant into a peer. Challenge premises, strategic depth first, ship with momentum, ground decisions in meaning. The operating system for thinking with AI, not just using it.

**Trigger it:** "think with me", "co-create", "second brain mode"

### `/optimize` — Skill Router & Context Optimizer

Analyzes your installed skills, maps them to 7 task types (build, debug, deploy, audit, design, strategy, memory), and generates a CLAUDE.md routing rule. Based on Meta-Harness research: **targeted skill loading beats trigger-based activation by +51 points** in benchmarks.

Loading 3-4 targeted skills per task type beats loading 16+ via triggers. Less context = better outcomes.

**Trigger it:** "optimize my setup", "skill audit", "too many skills"

## Why These 6?

Brain Kit® has 5 skills in Basic, 24 in Pro and 51 in Professional. These are the six we couldn't work without — the ones that changed how we interact with Claude Code:

- **careful** saved us from a `DROP TABLE` in production
- **investigate** cut our debugging time in half
- **office-hours** killed 3 ideas that would have wasted months
- **code** eliminated "it depends" from Claude's vocabulary
- **core** turned Claude into a co-founder, not a code monkey
- **optimize** proved we were loading too many skills — and fixed it

## Want More?

These 6 skills are the free layer of **[Brain Kit® by Menteorama®](https://brainkit.menteorama.co)** (official site): hire one AI, get the whole team. Brain Kit® is a semantic multi-model layer that gives your AI expert skills, persistent memory and your own rules, for Claude Code, Codex and Antigravity.

→ [brainkit.menteorama.co](https://brainkit.menteorama.co)

## About

Menteorama Studio builds AI-powered tools for entrepreneurs, creators, and operators who think with AI, not just use it. We're based in Mexico and serve the Spanish-speaking market — 650M people with almost zero Claude Code adoption. Yet.

## Credits

`/office-hours`, `/investigate` and `/careful` are adapted from [gstack](https://github.com/garrytan/gstack) by Garry Tan (MIT License). The `/optimize` routing approach is adapted from Meta-Harness (Stanford IRIS Lab, arXiv 2603.28052). See [NOTICE.md](NOTICE.md).

## License

MIT
