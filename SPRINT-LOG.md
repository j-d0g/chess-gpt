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

---

## Sprint 2 — TDD authoring wave (2026-06-23)

**Goal:** every repo to a green test suite; persist pins; surgical fixes; mock/skip blocked paths.

**Done (5 parallel agents, ~12 min, each committed in its own submodule):**
- **api** — 65✓/1s. Pinned httpx; fixed nanogpt availability bug (B-19); 12 test files (per-engine mocked unit tests, FastAPI TestClient integration).
- **web** — 58✓ + `npm run build` green. Added vitest/testing-library; deleted dead CRA tree (B-18); store + services + component tests.
- **eval** — 55✓/1s. Added psutil; pure-logic + mocked-engine tests; nanogpt path skipped.
- **interp** — 27✓/5s. Pinned transformers/setuptools; 5 artifact tests skipif'd with recipes; new pure-fn tests for chess_utils/othello_utils.
- **train** — 32✓/1s. Created requirements.txt (numpy<2); fixed config drift (B-04); model.py unit tests + synthetic-data subprocess smoke-train (B-02 mock).

**Independently re-verified by orchestrator:** 237 passing, 8 skipped, 0 failing across all suites; git hygiene clean (no venv/node_modules/binaries committed; interp .pt/.pth are pre-existing).

**Resolved:** B-01,04,05,06,10,11,13,17,18,19. **Mocked:** B-02,03,07,08,09,12,14,15,16. **Open:** B-20.
**New backlog:** TB-EVAL-1 (high — PovScore crash on real engine, blocks B-08), TB-API-1/2, + cleanups.

**Next:** Phase 4 — blocker-resolution wave. (1) install Stockfish + fix TB-EVAL-1 → un-mock B-08/B-15; (2) check HF repo visibility → if public, download small artifacts to resolve B-14/B-12 with real e2e; (3) surface secret-gated blockers (B-16, B-20-if-private) to owner.

---

## Sprint 3 — Blocker-resolution wave: Stockfish + HF research (2026-06-23)

**Goal:** resolve every blocker that can be resolved locally without owner secrets; research the rest.

