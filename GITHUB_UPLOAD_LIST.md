# GitHub upload list — curated release

Upload the contents of this folder as one repository named `Agentic-LLM-MPC-HVAC`.

## Root files
- `README.md`
- `requirements.txt`
- `.gitignore`
- `.env.example` (contains only a placeholder; no real secret)
- `GITHUB_UPLOAD_LIST.md`
- `SOURCE_VERSION_MANIFEST.csv`

## Source files (`src/`)
The 29 selected research modules cover:
- summer surrogate preparation, baselines, coordinated LLM-MPC and supporting logic;
- the latest integrated winter agent/MPC/EnergyPlus implementation and runner;
- winter model preparation and validation;
- seasonal evaluation, attribution and audit.

The complete file-by-file list is in `SOURCE_VERSION_MANIFEST.csv`.

## Tests (`tests/`)
- `test_final_logic.py`
- `test_guidance_replay.py`
- `test_winter_evaluate.py`
- `test_winter_integrated_revision.py`

## Intentionally excluded
- older/duplicate winter-only patch scripts and installer `.cmd` files;
- superseded orchestration scripts and intermediate Stage 5 scripts;
- `__pycache__` and `.pyc` files;
- local model/data/output directories, EnergyPlus outputs and private occupancy files;
- API credentials, `.env` files and local logs.

Do not claim end-to-end reproduction from this code-only repository unless the
external assets and exact execution configuration are also made available.
