# LoRA Spectra

Can you tell whether a LoRA fine-tune is good **by looking only at the eigenvalues of its weights**?

This project studies the singular-value spectra of LoRA adapters (ΔW = BA) against random-matrix-theory
null models (Marchenko–Pastur, heavy-tailed power laws) and tests whether spectral metrics predict
adapter quality, overfitting, or task, with no evaluation data needed.

See `docs/research-plan.md` for the question, hypothesis and plan, and
`../Ideas/math-research-ideas.html` (idea #1) for the original idea.

## Status

Phase 0: setup and RMT foundations.

## Layout

```
src/loraspectra/  reusable package code (spectra, RMT null models, metrics)
scripts/          runnable scripts (adapter download, experiments)
notebooks/        exploration and derivations
docs/             research plan, notes, paper drafts
data/             downloaded adapters and caches (not committed)
outputs/          figures and results (not committed)
tests/            pytest tests
```

## Setup (Windows)

The virtual environment lives outside OneDrive so OneDrive doesn't sync thousands of package files:

```powershell
py -3.12 -m venv $env:USERPROFILE\.venvs\loraspectra
& $env:USERPROFILE\.venvs\loraspectra\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -e ".[dev]"
pytest
```
