# k-project Insights

Purpose: autonomous runtime memory for this skill domain to avoid repeated mistakes, repeated dead-end searches, and repeated ineffective action patterns.

## Governance

- Read this file before non-trivial work in this skill domain.
- Update this file at the end of the task whenever a durable insight is learned.
- Keep entries concise, actionable, and focused on anti-repeat value.
- Reorganize, merge, or prune stale entries autonomously to keep signal high.

## Insights

- **Unix sockets cannot arbitrate daemon ownership (2026-07-31):** a second `listen()` on the same bound path silently succeeds — the old socket lives on a deleted inode (orphan). Socket probes/bind-error handling all have TOCTOU windows. Use `O_CREAT|O_EXCL` lockfiles; bind AFTER lock; slow async init AFTER bind. Full recipe: `references/daemon-pattern.md`. Previously caused a twice-"fixed" race in whats-proxy that only the empirical 2-process bind experiment exposed.
- **Test harnesses must scope process kills (2026-07-31):** a stress test doing `pkill -f` on the daemon pattern can kill a real user session. Discover only your own daemons (pgrep candidates → per-pid `ps eww` env match on the test's state dir). Also: `ps eww -o pid,args` without a pid arg only shows the caller's own processes.
- **Naming convention scope (2026-06-03):** The `k-` prefix and `-kpihx` suffix naming rules apply ONLY to KπX's own publishable projects (PyPI, npm, skills registry). Third-party tool wrappers, CLI symlinks, and config proxies must keep the tool's native name. Previous ambiguity led to incorrectly naming a Hermes Agent wrapper `hermes-kpihx` instead of `hermes`.
- **pyproject is uv-owned, never hand-written (2026-10-01):** creation only via `uv init --package`; dependencies only via bare `uv add <pkg>` with ZERO version constraints (no `>=`, no `==`); the `assets/pyproject.toml` template was DELETED because copying it invited manual dependency edits and duplicated floors (observed: lab/sciencurious divergence after hand edits). For AI/hardware projects copy the SHAPE of `~/Labs/Explore/lab/pyproject.toml` (cpu/xpu/cuda mutually exclusive extras + conflicts + pytorch indexes + sources bindings), never the constraint syntax. Full GRAVÉ rule: `k-uv` v1.10.0 + `k-project` v2.17.0.
- **Bind-port collision with root-owned docker-proxy (2026-10-23, psiphon project):** a user-space daemon failing to bind `127.0.0.1:8081` may find the holder INVISIBLE to `ss -tlnp`/`lsof` (docker-proxy as root shows no pid without sudo). Cheap triage order: `docker ps --format "{{.Names}} {{.Ports}}"` first, then ss. The wrapping CLI must preflight-bind its ports and fail loud (never steal a busy port) — pattern implemented in `psiphon/src/psiphon/main.py::connect`. Also: `uv sync` regenerates the stale `name =` entry in uv.lock after a pyproject rename.
- **AI setup is an integration task before it is an installation task (2026-10-31):** first inventory active runtimes, model representations, caches and consumers. Extend their device contract and canonical store instead of spawning a project-local environment. Backends are lazy and mutually exclusive per machine; `auto` must choose an available accelerator, explicit choices must fail loudly, and end-to-end consumer tests precede any redundancy purge.
- Initial baseline created automatically from insights governance standard.
