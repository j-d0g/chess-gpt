# BACKLOG

Opportunistic refactors + design debt captured during the sweep. Not blockers.
Promote into a sprint once everything is green.

**Type:** refactor · test-gap · docs · design-debt · perf
**Risk if deferred:** low · med · high

## Sprint 4 status (opportunistic-hardening wave)

**Done & committed (test-covered, no regression):** TB-EVAL-1, TB-API-2, T-01 (train.py `main()` guard),
T-03 (run_docker/docs refs), T-07 (eval dep caps), T-11 (web env-var + console.log + dead file + `getGameResult` extract),
plus api dead-`replicate` removal + DeepSeek dedup, interp bare-except + lazy import.

**Newly found (not yet actioned):**
- **TB-API-3 · api · OpenAI dead-code latent bug** — `OpenAIEngine._extract_move_and_thoughts_o1/_json` call `self._extract_and_validate_move` (no such method → `AttributeError`). Currently dead (not called from `get_move`), harmless at runtime; fix or delete in a follow-up. Risk: low.
- **web · ChessAPIServer.ts** is live (used by CommentaryBox), but likely has partially-dead exports — investigate. Risk: low.
- **TB-WEB-1 · web · engine dropdown z-index overlap** — the EngineSelector dropdown menu renders behind/overlapping the right-panel tab nav (`.tab` intercepts pointer events over the options). Real clicks on lower options can be blocked; the e2e works around it via `dispatchEvent('click')`. Fix: raise the dropdown menu's z-index / portal it. Risk: low (cosmetic + minor UX).
- **TB-NANOGPT-1 · api · ✅ FIXED (Sprint 6)** — `GPT.generate` divided logits by `temperature` unconditionally → `temperature=0` (a valid deterministic request) produced inf/nan and crashed `torch.multinomial`. Now greedy-decodes (argmax) at 0. Also added the `_orig_mod.` prefix-strip so torch.compile-saved checkpoints load.

**Still deferred — each needs a dedicated "characterization-tests-first" sprint** (refactoring untested code blind risks "as originally intended"): T-02, T-04, T-05, T-06, T-08, T-10 (main.py split), gemini prompt/parse consolidation.

---

### T-01 · train_chessgpt · import-time side effects in train/sample/bench
- **Type:** refactor · **Risk:** med
- **Observation:** `train.py`, `sample.py`, `bench.py` run heavy work at module import (`exec(open('configurator.py').read())`, memmap dataset, build model) — no `main()`/`__name__` guard → can't import for unit testing without side effects.
- **Proposed:** extract `def main(cfg)` + `if __name__ == '__main__'` guards; make data/model construction injectable. Enables direct unit tests of the training loop.

### T-02 · train_chessgpt · configurator.py exec()-based config
- **Type:** design-debt · **Risk:** med
- **Observation:** `configurator.py` `exec()`s arbitrary config .py over `sys.argv`, mutating caller globals. Hard to test, unsafe.
- **Proposed:** replace with a dataclass/dict config loader returning a config object.

### T-03 · train_chessgpt · doc/script drift
- **Type:** docs · **Risk:** low
- **Observation:** `run_docker.sh` references nonexistent `config/train_stockfish.py`; runs `upload_checkpoint.py` at repo root though it lives in `models/`.
- **Proposed:** fix references; add a smoke check.

### T-04 · chess_gpt_eval · visualize_chess_results.py is an ~800-line god-script
- **Type:** refactor · **Risk:** high
- **Observation:** no functions, no `__name__` guard — executes everything at import. Untestable.
- **Proposed:** decompose into pure transform functions + a thin CLI entry.

### T-05 · chess_gpt_eval · duplicated Stockfish logic
- **Type:** refactor · **Risk:** med
- **Observation:** `StockfishAnalyzer` (stockfish_analysis.py) and `StockfishProcessor` (mass_stockfish_processor.py) duplicate analysis logic; constructor does FS probing + `os.system()`.
- **Proposed:** extract a shared pure-analysis module; move side effects out of `__init__`.

### T-06 · chess_gpt_eval · nanogpt_module exec() + relative paths
- **Type:** refactor · **Risk:** med
- **Observation:** `exec(open('nanogpt/configurator.py').read())` with relative BASE_DIR; `main.py` reads sys.argv at top level.
- **Proposed:** package-relative paths; function-wrap config; `main()` guard.

