# Physics Lab & Simulations

Reproducible Python plotting, curve-fitting, and numerical simulation scripts maintained by **Tushar Sharma** (M.Sc. Computational Physics, IIT Kanpur).

This repository serves two purposes:
1. **Experimental Physics:** Clean data-analysis scripts with propagated uncertainties, weighted curve fits, residual plots, and publication-ready figures.
2. **Simulations & Mini-Projects:** Self-contained visual explorations across nonlinear dynamics, statistical mechanics, classical/fluid systems, quantum mechanics, and optics.

## Repository Structure

| Folder | Contents |
| :--- | :--- |
| `templates/` | Reusable Matplotlib styling presets and `scipy.optimize.curve_fit` + residual plotting templates |
| `experimental-labs/` | Chronological lab directories (`YYYY-MM_experiment-name/`) containing analysis code, light sample data, output plots, and a brief result summary |
| `simulations/` | Standalone numerical experiments grouped by physics subfield |
| `mini-projects/` | Multi-file coursework and exploratory physics projects |
| `assets/showcase/` | Selected high-resolution figures featured in this README |

## Per-Folder Convention

Each experiment or simulation directory is kept self-contained:
- `analysis.py` or `analysis.ipynb` — main script or notebook
- `data/` — small CSV/TXT datasets (oversized raw captures are excluded via `.gitignore`)
- `figures/` — exported `.png` (300 DPI for web) and `.pdf` (vector graphics for LaTeX reports)
- `README.md` — concise summary listing the physical model, key assumptions, parameters, and final measured result with uncertainty

## Quickstart

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run any standalone template or simulation directly from the repository root, for example:

```bash
python templates/curve_fit_with_residuals.py
```

## Tech Stack

- **Python 3** — NumPy, SciPy, Matplotlib, Pandas
- **Workflow** — Local Python scripts, Google Colab notebooks, and vector exports for LaTeX reports

## Companion Repositories

This repository intentionally excludes:
- Quick throwaway syntax tests and casual experiments (kept in a separate scratchpad repository)
- Textbook-specific chapter notes and numbered exercises (kept in the *Computational Physics by Mark Newman* repository)
- Full-scale standalone ML and research repositories
