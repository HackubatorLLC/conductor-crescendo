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

## What's inside

| Component | Items |
|---|---|
| Skills | `conductor-setup`, `conductor-new-track`, `conductor-implement`, `conductor-review`, `conductor-revert`, `conductor-status`, `crescendo-init`, `conductor-worktree-hitl`, `using-git-worktrees` |
| Agents | `maestro`, `scribe`, `adversarial-reviewer` |
| MCP | `github` (for GHI human-in-the-loop and PRs) |

## Install

**As its own marketplace (recommended):**

```bash
# Point Claude at this repo, then install the plugin
claude plugin marketplace add <your-org>/conductor-crescendo
claude plugin install conductor-crescendo@crescendo-marketplace
```

**Local, from a clone:**

```bash
claude plugin marketplace add /path/to/conductor-crescendo
claude plugin install conductor-crescendo@crescendo-marketplace
```

In the desktop app / VS Code extension, install the `.plugin` bundle from the
plugins UI (or use the commands above in an embedded terminal).

## Configuration

The `github` MCP server reads a token from the environment — **never hardcode it**:

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx   # a fresh, least-privilege token
```

## Usage

The Conductor skills are self-contained and can be used in any repo:

- "Set up Conductor in this project" → `conductor-setup`
- "Create a new track for <feature>" → `conductor-new-track`
- "Implement track <id>" → `conductor-implement`
- "Review the current track" → `conductor-review`
- "What's the project status?" → `conductor-status`
- "Revert track <id>" → `conductor-revert`

For the full parallel Crescendo experience (Maestro + worktrees + gates), start
from the **`crescendo-agent-template-claude`** repository, which ships the
`conductor/` engine (`bin/`, `profiles/`, `schemas/`), a cross-platform
`justfile`, `CLAUDE.md`, and `CRESCENDO.md`. Bootstrap a new project with the
`crescendo-init` skill.

## Provenance

Ported from a Gemini/Antigravity setup. Original sources: the **Conductor**
gemini-cli extension (track workflow), **palladius-common-commands**
(`conductor-worktree-hitl`), and **gemini-superpowers** (`using-git-worktrees`).
Each skill records its origin in `_upstream_source` / `_upstream_version`
frontmatter. See `CHANGELOG.md` for the adaptation notes.
