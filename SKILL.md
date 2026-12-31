---
name: k-project
description: >
  KπX project initialization — naming conventions (kebab/snake), Python (uv init --package)
  and TypeScript (bun init) setup, pyproject.toml + config.py + config.ts templates,
  AGENTS.md (repo root) context file, architecture philosophy (non-monolithic, plain config.py/ts,
  no hardcoding), Service/Lib vs Pipeline R&D archetypes. Load when creating or initializing any project, setting up pyproject.toml,
  config.py/config.ts, or applying the KπX project structure.
license: private
metadata:
  author: KpihX
allowed-tools: Bash(*), "*"
---

# KπX — Project Initialization

> **Related skills:** `k-git` (push, remotes, Makefiles — load for any git operation) · `k-final` (**mandatory** when closing a project workstream — full checklist: tests, hygiene, docs, push, CI, deploy logs, install, publish) · `k-docker` (load if project will be deployed on homelab) · `k-git-pages` (load if project needs a Docsify docs site) · `k-node` (Node/bun runtime versions, npm global tools, fnm management)
> **Templates:** inspiration and baseline — adapt freely to project specifics; never follow blindly.
> **Concrete examples:** `assets/config.py` in this skill is the source of truth. `assets/pyproject.toml` was **deleted 2026-10-01 (pyproject sovereignty, see Project Init below)**: a pyproject is NEVER hand-written and NEVER copied from a template; uv creates it (`uv init --package`) and uv owns its dependencies. External repos that referenced them via local symlinks (techskills/𝛱/TechSkills `templates/`) were **unplugged 2026-08-15** — they now reference the gitlab URL `https://gitlab.com/kpihx-labs/agents/-/blob/main/skills/k-project/assets/<file>` instead. Browse via `ls` or `k-qmd`.

## Project Archetypes

Two archetypes, same tooling backbone (`uv`, `Makefile`, `AGENTS.md`, `k-git` hooks) — pick one at init, don't blend:

