# BLOCKERS

Atomic, independently-resolvable blockers. Workflow agents consume this in batches.

**Status:** `OPEN` · `MOCKED` (test covers path, real dep unmet) · `RESOLVED` · `WONTFIX`
**Class:** `dep-pin` (persist a working pin) · `code-fix` (surgical) · `artifact` (model/data download) · `secret` (user key) · `binary` (install) · `tests`

---

## Dependency-pin blockers (fixes proven in-venv during recon — must be persisted to be reproducible)

### B-01 · train_chessgpt · numpy 2.x ABI-incompatible with torch 2.1.0
- **Status:** RESOLVED (in venv) — needs persist · **Class:** dep-pin
- **Why blocked:** uv resolved numpy 2.4.6; `torch.from_numpy` (train.py:127 `get_batch`, every step) crashes with "_ARRAY_API not found".
- **Resolution recipe:** pin `numpy<2` (1.26.4). Repo has no requirements.txt → create one (deps from Dockerfile) or a `constraints.txt`. Persist + reinstall to verify.
- **Verification:** `.venv/bin/python -c "import torch,numpy; torch.from_numpy(numpy.zeros(4)).sum()"`

### B-10 · chess_llm_interpretability · transformers unpinned → 5.x breaks transformer_lens
- **Status:** RESOLVED (in venv) — needs persist · **Class:** dep-pin
- **Why blocked:** requirements.txt omits a `transformers` pin; default resolves 5.x → transformer_lens import fails (missing `TRANSFORMERS_CACHE`).
- **Resolution recipe:** add `transformers==4.39.3` to requirements.txt; reinstall.
- **Verification:** `.venv/bin/python -c "import transformer_lens"`

### B-11 · chess_llm_interpretability · setuptools 82.x removes pkg_resources → wandb import fails
- **Status:** RESOLVED (in venv) — needs persist · **Class:** dep-pin
- **Resolution recipe:** add `setuptools<81` to requirements.txt; reinstall.
- **Verification:** `.venv/bin/python -c "import wandb"`

### B-13 · chess_gpt_arena/api · starlette 0.27.0 + httpx 0.28.x break FastAPI TestClient
- **Status:** RESOLVED (in venv) — needs persist · **Class:** dep-pin
- **Why blocked:** starlette 0.27 TestClient calls `httpx.Client(app=...)`; httpx 0.28 removed `app=` → `TypeError`. Blocks ALL integration tests.
- **Resolution recipe:** add `httpx==0.27.2` to requirements.txt; reinstall.
- **Verification:** `TestClient(app).get("/api/health").status_code == 200`

---

## Code-fix blockers (surgical, do during the TDD wave)

### B-04 · train_chessgpt · config/script drift
- **Status:** OPEN · **Class:** code-fix
- **Why blocked:** `config/train_chess_mac.py` sets `dataset='lichess_hf_dataset'` but the real dir is `data/hf_dataset_lichess` → FileNotFoundError. `run_docker.sh` references nonexistent `config/train_stockfish.py` and a wrong upload path.
- **Resolution recipe:** fix the dataset name in the mac config (or rename dir); fix run_docker.sh refs. Keep behavior otherwise identical.

### B-05 · chess_gpt_eval · psutil missing from requirements.txt
- **Status:** OPEN · **Class:** code-fix
- **Why blocked:** `src/analysis/mass_stockfish_processor.py` imports psutil; not in requirements → ImportError.
- **Resolution recipe:** add `psutil` to requirements.txt; reinstall.

### B-18 · chess_gpt_arena/web · tsc / `npm run build` fail on orphaned CRA files
- **Status:** OPEN · **Class:** code-fix
- **Why blocked:** 7 TS errors confined to dead CRA-era files NOT in the live graph (`src/index.tsx`, `src/components/App.tsx`, `src/components/Board.tsx`, `src/config/reportWebVitals.ts`, `src/App.test.tsx`) which import uninstalled `chessboardjsx`/`web-vitals`/`@testing-library`. Live entry `main.tsx → App.tsx → ChessGame` is clean (`vite build` passes).
- **Resolution recipe:** verify each file is unreachable from `main.tsx`, then delete the dead files (and their dead-only deps like `BoardImporter` if orphaned). `npm run build` must then pass. Replace the CRA test stub with real vitest tests (see B-17).