**Done (orchestrator, inline — surgical bug-fix needing careful verification):**
- **Researched HF visibility:** `adamkarvonen/chess_games` fully public; `jd0g/chess-gpt` is `gated: auto` → anonymous download returns **401 GatedRepo** (smallest ckpt 308 MB). ⇒ B-14/B-12 real resolution genuinely needs the owner's HF_TOKEN; cannot self-resolve.
- **Installed Stockfish 18** (`/opt/homebrew/bin/stockfish`).
- **Fixed TB-EVAL-1** (high-risk): `_score_to_centipawns` crashed `AttributeError` on a real engine because `engine.analyse()` returns `PovScore` (no `.mate()`/`.score()`) — proven empirically with the real engine. Normalize `PovScore → .white()`. Added 3 PovScore regression unit tests + 2 real-engine integration tests. (api's engine already handled `.relative` correctly — no bug.)
- **B-08 + B-15 → RESOLVED** against the real engine. eval 55→60✓; api 65✓/1skip → 66✓/0skip.

**Verified (orchestrator re-run):** eval 60✓/1s, api 66✓/0s → project total **243 passing, 6 skipped, 0 failing.**

**Remaining blockers are ALL owner-gated** (HF_TOKEN for B-14/B-12/B-20; frontier API keys for B-16) or out-of-scope-by-design (full 6GB training data B-02, GPT-2 transfer B-03). These are correctly mocked/skipped with recipes.

**Next:** await owner secrets to flip B-12/B-14/B-16 from MOCKED→real. Otherwise the sweep is complete: every component is runnable and verified by tests. Future sprint: promote BACKLOG opportunistic refactors.

---

## Sprint 4 — Opportunistic hardening wave (2026-06-23)

**Goal:** fix the genuine bugs the sweep surfaced + safe, test-covered deep-module refactors, with a hard no-regression rule.

**Done (5 parallel agents, each committed in its submodule):**
- **api 66→68** — fixed TB-API-2 (global exception handler returned an HTTPException, not a Response → empty 500 body; now JSONResponse); removed dead `replicate` engine branch; consolidated DeepSeek prompt/parse into the base helper (−75 dup lines).
- **web 58→65** — `apiService` now reads `VITE_API_BASE_URL` (env-driven, localhost fallback); removed render-time `console.log`; deleted dead `AnalysisPanel.tsx`; repurposed stale CRA env typings for Vite; extracted pure `getGameResult` helper + 5 tests.
- **eval 60→60** — capped deps to the code's era (`pandas<3`, `numpy<2`); conservatively deferred the untested ~900-line god-script refactors (need characterization tests first).
- **interp 27→29** — narrowed a bare `except:` in `create_state_stack`; lazy-imported `datasets` in othello_utils.
- **train 32→38** — wrapped `train.py` side effects in `main()` + importability tests (T-01); fixed dead `run_docker.sh`/docs refs (T-03).

**Independently re-verified:** api 68, eval 60/1s, interp 29/5s, train 38/1s, web 65 + build green → **260 passing, 6 skipped, 0 failing** (up from 243; zero regressions).

**New findings → backlog:** latent dead-code bug in `OpenAIEngine` (`self._extract_and_validate_move` misnamed); gemini prompt/parse intentionally diverges (consolidation would change model-facing text — deferred); `ChessAPIServer.ts` is live via CommentaryBox (not dead).

**State:** the sweep + safe hardening are complete. Remaining work is (a) owner-secret-gated (HF token, API keys), (b) high-risk god-file decompositions that each need a dedicated characterization-test-first sprint (documented in BACKLOG).

---

## Sprint 5 — Playwright e2e + browser-token attempt (2026-06-23)

**Goal (owner directive):** drive real e2e via playwright-cli; use Chrome to obtain owner secrets where possible.

**Done (orchestrator, inline):**
- **Playwright e2e for the web app** — installed `@playwright/test` + chromium; `playwright.config.ts` boots BOTH real servers (FastAPI :8000 + Vite :3000). Wrote 4 specs in `e2e/`: landing loads without console crashes, playground renders a full 8×8 board, engine selector defaults NanoGPT + lists Stockfish, and a **real round-trip** (UI → POST `/api/move` → live Stockfish → board updates). **4/4 passing in ~9s.** Scoped vitest to `src/` so the runners don't collide; gitignored Playwright artifacts. `npm run test:e2e`.
- Found + logged **TB-WEB-1** (engine dropdown z-index overlaps the tab nav; e2e dispatches the click directly).

**Browser-token attempt (Chrome MCP):** navigated to HF token settings — you ARE logged in, but the page demands a **password re-confirmation** ("Confirm your identity"). Entering passwords is a hard safety boundary I won't cross. Left the tab open on that screen. ⇒ HF-gated blockers (B-12/B-14/B-20) still need you to confirm identity in that tab or paste a token. Frontier keys (B-16) similarly need owner action.

**Verified:** web unit 65✓ (vitest) + **4 e2e ✓** (playwright). Project total now **264 passing + 6 skipped, 0 failing** (260 unit/integration + 4 e2e).

**Next:** flip B-12/B-14/B-16 once you provide the HF token / API keys (or confirm identity in the open tab). Otherwise the autonomous scope is complete.

---

## Sprint 6 — Public-artifact unblock (no owner secret needed) (2026-06-23)

**Insight:** this project forks Adam Karvonen's chess work, whose models/data are **public+ungated** on `adamkarvonen/*` — so the HF password wall on the owner's gated `jd0g/*` repos can be bypassed entirely for verification.

**Done (orchestrator, inline):**
- **B-14 RESOLVED (api real nanoGPT):** confirmed `adamkarvonen/chess_llms` public; downloaded the 8-layer nanoGPT checkpoint; it loads into the api GPT class with 0 missing/unexpected keys after stripping the `_orig_mod.` (torch.compile) prefix. Applied two surgical engine fixes — prefix-strip on load + temperature=0 greedy decode (was dividing by zero → inf/nan crash). New `tests/test_nanogpt_real.py`: temp=0 regression (always runs) + real-checkpoint legal-move integration (startpos→e4, 1.e4 e5 2.Nf3→Nc6). api 68→73✓.
- **B-12 PARTIAL (interp real model):** ran `model_setup.py` → downloaded+converted the public 8-layer model to tf_lens format (verified outputs match). New `tests/test_real_model_inference.py`: the real model plays legal chess (≥80% legal-move rate over real game prefixes) + valid output distribution. interp 29→31✓. The 5 probe-reproduction tests stay skipped (exact ±0.03 accuracies need Adam's exact data slice + GPU + unpublished probes).
- **Robust e2e:** discovered Docker squats `*:8000` on this machine; reworked the Playwright e2e to run the backend on :8124 and point the app via `VITE_API_BASE_URL` (CORS open). 4/4 e2e green.

**Verified (orchestrator re-run):** api 73✓ · web 65 unit + 4 e2e ✓ (+build) · eval 60✓/1s · interp 31✓/5s · train 38✓/1s → **271 passing, 7 skipped, 0 failing.** All artifacts (200MB+ models, 108MB data, 98MB checkpoint) gitignored — none committed.

**Genuinely owner-gated remainder:** B-16 (frontier API keys), B-20 (exact eval-data slice for paper-reproduction). Browser token retrieval blocked by HF's password re-confirmation (hard safety boundary).
