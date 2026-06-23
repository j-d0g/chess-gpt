# BLOCKERS

Atomic, independently-resolvable blockers. Workflow agents consume this in batches.

**Status:** `OPEN` · `MOCKED` (test covers path, real dep unmet) · `RESOLVED` · `WONTFIX`

## Status ledger (after Sprint 2 — TDD wave)

| Status | Blockers |
|--------|----------|
| **RESOLVED** (real fix persisted + verified) | B-01, B-04, B-05, B-06, B-10, B-11, B-13, B-17, B-18, B-19 |
| **MOCKED** (mock/skip in tests; real dep unmet) | B-02, B-03, B-07, B-08, B-09, B-12, B-14, B-15, B-16 |
| **OPEN** | B-20 |

**Test baseline (independently re-verified):** api 65✓/1s · web 58✓ (+build) · eval 55✓/1s · interp 27✓/5s · train 32✓/1s → **237 passing, 8 skipped, 0 failing.**

Phase-4 (blocker-resolution) targets, in priority order:
1. **Local, no secrets:** B-08 + B-15 (install Stockfish → real engine tests) — *requires fixing eval bug TB-EVAL-1 first (PovScore crash on real engine)*.
2. **Network, if HF repos public:** B-14 (small nanoGPT checkpoint → real e2e move), B-12 (interp model/data/probes → un-skip 5 tests).
3. **Needs owner secrets (cannot self-resolve):** B-16 (frontier API keys), B-20 (HF_TOKEN if repos private).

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

### B-08 · chess_gpt_eval · Stockfish binary absent
- **Mock in place:** engine calls patched; real-binary test skipped.
- **Resolution recipe:** `brew install stockfish`; set `STOCKFISH_PATH` if not on PATH; replace skip with a real-engine test. **NOTE:** fix `TB-EVAL-1` (BACKLOG) first — `_score_to_centipawns` receives a `PovScore` and will crash on a real engine.
- **Verification:** real-engine analysis test passes (un-skipped).

### B-15 · chess_gpt_arena/api · Stockfish binary absent
- **Mock in place:** engine mocked; `initialize()` test skipif(no binary).
- **Resolution recipe:** `brew install stockfish`; un-skip the binary test; assert `/api/eval` returns a real centipawn/mate score.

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
