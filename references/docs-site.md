# KπX — Project docs/ Site

> **Standalone docs site (blog, KB, tutos)?** → load `k-git-pages` directly. This file covers only the `docs/` subdirectory pattern for a project that also has source code.
> **Templates + Docsify setup + link rules** → `k-git-pages`.

---

## Pattern — `docs/` Subdirectory

Source code lives at repo root; docs live in `docs/`.

```
my-project/
├── src/
├── docs/
│   ├── index.html        ← copy from `$HOME/.agents/skills/k-git-pages/assets/github-pages-index.html`
│   ├── _sidebar.md       ← copy from `$HOME/.agents/skills/k-git-pages/assets/_sidebar.md`
│   ├── README.md         ← docs homepage
│   └── .nojekyll         ← MANDATORY
├── Makefile              ← from `$HOME/.agents/skills/k-project/assets/Makefile.uv` or `Makefile.npm-bun`
├── README.md
├── CHANGELOG.md
├── TODO.md
└── AGENTS.md             ← NEVER committed, gitignored by name (repo root, not .agents/)
```

GitHub Pages: **Settings → Pages → Source: `main` / `docs`**

Setup: follow `k-git-pages` Setup Steps but copy files into `docs/` instead of repo root.

---

## Commit & push docs

There is **no `push-docs` target**: a Makefile target must never stage or commit (`rules/audit-commands.md` → "Makefile Standards"). Stage the docs yourself with a real message, then use the standard `make push` (GitLab first, then GitHub):

```bash
git add docs/ && git commit -m "docs: update site"
make push
```

> Docs live in the same repo; `make push` covers them like any other change.

---

## Checklist

- [ ] `docs/` created with `index.html`, `_sidebar.md`, `.nojekyll`
- [ ] Placeholders filled (see k-git-pages)
- [ ] GitHub Pages: **Settings → Pages → `main` / `docs`**
- [ ] Docs changes committed deliberately (no `push-docs` target)
- [ ] First push done via `make push` (GitLab first, then GitHub)