| | **Service / Lib** (default, this file) | **Pipeline R&D** (→ `references/pipeline-archetype.md`) |
|---|---|---|
| Shape | One package, CLI or long-running service | `src/` = thin CLI shell · `libs/` = domain-grouped reusable code, zero business constants |
| Config | `config.py`/`config.ts`, plain constants/dataclass | Same, plus frozen dataclasses for run parameters |
| Non-code assets | None by default, or ad-hoc | `assets/{inputs,results,weights}/` — see reference |
| Multi-stage scripts | Not applicable | `step_NN_<name>` naming (module names can't start with a digit) |
| Scratch area | `tmp/` if needed, no fixed shape | `tmp/` with a fixed small root — see reference |
| Heavy asset sync (network drive, NVMe mirror, Windows↔Linux) | Not applicable | → `k-rclone` → `references/mnt-sync.md` |

Load `references/pipeline-archetype.md` when the project is an R&D/ML pipeline (multi-stage, uv workspace with mutually exclusive `cpu`/`xpu`/`cuda` torch extras per the lab philosophy, heavy local data). Everything else in this file (naming, Makefile, config, git hooks) applies to **both** archetypes unchanged.

## Naming Conventions

| Scope | Style | Example |
|-------|-------|---------|
| Project / repo / CLI binary | lowercase `kebab-case` `-` (`-report`/`-presentation` for docs/decks; routing & topics → `k-git`) | `my-tool`, `k-agent` |
| Module / folder / Python package | `snake_case` `_` | `my_tool`, `k_ai` |
| PyPI / npm package name | `kebab-case` (same as repo) | `acme-ai` |
| Script file — executable (shell) | `kebab-case` `-` | `scripts/install-hooks.sh` |
| Script file — sourced lib/guard (shell) | `snake_case` `_` | `link_basic_guard.sh` |
| Python module/package file (imported) | `snake_case` `_` — mandatory (`import foo-bar` = SyntaxError) | `config.py`, `check_skills/` |

> Kernel-wide file-naming rule (executable vs sourced vs imported): `rules/file-governance.md` → Naming Convention. In-repo canonical examples: `.agents/scripts/check-links.sh` / `.agents/scripts/link_basic_guard.sh`.

**Name conflict resolution** (PyPI / npm name taken — applies ONLY to KπX-owned projects):

1. `k-<name>` — first attempt
2. `k-<name>-x` — second attempt
3. `<name>-kpihx` — fallback

**Scope:** This naming convention applies **exclusively** to KπX's own publishable projects (skills published on registries, CLI tools, libraries on PyPI/npm). It does NOT apply to:
- Third-party tool wrappers (keep their native name, e.g. `hermes`, `gcloud`, `ollama`)
- Symlinks or aliases in `~/.local/bin/` (use the tool's original binary name)
- Configuration proxies or profile scripts for existing tools (e.g., `gws` profile aliases are internal to `k-google`, not published)

`pyproject.toml` decouples PyPI name from import name:
```toml
[tool.uv.build-backend]
module-name = "snake_name"   # import name ≠ PyPI name
```

## Project Init — Python

```bash
cd $HOME/Work/<category>/
uv init --package <project-name>
cd <project-name>
```

Initial structure:
```
<project-name>/
  src/<project_name>/
    __init__.py
  pyproject.toml
  README.md
  TODO.md
  LICENSE
  .gitignore
  AGENTS.md
```

Next steps:
1. **🔴 pyproject sovereignty (GRAVÉ):** keep the `pyproject.toml` exactly as `uv init --package` generated it. NEVER hand-write one, NEVER replace it with a template (`assets/pyproject.toml` deleted 2026-10-01). Declare dependencies ONLY with bare `uv add <pkg>` (no `>=`, no `==`, no constraint of any kind; zsh: `uv add "kagglehub[extra]"`). NEVER edit `[project] dependencies` by hand, NEVER pin/tighten `requires-python`. Manual pyproject edits allowed only when strictly necessary (dependency conflict, tests, metadata) and only on those sections.
2. Add `src/<pkg>/config.py` → `assets/config.py` (plain constants/frozen dataclass; no `config.yaml`, no `ConfigManager`)
3. Add `CONTRACT.md` from `references/contract-template.md` (mandatory; source-of-truth for external behavior)
4. Add `.env.example` (keys only, no values); `.env` goes in `.gitignore`, also in `src/<pkg>/`
5. AI/hardware project (torch backends): shape the mutually exclusive `cpu`/`xpu`/`cuda` extras + `conflicts` + `[[tool.uv.index]]` + `[tool.uv.sources]` exactly like `~/Labs/<lab>/pyproject.toml`, populated via bare `uv add --extra <name> <pkg>`; doctrine in `k-uv` → Reproducible project environments and hardware.

> **🔴 No `config.yaml`, no `ConfigManager` (removed 2026-08-25):** `config.py`/`config.ts` hold plain constants or a frozen `dataclass`/object directly — no YAML loader, no layered-override singleton, no preload cost. Override at runtime only when actually needed (`dataclasses.replace()` in Python, a fresh object literal in TS) — never build a config-loading abstraction "just in case."
Autonomous packages may each own their own `.env.example`, `.env`, and `config.py` when the boundary is real and intentional.

## Project Init — JS/TS

```bash
cd $HOME/Work/<category>/
mkdir <project-name> && cd <project-name>
bun init -y / npm init -y
```

- **TypeScript over JS** — always, no exceptions
- Add `src/config.ts` → `assets/config.ts` (plain constants — no `config.yaml`)
- Add `CONTRACT.md` from `references/contract-template.md` (mandatory before transport/API implementation)

## Standard Files at Init

```
<project-name>/
├── src/<project_name>/
│   ├── __init__.py
│   └── config.py          ← from assets/config.py (plain constants/dataclass, no YAML)
├── CONTRACT.md            ← from references/contract-template.md (mandatory)
├── tests/
├── Makefile               ← from assets/Makefile.uv or Makefile.npm-bun
├── pyproject.toml         ← created by `uv init --package` (NEVER hand-written, NEVER a template copy)
├── README.md
├── TODO.md
├── LICENSE
├── .gitignore
├── tmp/                   ← gitignored scratch — everything the agent produces before KπX validates it
└── AGENTS.md              ← from assets/AGENTS.md (NEVER committed)
```

| File | Notes |
|------|-------|
| `Makefile` | Seeded from `assets/Makefile.uv` or `assets/Makefile.npm-bun`. **MUST have `SHELL := /bin/zsh`** at top — ensures `.zshenv` → `.kshrc` → `fnm` → Node v24 is available inside make recipes. Without it, `make` uses `/bin/sh` which lacks fnm/Node PATH. |
| `.gitignore` | `.venv/`, `dist/`, `node_modules/`, `.env` — `AGENTS.md`/`.agents/` don't need a per-project entry, `k-git`'s global excludesFile already ignores them everywhere |
| `README.md` | Overview, install, usage |
| `TODO.md` | Active development backlog |
| `AGENTS.md` (repo root) | Project context for AI agents — from `assets/AGENTS.md` |
| `LICENSE` | For eligible NEW original, unlicensed, non-fork work, copy `assets/licenses/BUSL-1.1.txt` and fill parameters. Preserve every existing/upstream license, even MIT. Full decision rule: `rules/licensing.md`. |
| `tmp/` | Gitignored scratch. Until KπX validates something, that's where the agent's output lives — nothing goes straight into `src/`/`scripts/` unvalidated. |

> **🔴 Standard is root `AGENTS.md`, not `.agents/AGENTS.md` (revised 2026-08-25).** One file, at the project root, gitignored by exact name (see `k-git`'s global excludesFile) — never committed, never mentioned in tracked files. No `.agents/` subdirectory for this.

## AGENTS.md

All AI agents auto-load `AGENTS.md` when present at a project root.
Content: KπX mantras · project purpose · architecture rules · evolution rules.
→ Template: `assets/AGENTS.md`

## 🔴 Agnostic project law (GRAVÉ, KπX 2026-12-04)

**Every project built here — code, git repo, LaTeX, script, doc, prototype — is an independent, agnostic brick that must run and make sense on its own for someone else, with zero trace of KπX in its content.** Never overfit to KπX's paths, stack, accounts, examples or machine.

- **No personal info in content lines** — code, tests, scripts, config defaults, example values, docstrings, CLI help, README prose, LaTeX body/captions: no real name/email/handle, no `/home/<user>`, no personal account label. Generic placeholders only (`alice`, `example.com`, `your-tool`, `/path/to/...`). Runtime/DB/unit names stay generic (never `kpihx-*` / `sovereign-*`).
- **Meta-only, mandatory there** — author references (`KpihX`, `kpihx-labs`, `user@example.com`) appear **only** in author meta: `pyproject.toml` / `package.json` author fields, `LICENSE` copyright line, and a cover/title page if the format has one.
- **Acceptance test** — a stranger cloning the repo must find no trace of KπX outside those meta lines. Check `assets/config.py`, `assets/AGENTS.md`, example values and defaults before shipping.
- Canonical rule: `rules/file-governance.md` → Repository & Submodule Autonomy + Agnosticity. Project/repo naming stays governed by this skill's Naming Conventions and `k-git`.

## Architecture Philosophy

- **Non-monolithic** — one package per concern; `src/<pkg>/` layout; no god modules
- **No hardcoding** — runtime values as plain constants or a frozen `dataclass`/object directly in `config.py`/`config.ts`; secrets in `.env`
- **Config Standard (2026-08-14, revised 2026-08-25)** — KπX config-file standard is **JSONC** (JSON with `//` comments) for `.agents/` config assets and any non-code config (self-documenting, single source of truth). For **code projects**: `config.py` / `config.ts` hold the values directly — no `config.yaml`, no loader, no `ConfigManager` singleton (removed kernel-wide 2026-08-25 — layered YAML merging added preload cost and indirection nothing in KπX projects actually needed); secrets always in `.env` (never committed).
- **No metadata in config** — package/app metadata (name, version, contract schema/version) lives in `pyproject.toml` or `package.json`, never in `config.py` / `config.ts` payloads to avoid desync.
- **Contract-first by default** — `CONTRACT.md` is mandatory at init; define operation surface/types/error model/transport mapping in English before scaling implementation.
- **OO** — encapsulation; internals prefixed `_`; public API explicit
- **Config pattern** — plain `config.py` / `config.ts` (`assets/config.py` / `config.ts`): constants or a frozen `dataclass` (Python) / plain object (TS) declared directly in the module. Override only when a real need appears (test isolation, CLI flag) via `dataclasses.replace()` (Python) or a fresh object literal (TS) — never a YAML file, never a cached layered-merge singleton.
- **Python CLI** — `typer` (interface) + `rich` (output)
- **TypeScript** — always over plain JS

### AI / accelerator convergence

- **Inventory before setup** — inspect `k-ai`, existing binaries, model stores, caches and nearby projects before adding any AI runtime or weight. Integration work is authorization to adapt the existing stack, not to duplicate it.
- **One canonical store, lazy backends** — share models/runtime artifacts across consumers when formats permit; download or compile only the backend selected by `auto` or an explicit device on this machine. Never preinstall CPU/XPU/CUDA variants together “just in case.”
- **Truthful device contract** — AI CLIs expose `auto|xpu|cuda|cpu` when applicable, prefer an available accelerator over CPU, report the effective device, and fail on an unavailable explicit choice rather than silently underusing hardware. Validate end-to-end consumers before removing superseded assets, then run a debris scan.

## Makefile — Standard Task Runner

**Always use `make` targets — never raw `git push`, `git tag`, `uv build`, etc.**
Check available targets first: `make help`.

| Common target | What it does |
|---------------|-------------|
| `make push` | Push current branch to `gitlab` first, then `github` (sequential, manual agent action) |
| `make uv-build` / `make bun-build` | Build the package |
| `make release` | Full release pipeline: `check → push → publish → push-tags` |
| `make check` | Lint + format-check + type-check + tests (also run by the global pre-commit gate, see `k-git`) |

> Bypassing `make push` in favour of a single `git push <remote>` breaks the multi-remote invariant; `make push` is a manual agent action (GitLab first, then GitHub).

## Makefile Templates

Stored in `assets/` — copy to project root as `Makefile` and adapt:

| Template | Use case |
|----------|----------|
| `assets/Makefile.uv` | Python/uv — check, build, publish to PyPI, release pipeline |
| `assets/Makefile.npm-bun` | JS/TS/bun — test, build, publish to npm, release pipeline |
| `assets/Makefile.pipeline` + `assets/pyproject.pipeline.toml` | Pipeline R&D archetype: uv workspace (`libs/` members), mutually exclusive `cpu`/`xpu`/`cuda` torch extras per the lab philosophy (never dependency groups), `step_NN_` console-script legend; scaffold with `uv init --package` first, then merge the sections; see `references/pipeline-archetype.md` |

For scripts/shell/misc projects with no package manager → use `k-git/assets/Makefile.git` (baseline git workflow only).
See also **Project Init — Bash/Shell** below.

**Publish secrets** (ensure environment is loaded):
- `Makefile.uv` → `UV_PUBLISH_TOKEN`
- `Makefile.npm-bun` → `NPM_TOKEN` (or `BUN_AUTH_TOKEN`)

## Local Install

Always prefer development linking to ensure the CLI uses the current codebase:

- **Python (uv)**: `make uv-link` (user-level editable install); `make uv-uninstall` to revert
- **JS/TS (bun)**: `make bun-link` (runs `bun install && bun link`); `make bun-unlink` to revert

> **🛡️ Security Note**: For critical or sensitive projects (e.g. secret management, system tools), the development `link` is insufficient for production. In those cases, you MUST load **`k-final`** and follow the **Sovereign Security** workflow to perform a root-owned immutable install (`make install`) with AppArmor jailing.

## Release

> **Closure:** Treat this section as the **content** of a release pass; the **process order** and gates (tests, CI, deploy logs, `dist/` wipe, tokens) live in **`k-final`** — load it whenever you finalize or "clean" the project so nothing is forgotten.

1. Check `TODO.md` — remove completed items
2. Update `README.md`
3. Commit: `feat: <summary>`
4. Build & publish if the project is to be published (PyPI/npm)
5. Push: `make push` for all remotes
6. Run `make release` → see `k-git` Makefile templates for full pipeline

## Documentation Site

To set up a Docsify GitHub Pages docs site for a project → **`references/docs-site.md`** (this skill dir).
Covers: `docs/` subdirectory pattern and GitHub Pages `main/docs` config. Load `k-git-pages` for Docsify templates + link rules. Commit docs changes yourself, then `make push` — no `push-docs` helper target.

## Project Init — Bash/Shell (no package manager)

For pure shell scripts, CLI wrappers, or systemd-managed tools with no `uv`/`npm`/`bun` → **`references/bash-shell-init.md`** (layout, mandatory `install.sh`/`purge.sh`, Makefile base, logging via journald).

## Git Submodules

When a project directory embeds another standalone git repo (submodule), declare it in `.gitmodules`:

```bash
# Add a submodule (run from the parent repo root) — SSH, kpihx-labs namespace
git submodule add git@github.com:kpihx-labs/<repo>.git <path>
# e.g.:
git submodule add git@github.com:kpihx-labs/clean-sh.git clean
```

This creates/updates `.gitmodules`:
```ini
[submodule "clean"]
    path = clean
    url = git@github.com:kpihx-labs/clean-sh.git
```

**Rules:**
- Every repo, submodule included: default branch `main`, remotes exactly `github` +
  `gitlab` → `kpihx-labs/<repo>` (SSH), never `origin`. Canonical creation snippet → `k-git` → *New Project Init Checklist*.
- Always use **SSH remotes** in `.gitmodules` (never HTTPS)
- Parent repo tracks submodule at a specific commit — update with `git submodule update --remote <path>` then commit
- `.gitmodules` is committed and tracked by the parent repo
- `docs/` site repos (Docsify GitHub Pages) can also be submodules — see `references/docs-site.md`
- Clone with submodules: `git clone --recurse-submodules git@github.com:...`
- Init after plain clone: `git submodule update --init --recursive`

## Agent Proactivity

- **LICENSE file**: inspect provenance first. A missing file is not permission to relicense. Apply the default only during authorized initialization of eligible new original work; otherwise propose and wait.

## Licensing Scope (Code vs Presentations & Reports)

Normative rule: `rules/licensing.md` → Default for New Original Work.

- **BUSL-1.1 default is for original code/software repos ONLY** (libraries, CLIs, services, plugins, tools, games) that are new, unlicensed, non-fork, and KpihX-controlled.
- **Omit `LICENSE` by default** for presentations, LaTeX/PDF reports, slide decks, and pure documentation/knowledge-base repositories — do NOT add BUSL-1.1, MIT, or AGPL unless explicitly requested.
- Existing/upstream licenses are never overwritten (see `rules/licensing.md` → Preserve Existing Rights First).

## Licensing Reflex

- Normative source: `$HOME/.agents/rules/licensing.md` (read before license work).
- Copy `assets/licenses/BUSL-1.1.txt` for NEW, original, unlicensed, non-fork projects whose rights KpihX controls; never symlink a project's LICENSE outside its repo.
- Resolve every `{{...}}` field. Default: four-year maximum to `AGPL-3.0-only`; the grant permits personal noncommercial production and noncommercial teaching/research. Non-production evaluation/testing remains free, including in companies.
- Preserve the standard legal body. Set an exact per-version Change Date no later than first public BSL release plus four years; never postpone earlier versions' dates.
- `assets/licenses/MIT.txt` and `assets/licenses/AGPL-3.0-only.txt` are explicit alternatives, not automatic substitutions.
- NEVER overwrite an existing license or upstream author's philosophy, including MIT forks. Existing own-project changes require explicit approval and cannot revoke earlier grants.
- Check contributor, client/employer, dependency/model rights and metadata. Planned propagation is a k-context TODO, not authorization for a mass rewrite.

## References

- **Git workflow + Makefile templates** → `k-git`
- **Server deployment** → `k-docker`
- **Contract template** → `references/contract-template.md`
- **Bash/Shell project init** → `references/bash-shell-init.md`
- **Daemon-based CLI patterns** → `references/daemon-pattern.md` (O_EXCL lock, socket-first bind, readiness wait, idle-exit ping exclusion, env-scoped test isolation — verified in whats-proxy)
- **Pipeline R&D archetype** → `references/pipeline-archetype.md` (src/libs split, assets convention, step_NN scripts, tmp/ scratch discipline, anti-patterns)
- **Heavy asset sync (network drive/NVMe mirror/Windows↔Linux)** → `k-rclone` → `references/mnt-sync.md`

## Insights Discipline (mandatory)

- Read `$HOME/.agents/skills/k-project/references/insights.md` before non-trivial work in this skill domain.
- Update `$HOME/.agents/skills/k-project/references/insights.md` at the end of the task with durable lessons (mistakes to avoid, validated fixes, and anti-repeat guidance).
- Keep insights autonomous and evolutionary: add/refine/restructure entries proactively to prevent repeated errors.


