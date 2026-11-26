# Agentic LLM-MPC for Occupant-Centric HVAC Control

This repository contains a curated source-code release for the summer coordinated
LLM-MPC experiments and the **integrated winter revision (`integrated_002`)**.
It includes the core research scripts, their supporting modules, evaluation code,
and the four regression-test files listed in `tests/`.

> **Scope:** This is a source-code package, not a complete simulation archive.
> The EnergyPlus model, weather/occupancy inputs, trained surrogate models,
> validation artefacts, and completed baseline outputs are not bundled.

## Repository structure

```text
Agentic-LLM-MPC-HVAC/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── GITHUB_UPLOAD_LIST.md
├── SOURCE_VERSION_MANIFEST.csv
├── src/
│   ├── summer_coordinated_week.py
│   ├── summer_coordinated_policy.py
│   ├── winter_agents.py
│   ├── winter_coordinated_mpc.py
│   ├── winter_coordinated_energyplus.py
│   ├── run_winter_remaining.py
│   └── supporting research and evaluation modules
└── tests/
    ├── test_final_logic.py
    ├── test_guidance_replay.py
    ├── test_winter_evaluate.py
    └── test_winter_integrated_revision.py
```

The `src/` directory contains **29 Python modules**. Older orchestration routes,
intermediate Stage 5 utilities, one-off patch installers, local command files,
bytecode caches, result folders, and simulation data are intentionally excluded
from this focused release.

## Main research workflows

### Summer

- `src/summer_coordinated_week.py` — seven-day coordinated summer controller.
- `src/summer_coordinated_policy.py` and `src/seasonal_joint_search.py` — agent-guided
  candidate construction and joint candidate search.
- `src/step5_fixed_rule_baseline.py` — fixed-schedule and rule-based baselines.
- `src/step6_comfort_constrained_mpc.py` — comfort-constrained MPC baseline.
- `src/step3_generate_rollouts.py` and `src/step3_train_surrogate.py` — surrogate data
  generation and training.

### Winter — latest integrated revision

- `src/winter_agents.py` — revised agent prompts and response handling.
- `src/winter_coordinated_mpc.py` — revised coordinated MPC logic.
- `src/winter_coordinated_energyplus.py` — revised EnergyPlus controller coupling.
- `src/run_winter_remaining.py` — integrated winter runner that verifies/reuses
  completed fixed/rule/comfort arms and runs missing nominal/robust arms.
- `src/winter_evaluate.py` — winter-specific evaluation.
- `src/winter_stage3.py`, `src/winter_stage4.py`, `src/winter_train_surrogate.py`,
  and `src/winter_validate_multistep.py` — winter model preparation and validation.

The four revised winter files (`winter_agents.py`, `winter_coordinated_mpc.py`,
`winter_coordinated_energyplus.py`, and `run_winter_remaining.py`) are taken from
`AgenticMPC_WinterIntegratedRevision(1).zip` and supersede the older versions in
`AgenticMPC_Final(3).zip`. Do not overlay the older WinterOnly patch on these files.

## Setup

Use a compatible Python environment, then install the listed packages:

```bash
python -m pip install -r requirements.txt
```

Install **EnergyPlus 24.1 separately** and make its `pyenergyplus` API available
in the Python environment. EnergyPlus is not a pip dependency in this project.

For LLM-enabled runs, set the API key in your local environment. For example,
copy `.env.example` to `.env` and set `DEEPSEEK_API_KEY` in your own local setup.
The scripts may require the variable to be exported by the shell; `.env` is a
reference template and is not automatically loaded by every script.

Never commit `.env`, real API keys, token-bearing logs, private occupancy data,
or files you do not have permission to redistribute.

## Offline tests

From the repository root:

```bash
# Windows Anaconda Prompt
set PYTHONPATH=src
python -m unittest discover -s tests -p "test_*.py" -v
```

```bash
# macOS/Linux
PYTHONPATH=src python -m unittest discover -s tests -p 'test_*.py' -v
```

The four included test modules currently contain **26 passing test cases** in the
packaging environment. These are offline unit/regression tests; they do not run
EnergyPlus or call the DeepSeek API.

## Inputs needed for full experiment reproduction

A clean checkout does not reproduce the reported results by itself. The workflows
expect externally supplied, correctly versioned assets, including as applicable:

- the canonical office EnergyPlus IDF;
- the Shijiazhuang CSWD EPW weather file;
- permission-cleared occupancy CSV files;
- trained surrogate `.joblib` models and their metadata;
- the winter held-out validation report;
- verified `integrated_001` fixed/rule/comfort outputs used by the
  `integrated_002` winter resume runner.

The winter December experiment replays the summer occupancy week. It is a
**counterfactual seasonal simulation**, not measured winter-occupancy validation.
The runner performs an offline preflight by default; `--execute` is required to
start EnergyPlus/API execution. Review all paths, hashes, inputs, and API costs
before executing.

## Version and provenance

`SOURCE_VERSION_MANIFEST.csv` records the source archive and SHA-256 hash for each
included Python file. The manifest makes clear which winter files came from the
integrated revision. Keep it updated whenever source files change.

Before public release, add an appropriate `LICENSE`, confirm redistribution
rights for all inputs, and document exact Python/package versions, EnergyPlus
installation details, model identifiers, prompts, random seeds, and input hashes.
