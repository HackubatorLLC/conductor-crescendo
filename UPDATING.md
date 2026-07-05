# Installing & updating Crescendo everywhere

Every command below is complete and paste-as-is. None depend on your current
folder. Run them in any terminal (PowerShell, etc.).

---

## Mental model (read once)

- **One source of truth:** the GitHub repos under `HackubatorLLC`.
- **Three surfaces:** the `claude` CLI, the VS Code extension, the desktop app.
  - The **CLI and VS Code share one config** (`~/.claude`) — install/update once, both get it.
  - The **desktop app is separate** — do it in its Plugins panel.
- Each plugin repo is **its own marketplace**, so you register/refresh each one by name.

| Plugin (repo) | Marketplace name |
|---|---|
| `conductor-crescendo` | `crescendo-marketplace` |
| `gcp-data-engineering` | `gcp-data-engineering-marketplace` |

> Rule of thumb: if a command says **"marketplace not found"** or **"plugin not
> found"**, that surface hasn't installed it yet — use the **Install** commands,
> not the **Update** commands.

---

## A. First-time install

### CLI + VS Code (covers both)

conductor-crescendo:
```
claude plugin marketplace add HackubatorLLC/conductor-crescendo
claude plugin install conductor-crescendo@crescendo-marketplace
```

gcp-data-engineering:
```
claude plugin marketplace add HackubatorLLC/gcp-data-engineering
claude plugin install gcp-data-engineering@gcp-data-engineering-marketplace
```

Then reload VS Code (Command Palette → **Reload Window**). Confirm with:
```
claude plugin list
```

### Desktop app

Open **Settings → Plugins → `Add ▾` → Add marketplace**, paste the repo, confirm,
then install the plugin it surfaces:
- `HackubatorLLC/conductor-crescendo`
- `HackubatorLLC/gcp-data-engineering`

---

## B. Update after you push a new version

### Step 1 — in the repo (once per change)

Bump `version` in `.claude-plugin/plugin.json` (e.g. `0.1.1` → `0.1.2`) — this is
what makes the surfaces detect an update — then:
```
git add -A
git commit -m "your message"
git push
```

### Step 2 — CLI + VS Code (covers both)

conductor-crescendo:
```
claude plugin marketplace update crescendo-marketplace
claude plugin update conductor-crescendo@crescendo-marketplace
```

gcp-data-engineering:
```
claude plugin marketplace update gcp-data-engineering-marketplace
claude plugin update gcp-data-engineering@gcp-data-engineering-marketplace
```

Each block is **two separate commands**: line 1 re-fetches the marketplace catalog
from GitHub; line 2 applies the new version to the installed plugin. Then restart
Claude / reload the VS Code window. Confirm with `claude plugin list`.

> Guaranteed fallback (if `update` misbehaves) — reinstall pulls whatever the
> refreshed marketplace has:
> ```
> claude plugin uninstall conductor-crescendo
> claude plugin install conductor-crescendo@crescendo-marketplace
> ```
> (swap in `gcp-data-engineering` / `gcp-data-engineering-marketplace` for the other plugin.)

### Step 3 — desktop app

Open **Settings → Plugins**. The marketplace re-pulls the latest when the panel
loads; if a plugin shows an **Update** control, click it.

---