### T-07 · chess_gpt_eval · requirements use only `>=` lower bounds
- **Type:** design-debt · **Risk:** med
- **Observation:** resolver pulled pandas 3.x + numpy 2.x (beyond the era the code was written for); behavior under majors unverified.
- **Proposed:** add upper caps (`pandas<3`, `numpy<2`) once tests confirm the working range.

### T-08 · chess_llm_interpretability · god-files + import side effects
- **Type:** refactor · **Risk:** med
- **Observation:** `train_test_chess.py` (~1000 lines) and `board_state_interventions.py` (31KB) run module-level code on import (open files, build configs).
- **Proposed:** extract pure functions; guard entry points.

### T-09 · chess_llm_interpretability · brittle exact-accuracy assertions
- **Type:** test-gap · **Risk:** low
- **Observation:** existing tests assert exact numeric accuracies (e.g. layer-5 probe acc) — fragile across torch/seed/hardware.
- **Proposed:** assert ranges/monotonicity; keep exact values as a separate slow/marked suite.

### T-10 · chess_gpt_arena/api · main.py god-file + engine inconsistencies
- **Type:** refactor · **Risk:** med
- **Observation:** `main.py` (~582 lines) does sys.path.insert + dotenv print at import; `engine_factory.py` imports a `ReplicateEngine` that may be dead; `nanogpt_engine.py` inlines the full GPT model definition.
- **Proposed:** split routes/engine-wiring/model into modules; drop dead engine ref; reuse a shared GPT def.

### T-11 · chess_gpt_arena/web · logic-in-store + dead app tree
- **Type:** refactor · **Risk:** med
- **Observation:** all business logic in `store/gameStore.ts` (~620 lines); a second dead app tree (`components/App.tsx`) coexists; `apiService.ts` hardcodes `http://localhost:8000`; stray `console.log` on every render.
- **Proposed:** extract pure move/eval logic from the store into testable modules; use `import.meta.env` for the API base; remove the dead tree (done as B-18) + the console.log.

---

## Sprint 2 additions (surfaced by the TDD wave — characterized by tests)

### TB-EVAL-1 · chess_gpt_eval · `_score_to_centipawns` crashes on a real Stockfish engine — ✅ FIXED (Sprint 3)
- **Type:** bug · **Risk:** high · **was Phase-4 prerequisite for B-08**
- **Observation:** in `analyze_game`, `_score_to_centipawns` received a `chess.engine.PovScore` (no `.mate()`/`.score()`) → AttributeError the moment a real engine was attached. Mocked-engine tests hid it.
- **Fix:** normalize `PovScore → .white()` before the accessors. Covered by PovScore regression unit tests + real-engine integration tests.

### TB-API-1 · chess_gpt_arena/api · AnthropicEngine silently returns a fallback legal move
- **Type:** bug-risk · **Risk:** med
- **Observation:** unlike the other engines (which reprompt/raise on an unparseable response), `anthropic_engine._extract_move` returns `legal_moves[0]` — masking model failure with a possibly-bad move. Characterized by a test.
- **Proposed:** align with the reprompt-loop behavior of the other engines.

### TB-API-2 · chess_gpt_arena/api · global exception handler returns HTTPException instead of a Response
- **Type:** bug-risk · **Risk:** low
- **Observation:** `@app.exception_handler(Exception)` returns `HTTPException(...)`; Starlette expects a `Response` → may not serialize as intended. Not hit by current tests.

### TB-MISC · assorted low-risk cleanups
- **api:** dead UCI `from_uci` fallback branch (duplicated across base/gemini/deepseek); add `pytest-asyncio` for idiomatic async tests (currently `asyncio.run` helper).
- **web:** stale `react-app-env.d.ts` CRA ref; dead `components/AnalysisPanel.tsx`; `src/server/ChessAPIServer.ts` partly dead (investigate); `tsc` build type-checks test files; chess.js dynamic+static import bundle warning; 9 npm-audit vulns from test devDeps.
- **interp:** `chess_utils.py` god-file (~760 lines); hardcoded relative artifact paths (cwd-bound); bare `except:` in `create_state_stack`; `othello_utils` imports `datasets` at module load.
- **train:** `train.py` not importable (side effects — see T-01); dead `upload_checkpoint.py` ref in `run_docker.sh`; `hf_dataset_lichess` dir missing `meta.pkl`; `train.py` default dtype unsafe on CPU.
