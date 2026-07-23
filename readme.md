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

The overview figure maps the project around payoff matrices, strategy updates, equilibrium analysis, and simulation reports so new experiments have a clear path through the code.

## Overview

Game Theory Simulation Toolkit collects model implementations and experiment runners for AM, KTH, SPI, and SR mechanisms. It is organized for repeated simulation: define model assumptions, run parallel experiments, and compare outputs with the saved spreadsheet and report artifacts.

## What Is Included

- `AMModel.py`, `KTHModel.py`, `SPIModel.py`, `SRModel.py`: mechanism-specific model definitions.
- `AM_parallel_main.py`, `KTH_parallel_main.py`, `SPI_parallel_main.py`, `SR_parallel_main.py`: parallel experiment entry points.
- `generic_routines.py`: shared helper routines for simulations.
- `action.xlsx`, `profit.xlsx`, `Q.xlsx`: input or output spreadsheets for experiment analysis.
- `Summary-8.pdf`, `Summary-9.pdf`: saved summary reports.

## Quick Start

1. `git clone git@github.com:Hik289/Game-theory.git`
2. `python -m venv .venv && source .venv/bin/activate`
3. `python -m pip install -U pip numpy pandas scipy openpyxl matplotlib`
4. Start with the model file for the mechanism of interest, then run its matching `*_parallel_main.py` script.

## Suggested Workflow

1. Start with the smallest runnable script or notebook listed above.
2. Keep raw data paths and credentials outside the repository.
3. Save generated figures, tables, and reports under the existing result folders.
4. When an experiment becomes stable, record the exact data window, parameters, and command used to reproduce it.

## Repository Map

- `assets/readme-figure.png`: README overview figure.
- Project scripts and notebooks: core research entry points.
- Result or report folders: generated artifacts used for analysis and review.

## Paper or Reference

No external paper link is currently attached to this project. For now, the code, notebooks, and notes in this repository are the primary reference artifact.

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Maintenance Notes

- Add a pinned environment file if this project is prepared for external installation.
- Keep large datasets outside Git and document where each script expects them locally.
- Prefer small, named experiment outputs over overwriting shared result files.
