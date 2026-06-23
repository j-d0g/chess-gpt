# ChessGPT Multi-Repo Verification & Hardening — Design Spec

**Date:** 2026-06-23
**Branch:** `verify-sweep` (worktree at `~/Code/chess-gpt-verify`)
**Owner agent:** orchestrator (this session), driving teams of sub-agents

## Goal

Sweep the entire ChessGPT multi-repo project and make every component **verifiably
working and runnable as originally intended**, proven by unit / integration / e2e
tests. Where code must be restructured to be testable, refactor into deep, composable
modules. Drive to completion across multiple self-paced **sprints**; assume no work
is finished by anyone else.

## Repository topology

Superproject `chess-gpt` with git submodules (some nested):

| Repo | Lang | Role | Existing tests |
|------|------|------|----------------|
| `train_chessgpt` | Python | nanoGPT chess training framework | none |
| `chess_gpt_eval` | Python | LLM chess-play evaluation suite | none |
| `chess_llm_interpretability` | Python | probing / board-state interpretability | 4 pytest files |
| `chess_gpt_arena` | (parent) | web arena (holds api + web) | n/a |
| `chess_gpt_arena/api` | Python | FastAPI backend (engines + nanoGPT) | none |
| `chess_gpt_arena/web` | TS/React | Vite frontend | 1 test, deps missing |

## Environment constraints

- **macOS, no CUDA.** All compute is CPU / MPS. Models are small enough to run locally
  (per project owner). Real (small) training + inference smoke tests are in scope.
- **System Python is 3.14**, but repos pin `torch` 2.1/2.2 → every Python component
  gets an **isolated `uv`-provisioned Python 3.11 venv** (`.venv` per repo).
- Node 22 / npm / pnpm available for the frontend.

## Scope decisions (from project owner)

1. **Depth:** verify everything that runs locally without a GPU — models are small
   enough to download and run.
2. **Blocker policy:** during a sweep, log blockers + mock/skip the blocked path and
   keep moving. At each stop (sprint boundary) re-brainstorm/research the logged
   blockers and **batch-resolve until unblocked**, looping.
3. **Refactor appetite:** surgical during the sweep (only what's needed for
   testability); opportunistic refactors deferred to `BACKLOG.md` for a later sprint
   once everything is green.

## Control-plane files (worktree root)

- **`BLOCKERS.md`** — atomic, independently-resolvable blockers. Each: id, repo,
  title, why-blocked, resolution recipe, status (`OPEN` / `MOCKED` / `RESOLVED`),
  owner-wave. Routable by workflow agents in batches.
- **`BACKLOG.md`** — opportunistic refactors + design-improvement items for later sprints.
- **`SPRINT-LOG.md`** — append-only process journal: each sprint/wave's actions,
  decisions, evidence (test output), and what's next.

## Execution model — phases driven by agent teams

```
Phase 0  Foundation        worktree + control plane + commit            [done inline]
Phase 1  Setup + recon     1 agent per repo: venv, deps, run/inventory  [workflow]
                           existing tests, report structured state
Phase 2  Synthesis         orchestrator writes BLOCKERS.md + test plan  [inline]
Phase 3  TDD authoring     batched agents: write unit→integration→e2e   [workflow]
                           tests, surgical refactor, mock blocked paths
Phase 4  Blocker waves     re-brainstorm + batch-resolve OPEN blockers, [workflow]
                           loop until none remain
Phase 5  Opportunistic     promote BACKLOG items once everything green  [workflow]
```

Sub-agents act as a **research context firewall**: they absorb heavy reading / test
runs and return only conclusions + diffs. Orchestrator supervises between waves,
commits frequently, and updates the control-plane files.

## Definition of done (per repo)

- venv builds, deps install clean.
- A documented test command runs green: `pytest` (Python) / `vitest` (web).
- Unit tests cover pure logic; integration tests cover wiring (endpoints, pipelines);
  at least one e2e/smoke path exercises the real artifact (model move, tiny train step).
- Every external dependency that can't run locally (keys, GPU, auth'd download) is
  either mocked in tests or logged in `BLOCKERS.md` with a resolution recipe.
- No red tests. New blockers/backlog items recorded, not silently dropped.

## Git discipline

- Commit frequently in each submodule on `verify-sweep`; bump superproject pointers.
- Local commits only — no push without explicit owner approval.
- Conventional-ish messages; co-author trailer per house style.
