# conductor-crescendo

A Claude plugin for **spec-driven, multi-agent orchestration**, ported from the
Antigravity/Gemini **Conductor** extension and **Crescendo** agent template.

It gives Claude two layers:

1. **Conductor** — a track/spec/plan workflow: scaffold a project, break work into
   *tracks*, write specs and phased plans, implement them under a TDD workflow,
   run an adversarial code review, and revert or report status. State lives in
   markdown with `[ ]/[~]/[x]` checkboxes and git commits.
2. **Crescendo** — a parallel, domain-agnostic coordinator. **Maestro** reads a
   domain `profile.json`, dispatches role-based subagents into isolated git
   worktrees, runs deterministic quality gates + claims cross-validation, and
   merges validated work. **Score** (Scribe) logs everything; an
   **adversarial-reviewer** loops to zero findings.

Works in the Claude desktop app, the Claude for VS Code extension, and the
`claude` CLI.

---

## What's inside

### Skills (9)

| Skill | Purpose |
|-------|---------|
| `conductor-setup` | Scaffolds the Conductor environment (product/tech-stack/workflow docs, style guides, first track) |
| `conductor-new-track` | Plans a track: generates a spec and a phased implementation plan |
| `conductor-implement` | Executes a track's plan under the project's workflow (TDD, commits, doc sync) |
| `conductor-review` | Principal-engineer code review against guidelines, plan, and tests |
| `conductor-revert` | Git-aware revert of a track, phase, or task |
| `conductor-status` | Progress dashboard across all tracks |
| `crescendo-init` | Bootstraps a new Crescendo project from the template repo |
| `conductor-worktree-hitl` | Parallel execution + human-in-the-loop questions via GitHub Issues |
| `using-git-worktrees` | Isolated git worktree setup and lifecycle |

### Agents (3)

| Agent | Role |
|-------|------|
| `maestro` | The Crescendo Coordinator — dispatches subagents, runs gates, resolves conflicts, merges |
| `scribe` | **Score** — continuous forensic logger of every run |
| `adversarial-reviewer` | Adversarial QA loop that converges to zero findings before "done" |

### MCP

| Server | Use |
|--------|-----|
| `github` | **Optional.** Extra GitHub API tools for Maestro. Not load-bearing — see note below. |

> **How Crescendo actually talks to GitHub.** The engine's GitHub work — GHI
> human-in-the-loop (`poll_ghi_questions.py`, `inject-ghi`), integration pushes, and
> `gh pr create` — runs through the **`gh` CLI**, not this MCP. Authenticate `gh` via
> a project-local `GH_TOKEN` in `.env` (see the template's setup); that isolates
> Crescendo's GitHub identity from any other account you use in parallel. The bundled
> `github` MCP is a convenience only, and note that env-var expansion in a plugin's
> `.mcp.json` is currently affected by a known Claude Code bug
> ([#9427](https://github.com/anthropics/claude-code/issues/9427)), so it may not pick
> up the token — you don't need it for Crescendo to work.

---

## Install

**As its own marketplace (recommended):**
```bash
claude plugin marketplace add HackubatorLLC/conductor-crescendo
claude plugin install conductor-crescendo@crescendo-marketplace
```

**Local, from a clone:**
```bash
claude plugin marketplace add /path/to/conductor-crescendo
claude plugin install conductor-crescendo@crescendo-marketplace
```

In the desktop app / VS Code extension, install the `.plugin` bundle from the
plugins UI (or use the commands above in an embedded terminal).

---

## Configuration — GitHub identity

Crescendo authenticates to GitHub as a **project-local identity** that stays isolated
from any other GitHub account you're logged into elsewhere. `conductor-setup` prompts
for a token and wires this up for you; the mechanism:

- A Personal Access Token is stored as `GH_TOKEN` in the project's git-ignored `.env`.
  `gh` honors `GH_TOKEN` and it **takes precedence over `gh auth login` without
  modifying it** — so your other account keeps working in parallel, untouched.
- `just` targets auto-load `.env`, and the `gh`-based bin scripts load it themselves,
  so the token reaches `gh` in any host (desktop app, VS Code, CLI) — no per-session
  `export` to remember.
- `git push` uses a **repo-local** credential helper
  (`git config --local credential."https://github.com".helper "!gh auth git-credential"`),
  so pushes authenticate as the same identity without touching global git config.

Never run `gh auth login` for a Crescendo project — it changes the machine-global
account. Verify the active identity any time with `just gh-whoami`.

---

## Usage

The Conductor skills are self-contained and can be used in any repo:

- "Set up Conductor in this project" → `conductor-setup`
- "Create a new track for &lt;feature&gt;" → `conductor-new-track`
- "Implement track &lt;id&gt;" → `conductor-implement`
- "Review the current track" → `conductor-review`
- "What's the project status?" → `conductor-status`
- "Revert track &lt;id&gt;" → `conductor-revert`

For the full parallel Crescendo experience (Maestro + worktrees + gates), start
from the **[`crescendo-agent-template-claude`](https://github.com/HackubatorLLC/crescendo-agent-template-claude)**
repository, which ships the `conductor/` engine (`bin/`, `profiles/`, `schemas/`),
a cross-platform `justfile`, `CLAUDE.md`, and `CRESCENDO.md`. Bootstrap a new
project with the `crescendo-init` skill (defaults to the `HackubatorLLC` org).

---

## Provenance

Ported from a Gemini/Antigravity setup. Original sources: the **Conductor**
gemini-cli extension (track workflow), **palladius-common-commands**
(`conductor-worktree-hitl`), and **gemini-superpowers** (`using-git-worktrees`).
Each skill records its origin in `_upstream_source` / `_upstream_version`
frontmatter. See [`CHANGELOG.md`](./CHANGELOG.md) for the full adaptation notes.

---

## Acknowledgments

This plugin stands on the shoulders of an open-source community:

| Contributor | Contribution | Link |
|-------------|--------------|------|
| Riccardo Carlesso (@palladius) | Original "Crescendo of Agents" series, `conductor-worktree-hitl` skill, Conductor++ architecture | [Blog (Part 2)](https://ricc.rocks/en/posts/technology/2026-06-16-crescendo-of-agents-part-2/) |
| Keith | Conductor extension — the track/task orchestration framework | [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) |
| Barrett Storck | `gemini-superpowers` plugin (`using-git-worktrees` skill) | [barretstorck/gemini-superpowers](https://github.com/barretstorck/gemini-superpowers) |
| Richard Seroter | Parallel subagent dispatch pattern | [seroter.com](https://seroter.com/2026/06/01/one-prompt-four-subagents-and-ninety-seconds-to-get-a-working-app/) |
| Paul (AI Positive) | "State on Disk" persistence pattern | [AI Positive Substack](https://aipositive.substack.com/p/how-i-turned-gemini-cli-into-a-multi) |

See [NOTICE](./NOTICE) for the required attribution notices.

---

## License

Copyright 2026 Hackubator LLC

Licensed under the Apache License, Version 2.0 (the "License"); you may not use
this file except in compliance with the License. You may obtain a copy of the
License at http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. See the [LICENSE](./LICENSE)
file for the full text and the [NOTICE](./NOTICE) file for required attribution
notices.
