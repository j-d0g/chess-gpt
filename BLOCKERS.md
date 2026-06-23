# BLOCKERS

Atomic, independently-resolvable blockers. Workflow agents consume this in batches.

**Status:** `OPEN` · `MOCKED` (test covers path, real dep unmet) · `RESOLVED` · `WONTFIX`

## Status ledger (after Sprint 6 — public-artifact unblock + e2e wave)

| Status | Blockers |
|--------|----------|
| **RESOLVED** (real fix persisted + verified) | B-01, B-04, B-05, B-06, B-08, B-10, B-11, B-13, B-14, B-15, B-17, B-18, B-19 |
| **MOCKED — synthetic is the correct verification** | B-02, B-07, B-09 |
| **PARTIAL — real artifacts public + downloaded; exact-accuracy reproduction tests still skip** | B-12 |
| **MOCKED — needs owner secret to go real** | B-16 |
| **MOCKED — low priority** | B-03 |
| **NARROWED — owner action only for the eval-data CSVs** | B-20 |

**Test baseline (independently re-verified):** api 73✓/0s · web 65✓ unit + **4✓ e2e** (+build) · eval 60✓/1s · interp 31✓/5s · train 38✓/1s → **271 passing, 7 skipped, 0 failing.**

**Sprint 5-6 unblocks (no owner secret — sourced from PUBLIC `adamkarvonen/*`, the upstream of this fork):**
- **B-14 RESOLVED** — api nanoGPT engine plays real legal chess. `jd0g/chess-gpt` is gated, but `adamkarvonen/chess_llms` ships a public, compatible 8-layer nanoGPT checkpoint. Added a `_orig_mod.` prefix-strip (compiled-checkpoint load fix) + a temperature=0 greedy fix; `tests/test_nanogpt_real.py` passes against the real checkpoint.
- **B-12 PARTIAL** — interp model is public, downloads+converts via `model_setup.py` (verified), and `tests/test_real_model_inference.py` confirms the real model plays legal chess. The 5 probe tests still skip: they assert EXACT per-layer accuracies (0.745…0.981 ±0.03) needing Adam's exact data slice + GPU-scale training + unpublished probes — a reproduction sprint, not a correctness gap (BACKLOG T-09).
- Playwright e2e added (real Stockfish round-trip; robust to Docker squatting :8000).

**Remaining genuinely owner-gated:**
- **B-16** — frontier engine live calls need your **OPENAI/ANTHROPIC/GOOGLE/DEEPSEEK keys** (HF password wall blocked browser token retrieval; same wall applies to provider dashboards).
- **B-20** — only the eval *data CSVs* are gated; public equivalent downloaded to `data/lichess_sample.csv`, but exact-accuracy reproduction needs Adam's exact slice.
- B-02 (full 6GB training data) + B-03 (GPT-2 transfer) — out of scope by design.

---

## RESOLVED

- **B-01** train · numpy<2 pinned (torch 2.1 ABI) — persisted, verified.
- **B-04** train · config dataset-name drift fixed (`train_chess_mac.py`).
- **B-05** eval · `psutil` added to requirements — `mass_stockfish_processor` imports.
- **B-06** eval · zero-tests → 55 tests added.
- **B-10** interp · `transformers==4.39.3` pinned — transformer_lens imports.
- **B-11** interp · `setuptools<81` pinned — wandb imports.
- **B-13** api · `httpx==0.27.2` pinned — FastAPI TestClient works.
- **B-17** web · vitest + testing-library harness added.
- **B-18** web · dead CRA files deleted; `npm run build` passes.
- **B-19** api · NanoGPTEngine `available` property fixed — accurate engine reporting.

---

## MOCKED — real dependency still unmet

### B-08 · chess_gpt_eval · Stockfish binary — ✅ RESOLVED (Sprint 3)
- Installed Stockfish 18. Fixed `_score_to_centipawns` PovScore crash (TB-EVAL-1). Added real-engine integration tests (`TestRealEngineIntegration`) — analyze_game runs against the real binary. eval: 60✓/1s.

### B-15 · chess_gpt_arena/api · Stockfish binary — ✅ RESOLVED (Sprint 3)
- api's `stockfish_engine.py` already normalized via `.relative` (no bug). With the binary installed, `test_stockfish_initialize_with_real_binary` now runs and passes. api: 66✓/0 skipped.

### B-14 · chess_gpt_arena/api · NanoGPT checkpoint (.pt) absent
- **Mock in place:** model load stubbed; deterministic legal move returned.
- **Resolution recipe (real):** check if HF repo `jd0g/chess-gpt` is public; if so `models/download_checkpoint.py` a small variant (e.g. small-8 ~100MB) → real e2e nanogpt move test. If private → needs B-20 (HF_TOKEN).

### B-12 · chess_llm_interpretability · 5 tests need model + data CSVs + probes
- **Mock in place:** `skipif(path missing)` on the 5 artifact tests; pure-fn tests added.
- **Resolution recipe (real):** if HF repos public, `model_setup.py` + `download_games_data.py` fetch the 8-layer lichess model, `data/lichess_train.csv`, and the layer-5 probe → un-skip. Else needs B-20.

### B-02 · train_chessgpt · training dataset absent
- **Mock in place:** tiny synthetic uint8 dataset fixture drives a 2-iter CPU smoke-train.
- **Resolution recipe (real):** `data/hf_dataset_lichess/prepare.py` (HF `adamkarvonen/chess_games`, ~6GB). *Real full training is out of scope (no GPU); synthetic fixture is the correct verification mock.*

### B-03 · train_chessgpt · transformers≥2.4 vs torch 2.1 → GPT-2 `from_pretrained` broken
- **Mock in place:** GPT-2 transfer path skipped (chess-from-scratch unaffected).
- **Resolution recipe:** pin a torch-2.1-compatible transformers 4.x to enable `init_from=gpt2*`. Low priority (transfer path is not core).

### B-07 · chess_gpt_eval · no game/analysis data — **Mock:** synthetic PGN/Board fixtures (appropriate; no real-data need for verification).
### B-09 · chess_gpt_eval · nanogpt play path (torch+tiktoken+ckpt+GPU+import side effects) — **Mock:** skipped with reason; module intentionally not imported.

### B-16 · chess_gpt_arena/api · frontier engines (live API calls)
- **Mock in place:** all 4 SDKs mocked; request-shape + parsing asserted without network.
- **Resolution recipe (real):** owner provides OPENAI/ANTHROPIC/GOOGLE/DEEPSEEK keys in `api/.env`. **Cannot self-resolve — permanent mock until owner supplies keys.**

---

## OPEN

### B-20 · multiple · HF_TOKEN for model/data downloads
- **Status:** OPEN · gates the *real* resolution of B-14/B-12 (and full B-02) **iff** the HF repos are private.
- **Next action (Phase 4):** check repo visibility for `jd0g/chess-gpt` + `adamkarvonen/chess_games`. If public → no token needed, resolve B-14/B-12 directly. If private → owner must supply HF_TOKEN.
