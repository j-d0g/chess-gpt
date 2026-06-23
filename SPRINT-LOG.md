# SPRINT LOG

Append-only process journal. Each sprint/wave records: what was done, key decisions,
evidence (test output), new blockers/backlog items, and what's next.

---

## Sprint 0 — Foundation (2026-06-23)

**Goal:** isolated workspace + control plane, ready to orchestrate.

**Done:**
- Cloned superproject + all submodules (incl. nested `api`/`web`) — verified recursive checkout.
- Verified base tooling: `uv` 0.10, `node` 22 / `npm` / `pnpm`, `docker` 29. System Python 3.14.
- Set up arena API (`uv` Python 3.11 venv + deps incl. torch 2.1.0); FastAPI app imports;
  `/api/health` returns 200 healthy (1/6 engines: nanoGPT). Frontend `npm install` + clean Vite bundle.
- Recon: only `chess_llm_interpretability` (4 pytest files) and `web` (1 test, deps missing) have tests.
- Created worktree `~/Code/chess-gpt-verify` on `verify-sweep`; each submodule branched `verify-sweep`.
- Wrote design spec + `BLOCKERS.md` + `BACKLOG.md` + this log.

**Decisions:**
- Worktree as a sibling dir (not `.worktrees/`) so heavy submodule re-clones/venvs/node_modules
  stay outside the tracked superproject. Manual git worktree (native tool can't re-init submodules).
- Per-Python-repo isolated `uv` 3.11 venv (torch pins incompatible with system 3.14).

**Next:** Phase 1 — parallel per-repo setup + recon wave (1 agent/repo) → structured state → populate BLOCKERS.md.
