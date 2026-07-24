# Game Theory Simulation Toolkit

<p align="center">
  <a href="#license"><img src="https://img.shields.io/badge/license-pending-0E7C66.svg" alt="License"></a> <a href="#paper-or-reference"><img src="https://img.shields.io/badge/paper-reference-1F4E79.svg" alt="Paper or reference"></a> <img src="https://img.shields.io/badge/language-Python-3776AB.svg" alt="Python">
</p>

<p align="center">
  <strong>Mechanism-design and auction simulation code with parallel experiment runners.</strong>
</p>

<p align="center">
  <img src="assets/readme-figure.png" alt="Game Theory Simulation Toolkit overview" width="100%">
</p>

**Figure 1.** The overview figure maps the project around payoff matrices, strategy updates, equilibrium analysis, and simulation reports so new experiments have a clear path through the code.

## Scope

This repository is organized as a conference-style research artifact for mechanism-design models and parallel experiment runners. Game Theory Simulation Toolkit collects model implementations and experiment runners for AM, KTH, SPI, and SR mechanisms. It is organized for repeated simulation: define model assumptions, run parallel experiments, and compare outputs with the saved spreadsheet and report artifacts.

The README is structured for fast inspection by reviewers and future collaborators: it states the artifact scope, the main entry points, the reproduction path, and the outputs that should be checked after a run.

## Artifact Contents

| Component | Role |
| --- | --- |
| `AMModel.py`, `KTHModel.py`, `SPIModel.py`, `SRModel.py` | mechanism-specific model definitions. |
| `AM_parallel_main.py`, `KTH_parallel_main.py`, `SPI_parallel_main.py`, `SR_parallel_main.py` | parallel experiment entry points. |
| `generic_routines.py` | shared helper routines for simulations. |
| `action.xlsx`, `profit.xlsx`, `Q.xlsx` | input or output spreadsheets for experiment analysis. |
| `Summary-8.pdf`, `Summary-9.pdf` | saved summary reports. |

## Reproduction Guide

1. `git clone git@github.com:Hik289/Game-theory.git`
2. `python -m venv .venv && source .venv/bin/activate`
3. `python -m pip install -U pip numpy pandas scipy openpyxl matplotlib`
4. Start with the model file for the mechanism of interest, then run its matching `*_parallel_main.py` script.

For a full rerun, record the data window, random seed, software versions, machine type, and command used for each experiment. Keep raw datasets outside Git unless they are small public fixtures.

## Experimental Workflow

| Stage | What to Check |
| --- | --- |
| Setup | Confirm local data paths, environment packages, and any MATLAB or notebook paths before running experiments. |
| Run | Execute the smallest script or notebook first, then scale to the full experiment once outputs match expectations. |
| Inspect | Compare generated figures, logs, tables, and saved result folders against the intended analysis. |
| Extend | Add new experiments as separate scripts or notebooks with explicit names instead of overwriting existing artifacts. |

## Expected Outputs

- Recreated figures, tables, notebooks, reports, or saved result files from the listed entry points.
- A clear mapping from each experiment command to its generated output location.
- Updated notes when a script depends on local data, private paths, or external software.

## Paper or Reference

No external paper link is currently attached to this project. For now, the code, notebooks, and notes in this repository are the primary reference artifact.

## Citation

If this repository supports academic work, cite the linked paper when available. Otherwise cite the repository version used in your experiment.

```bibtex
@misc{game_theory_artifact_2026,
  title = {{Game Theory Simulation Toolkit}},
  author = {Hik289},
  year = {2026},
  howpublished = {\url{https://github.com/Hik289/Game-theory}},
  note = {Research artifact}
}
```

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Reviewer Notes

| Item | Status |
| --- | --- |
| Code | Included in this repository. |
| Data | Expected to be configured locally unless a small fixture is committed. |
| Environment | Base dependencies are listed in the reproduction guide; pin a lockfile for archival release. |
| Results | Store generated artifacts under the existing result, report, log, or output folders. |
