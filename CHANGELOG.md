# Changelog

## 0.1.0 — Initial Claude port

Ported from the Antigravity/Gemini Conductor extension (v0.4.1) and the Crescendo
agent template (CRESCENDO.md v3.1.0, template SHA `94e83e3`), using the local
working copy as the source of truth where it had drifted ahead of the packaged
extension.

### Adaptations (Antigravity → Claude)

- **Tool names remapped** in every skill: `write_file`→Write, `replace`→Edit,
  `run_shell_command`→Bash, `ask_user`/`ask_question`→AskUserQuestion,
  `{{args}}`→`$ARGUMENTS`, `enter/exit_plan_mode`→Claude Plan Mode,
  `invoke_subagent`→the Task tool.
- **Context file** `GEMINI.md` → `CLAUDE.md` (auto-loaded at project root),
  merging the 43 directives, the Universal File Resolution Protocol, and the
  Maestro bootstrap.
- **Subagents**: `research`/`self` and Antigravity dispatch → three explicit
  Claude subagents (`maestro`, `scribe`, `adversarial-reviewer`) invoked via the
  Task tool. Model routing now uses Claude models and can be *enforced* (the Task
  tool accepts a `model` parameter).
- **Skill packaging**: the six Conductor verbs, `crescendo-init`,
  `conductor-worktree-hitl`, and `using-git-worktrees` are shipped as
  `skills/*/SKILL.md`. `conductor-newTrack` renamed to `conductor-new-track`
  (kebab-case).
- **Write-gating**: Antigravity `policies/conductor.toml` plan-mode gate → Claude
  Plan Mode + a `.claude/settings.json` permission scheme in the template.
- **Cross-platform engine**: the Windows-only PowerShell `justfile` isolation
  logic (`icacls`, `Copy-Item`) moved into `conductor/bin/init_worktree.py`,
  which enforces read-only conductor copies via NTFS ACLs on Windows and `chmod`
  on macOS/Linux. All `just` targets now delegate to Python and run on any OS.
- **GHI HITL retained**: the GitHub-Issues human-in-the-loop loop
  (`poll_ghi_questions.py`, `inject-ghi`) is kept as-is — it uses the `gh` CLI,
  which is cross-platform.
- **Genericized**: all Irongate-specific content removed (product/tracks emptied
  to placeholders, oracle filenames and the origin anecdote dropped from the
  guardrails).

### Not ported (native Claude equivalents recommended instead)

- `gemini-superpowers` (18 skills) → use the native **Superpowers** plugin.
- `google-workspace-cli` (70+) → use native Google Workspace MCP connectors.
- Most of `palladius-common-commands` → Google-internal; skipped.
- GCP/BigQuery standalone skills → port on demand.

See `MIGRATION-GUIDE.md` in the delivery for details.
