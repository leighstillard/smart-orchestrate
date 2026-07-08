# smart-orchestrate

A [Claude Code](https://claude.com/claude-code) skill for **two-model orchestration**: Claude is the brain (plans, reviews, gates), Codex GPT-5.5 (xhigh reasoning, fast tier) is the arms (writes the code). Claude never writes implementation code; Codex never makes user-facing decisions alone. Most token-heavy generation runs on the ChatGPT/Codex plan, typically saving 50%+ of Claude tokens.

## Modes

| Mode | Invocation | Pattern |
|------|-----------|---------|
| **Orchestrate** (default) | `/smart-orchestrate <task>` | Claude decomposes and briefs up front; Codex implements; Claude reviews and gates. Top-down. |
| **Advisor** | `/smart-orchestrate advisor <task>` | Codex drives end-to-end and escalates to Claude only when stuck. Bottom-up — Anthropic's advisor strategy, with Codex as executor and Claude as advisor. |
| **Plan-only** | `/smart-orchestrate plan <task>` | Produce the brief and stop, so you can inspect or edit it before delegation. |

**Choosing a mode.** Orchestrate suits architecturally significant work (new services, schema changes, ADR-constrained changes) where up-front decomposition pays off. Advisor suits well-bounded tasks (bug fixes, refactors within an existing pattern, mechanical sweeps) where decomposition is overhead and frontier reasoning is only needed at occasional decision points. Advisor is cheaper in Claude tokens because Claude is consulted only at escalation points, not on every diff.

## How it works

Both modes run as a **goal loop, not a checklist** — the same engine that makes `/ship` reliable. Each mode states a single goal and a set of **invariants** (preconditions, not steps); if any is unmet, meeting it becomes the next action. The loop is honest because:

- **Evidence, not assertion** — an invariant is met only with a *retrieved* diff or the output of a command *Claude* ran. "Codex says it's done" is never evidence.
- **Self-healing order** — a fresh Codex diff re-opens the review/verify invariants automatically.
- **Escalate, don't waive** — declaring the goal met with an unmet invariant is the one prohibited move.

## Requirements

- **Claude Code** with the skill installed.
- **Codex CLI + companion runtime** (the [`codex` Claude Code plugin](https://claude.com/claude-code) and its `codex-rescue` agent) for delegating execution. A ChatGPT plan backs Codex GPT-5.5.
- Optional statusline integration reads a local Codex rate-limit cache (`/tmp/codex-rl-cache.json`) to show remaining budget before each dispatch.

If Codex is unavailable, the skill falls back to a Sonnet subagent as executor (Claude still reviews and verifies) or asks the user before implementing directly.

## Install

Copy the skill into your Claude Code skills directory:

```bash
cp -r skills/smart-orchestrate ~/.claude/skills/smart-orchestrate
```

Then invoke it in Claude Code with `/smart-orchestrate <task>`.

## Layout

```
skills/smart-orchestrate/SKILL.md   # the skill itself (invariants, templates, delegation mechanics)
README.md                           # this file
```

The `SKILL.md` carries the full detail: role definitions, invariant sets, the Orchestrate brief template, the correction-loop template, delegation mechanics (effort/model/result-retrieval), the direct-`codex exec` escape hatch for when the companion sandbox blocks, and the hard rules.