### B-19 · chess_gpt_arena/api · NanoGPTEngine availability misreported
- **Status:** OPEN · **Class:** code-fix
- **Why blocked:** `NanoGPTEngine` never sets `self.available`; `EngineFactory._test_engine_availability` reads it via getattr → nanogpt reports available even with no checkpoint.
- **Resolution recipe:** set `self.available` based on real checkpoint load; cover with a unit test.

---

## Test-infra blockers

### B-06 · chess_gpt_eval · zero tests · **Status:** OPEN · **Class:** tests — resolved by TDD wave
### B-17 · chess_gpt_arena/web · no test runner installed
- **Status:** OPEN · **Class:** tests
- **Resolution recipe:** add `vitest` + `@testing-library/react` + `@testing-library/jest-dom` + `jsdom` to devDeps; add `test` script + vitest config (jsdom env); write real tests; delete the CRA stub.

---

## Artifact blockers (real model/data/binary — mock or skip in tests, resolve in a later wave)

### B-02 · train_chessgpt · training dataset (train.bin/val.bin) absent
- **Status:** OPEN · **Class:** artifact · **Can mock:** yes (tiny synthetic uint8 [0,32) + meta.pkl)
- **Resolution recipe (real):** `.venv/bin/python data/hf_dataset_lichess/prepare.py` (HF `adamkarvonen/chess_games`, multi-GB). **Mock:** generate tiny train.bin/val.bin in a tmp fixture; copy `data/hf_dataset_stockfish/meta.pkl`.

### B-03 · train_chessgpt · transformers>=2.4 vs torch 2.1 → GPT-2 `from_pretrained` path broken
- **Status:** OPEN · **Class:** dep-pin/artifact · **Can mock:** yes (chess-from-scratch path is fine; skip GPT-2 init)
- **Resolution recipe:** either pin transformers to a torch-2.1-compatible 4.x (matching interp's 4.39.3) or skip `init_from=gpt2*` tests. Only the GPT-2 transfer path is affected.

### B-12 · chess_llm_interpretability · 5 tests need model checkpoint + data CSVs + probes
- **Status:** OPEN · **Class:** artifact · **Can mock:** yes (skip with reason)
- **Why blocked:** test_caa + 2 train tests need `data/lichess_train.csv`; test_board_interventions needs `linear_probes/saved_probes/tf_lens_lichess_8layers_..._layer_5.pth`; train tests need `models/tf_lens_lichess_8layers_ckpt_no_optimizer.pth`; cross-entropy test needs pre-trained probe .pth.
- **Resolution recipe (real):** `.venv/bin/python model_setup.py` + `download_games_data.py` (needs HF_TOKEN). **Mock:** `pytest.mark.skipif(not path.exists())` with clear reason + add new pure-function unit tests for real coverage.

### B-14 · chess_gpt_arena/api · NanoGPT checkpoint (.pt) absent
- **Status:** OPEN · **Class:** artifact · **Can mock:** yes
- **Resolution recipe (real):** set HF_TOKEN, `.venv/bin/python models/download_checkpoint.py`. **Mock:** patch the model load / use a tiny in-memory GPT for the move test.

### B-07 · chess_gpt_eval · no game/analysis data (data/ empty) · **Status:** OPEN · artifact · mock: yes (synthetic PGN/Board fixtures)
### B-09 · chess_gpt_eval · nanogpt play path needs torch+tiktoken+ckpt+GPU + import side effects · **Status:** OPEN · artifact · mock: yes (skip/mocked)

---

## Binary blockers

### B-08 · chess_gpt_eval · Stockfish binary absent · **Status:** OPEN · binary · mock: yes
### B-15 · chess_gpt_arena/api · Stockfish binary absent · **Status:** OPEN · binary · mock: yes
- **Resolution recipe (real):** `brew install stockfish`; set `STOCKFISH_PATH`. **Mock:** patch the engine wrapper / skip `/api/eval` live test.

---

## Secret blockers (need the project owner's keys — cannot self-resolve)

### B-16 · chess_gpt_arena/api · frontier engine tests would make live API calls
- **Status:** OPEN · **Class:** secret · **Can mock:** yes (mock the SDK clients)
- **Resolution recipe (real):** owner provides OPENAI/ANTHROPIC/GOOGLE/DEEPSEEK keys in `api/.env`. **Mock:** patch each engine's SDK call; assert request shape + parsing without network.

### B-20 · multiple · HF_TOKEN needed for model/data downloads
- **Status:** OPEN · **Class:** secret
- **Resolution recipe:** owner provides HF_TOKEN (huggingface.co/settings/tokens) in each repo's `.env`. Gates B-02/B-12/B-14 real-artifact resolution.
