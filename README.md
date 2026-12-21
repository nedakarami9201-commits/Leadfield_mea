# Lead-field design of a bifunctional microelectrode array for whole-organoid electrophysiology

Simulation code and figure data for the manuscript

> N. Karami, *Lead-field design of a bifunctional microelectrode array for
> whole-organoid electrophysiology* (submitted).

A planar microelectrode array (MEA) with two 200 µm × 700 µm macroelectrodes and
nine 30 µm microelectrodes is analysed with lead field theory, so that the
electrode layout can be designed before fabrication. All problems are solved
with a cell-centred finite-volume method on a graded grid (NumPy, SciPy, PyAMG).

## Contents

```
code/   simulation scripts
data/   the data underlying all figures of the manuscript
```

| Script | What it computes | Output |
|---|---|---|
| `code/leadfield_200x700.py` | Lead field by Helmholtz reciprocity: uniformity CV and sensitivity ratio S against electrode gap and organoid size; solver verification | `data/leadfield_sweep_200x700.csv` |
| `code/frequency_domain_200x700.py` | Impedance, potential and current density from 10 kHz to 10 MHz, in global (macro–macro) and local (micro–macro) mode, with an optional electrode double layer | `data/fd_cases/*.npz` |
| `code/make_fd_figures.py` | Figures and one CSV per figure from the frequency-domain cases | `data/figure_data/*.csv` |
| `code/contraction_200x700.py` | Impedance change for 1, 2 and 5 % isotropic shrinkage of the organoid | `data/contraction_impedance.csv` |

### Data files

- `data/leadfield_sweep_200x700.csv` — one row per case: mode, organoid diameter, electrode gap, CV, S, number of cells, iterations and the conservation error of the solve.
- `data/contraction_impedance.csv` — gap, resting and contracted diameter, contraction in per cent, impedance and its change.
- `data/figure_data/fig01…fig17*.csv` — the plotted values of each figure.
- `data/fd_cases/*.npz` — the raw frequency-domain solutions the figures are made from.

## Model

| Item | Value |
|---|---|
| Well (medium) | 4 mm × 4 mm × 1.5 mm, σ = 1.5 S/m, εr = 80; insulating walls and top |
| Organoid | sphere resting on the substrate, 0.5–1.0 mm, σ = 0.1 S/m, εr = 50 |
| Macroelectrodes | 200 µm × 700 µm, inner gap 0.25–2.5 mm (fabricated: 1.0 mm) |
| Microelectrode | 30 µm |
| Uniformity criterion | CV ≤ 0.30 |

Only half of the domain is solved, using mirror symmetry.

## Installation

Python 3.10 or newer.

```bash
pip install numpy scipy pandas matplotlib pyamg
```

## Reproducing the results

```bash
cd code
python leadfield_200x700.py --quick        # one case, about 20 s: checks the installation
python leadfield_200x700.py                # gap sweep, verification and figures (about 10 min)
python frequency_domain_200x700.py         # all frequency-domain cases (about 1.5-2 h), resumable
python frequency_domain_200x700.py --only g1000_global_d500
python frequency_domain_200x700.py --part 1/2   # split the cases over two machines
python make_fd_figures.py                  # figures and per-figure CSV files
python contraction_200x700.py              # contraction cases (about 30 min)
python contraction_200x700.py --plot       # figure only, from the CSV
```

The scripts write their outputs next to themselves; the copies in `data/` are the
ones used for the manuscript.

### Solver verification

`leadfield_200x700.py` checks the solver three ways: the spreading resistance of
a disc electrode against the analytical value 1/(4σa), reciprocity against a
direct forward simulation, and grid independence.

## Use of AI tools

The code was written with the help of Claude (Anthropic), following the model,
the method and the parameters defined by the author. All results were checked by
the author.

## Licence

MIT, see `LICENSE`.
