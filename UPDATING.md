# Updating Crescendo everywhere

## The mental model (read once)

There is **one source of truth**: the GitHub repos under `HackubatorLLC`
(`conductor-crescendo`, `gcp-data-engineering`, `crescendo-agent-template-claude`).

**Three Claude surfaces** consume it through **two config stores**:

| Surface | Config store | Notes |
|---|---|---|
| `claude` CLI | `~/.claude/` | shared with VS Code |
| VS Code extension | `~/.claude/` | **same store as the CLI** — one refresh covers both |
| Desktop app | its own store | separate; refresh in its Plugins panel |

All three are now **marketplace-backed** (pointed at the GitHub repos), so updating
everywhere is: **push once → refresh each store.** No more bundle files.

---

## The update workflow

### Step 1 — change + version bump + push  (do this in the repo)

1. Make your edits.
2. **Bump the version** in `.claude-plugin/plugin.json` (e.g. `0.1.0` → `0.1.1`).
   *This is what makes the surfaces detect an update.* Skipping it can make
   `plugin update` think nothing changed.
3. Commit and push:
   ```
   git add -A
   git commit -m "…"
   git push
   ```

### Step 2 — refresh the CLI + VS Code  (one step, covers both)

```powershell
claude plugin marketplace update crescendo-marketplace
claude plugin update conductor-crescendo
```
For the GCP plugin:
```powershell
claude plugin marketplace update gcp-data-engineering-marketplace
claude plugin update gcp-data-engineering
```
Then in VS Code: Command Palette (Ctrl+Shift+P) → **Reload Window** to pick it up.

> Always-works fallback (ignores version numbers): uninstall then reinstall, e.g.
> `claude plugin uninstall conductor-crescendo` then
> `claude plugin install conductor-crescendo@crescendo-marketplace`.

### Step 3 — refresh the desktop app

Open **Settings → Plugins**. The marketplace you added re-pulls the latest when the
panel loads. If a plugin shows an **Update** control, click it. If it looks stale,
remove the plugin and re-add it from its marketplace (`Add ▾ → Add marketplace`).

---

## Marketplace names (needed for the commands above)

| Plugin | Marketplace name | Add command (first time / re-add) |
|---|---|---|
| `conductor-crescendo` | `crescendo-marketplace` | `claude plugin marketplace add HackubatorLLC/conductor-crescendo` |
| `gcp-data-engineering` | `gcp-data-engineering-marketplace` | `claude plugin marketplace add HackubatorLLC/gcp-data-engineering` |

---

## The template repo is different

`crescendo-agent-template-claude` is **not a plugin** — it's a scaffold cloned
per project. "Updating" it just means new projects created from it (via
`crescendo-init` or `gh repo create --template`) automatically get the latest.
An existing project only needs the newest engine if you choose to `git pull` it in
— which is rare.

---

## TL;DR

1. Edit → **bump `version` in plugin.json** → `git push`.
2. CLI+VS Code: `claude plugin marketplace update <marketplace>` → `claude plugin update <plugin>` → Reload VS Code window.
3. Desktop: open Settings → Plugins (it re-pulls) or click Update.
