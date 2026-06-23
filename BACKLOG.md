# BACKLOG

Opportunistic refactors + design debt captured during the sweep. Not blockers.
Promote into a sprint once everything is green.

**Type:** refactor · test-gap · docs · design-debt · perf
**Risk if deferred:** low · med · high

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
