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

---

## Sprint 1 — Setup + recon wave (2026-06-23)

**Goal:** provision every repo's venv, install deps, inventory + run existing tests, surface all blockers.

**Done (5 parallel agents, ~6.5 min):**
- All 5 components got an isolated `uv` Python 3.11 venv with deps installed. Agents fixed real
  dependency-resolution bugs in-venv and verified the fix:
  - `train_chessgpt`: numpy pinned `<2` (1.26.4) — numpy 2.x broke `torch.from_numpy` (every train step). CPU smoke-train (2 iters, synthetic data) verified end-to-end.
  - `chess_llm_interpretability`: `transformers==4.39.3` + `setuptools<81` — 5.x broke transformer_lens, setuptools 82 broke wandb. 3/8 tests now pass; 5 fail only on missing artifacts.
  - `chess_gpt_arena/api`: `httpx==0.27.2` — httpx 0.28 broke FastAPI TestClient. TestClient → /api/health 200 verified.
  - `chess_gpt_eval`: deps install clean; `psutil` found missing from requirements.
  - `chess_gpt_arena/web`: `npm install` clean; `vite build` passes; `tsc`/`npm run build` fail only on orphaned CRA files.
- Test baseline: only interp ships runnable tests (3/8). Others have zero (or a dead CRA stub).

**Decisions:**
- Persist all in-venv dep fixes to requirements.txt (B-01/B-10/B-11/B-13) so setup is reproducible.
- Mockable blockers → write tests with mock/skip + log real recipe; resolve real artifacts in a later wave.
- Surgical code fixes now: config drift (B-04), psutil (B-05), delete dead web files (B-18), nanogpt availability bug (B-19).

**Output:** `BLOCKERS.md` (20 blockers, classified) + `BACKLOG.md` (11 deferred refactors) populated.

**Next:** Phase 3 — parallel TDD-authoring wave (1 agent/repo): persist pins, write unit→integration→smoke tests to GREEN, surgical fixes, mock/skip blocked paths, commit per submodule.
