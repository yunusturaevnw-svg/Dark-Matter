# Primordial helium and deuterium as probes of neutrino heating by dark matter — code and data

Code and data files that reproduce every number, table and figure of the Letter
*Primordial Helium and Deuterium as Probes of Neutrino Heating by Dark Matter*
(Y. Turaev, B. Ahmedov, C. Yuan, J. Rayimbaev; submitted to Physical Review Letters) and of its Supplemental Material.

All scripts, result files and this README are in one folder; the scripts read and write their data files in this
folder.  Five subfolders hold input tables and cached runs:

```
astro/        Fermi-LAT 4LAC catalog tables (DR3, DR2, first release) used in the transparency test
bbn_data/     PRIMAT nuclear-rate tables (from PRyMordial 725d8a8)
nudec_data/   weak-rate and QED tables (from nudec_BSM 9f1824e)
class/        CLASS runs (matter power spectra, lensed C_l)
pulses/       individual response-function (pulse) runs
```

## Quick start

Regenerating all numbers, tables and figures from the delivered data takes about a minute:

```
pip install -r requirements.txt
python3 make_numbers.py                                    # -> output/tex/, output/supplemental/
python3 figures.py 1 2 3 S_blazar S_complementarity S_class # -> output/figures/
```

`output/tex/numbers.tex` holds the macros with every number quoted in the Letter, `output/tex/tab_bounds.tex` is
Table I, and `output/supplemental/tab_*.tex` are the Supplemental tables.

## Scripts

Each script does one task; its stages are selected with a mode argument (`python3 script.py MODE`, listed in the
docstring of each script). Library modules: `common.py` (constants and file layout), `nudec.py` (thermal solver:
temperature closure `Model` and the temperature + chemical-potential closure `ModelMu` used for all results),
`bbn_net.py` (nucleosynthesis network), `likelihood.py` (compressed CMB + BBN likelihood).

| script | modes | output |
|---|---|---|
| `thermal.py` | `control`, `tol`, `export`, `nuclear`, `uvcap`, `rscan`, `classbg`, `wb` | control_models.json, solver_tol.json, bbn_benchmarks.csv, thermal_history_mu_*.csv, nuclear.json, uvcap.json, rscan.json, classbg.json, wb_response.json |
| `response.py` | `pulses [kind]`, `flux`, `kernel` | pulses/, response.json, bridge_flux.npz, kernel.json |
| `linx_bbn.py` | `models`, `closure`, `pulses` | linx_models.json, bbn_external.csv, spectral_closure.json, linx_pulses.json |
| `spectral.py` | `moment`, `direct`, `weak`, `linx` | spectral_moment*.{json,npz}, spectral_relax.csv, spectral_hist.npz, spectral_meta.json, spectral_linx.json |
| `roots.py` | `table`, `plane` | mass_table.json, plane.json |
| `stats.py` | `mass`, `plane`, `sens` | stats.json, mass_roots.csv, plane_stats.json, stats_sensitivity.json |
| `forecast.py` | `pairs`, `run` | pairs.json, forecast.json |
| `class_cmb.py` | `pk ...`, `pk-one TAG`, `drag`, `renorm TAG`, `cl` | class/*.npz, class/drag_*.{csv,json}, class_cl.json |
| `planck_lite.py` | (none), `fit`, `check prior\|noprior`, `compress` | planck_lite.json, planck_lite_fit.json, planck_lite_check.json, planck_lite_compressed.json |
| `blazar.py` | (none) | blazar.json (incl. index-test robustness), blazar_sources.csv |
| `figures.py` | `1 2 3 S_blazar S_complementarity S_class` | output/figures/*.pdf, *.png (and class_metrics.json) |
| `make_numbers.py` | (none) | output/tex/numbers.tex, tab_bounds.tex; output/supplemental/numbers.tex, tab_*.tex |

## Full rerun

`thermal.py control/export/nuclear/uvcap/rscan/classbg/wb` -> `response.py pulses, flux, kernel`
-> `spectral.py moment` -> `linx_bbn.py models, closure` -> `spectral.py direct, weak, linx` -> `linx_bbn.py pulses`
-> `roots.py table, plane` -> `stats.py mass, plane` -> `forecast.py pairs, run` -> `class_cmb.py pk ..., drag, renorm, cl`
-> `planck_lite.py`, `planck_lite.py fit`, `planck_lite.py check prior|noprior`, `planck_lite.py compress`
-> `stats.py sens` -> `blazar.py` -> `figures.py` -> `make_numbers.py`.

The thermal solver runs take hours to days on a few cores, the statistics (`stats.py`) about one hour per mode with
two processes (`NPROC` sets the number of worker processes; use `OMP_NUM_THREADS=1`).  Full evaluations are cached in
`cache_eval/`, created on first use.  The delivered `wb_response.json` was made with `NUDEC_MU=0 python3 thermal.py wb`
(only its omega_b shape enters the likelihood, anchored to the PRIMAT values).

## External tools and data

- CLASS 3.2.5 (`pip install classy==3.2.5`)
- LINX, commit bfba07c (github.com/cgiovanetti/LINX); set `LINX_DIR` to the checkout (needs JAX)
- Planck 2018 plik_lite data files (as distributed with github.com/heatherprince/planck-lite-py, from the Planck
  Legacy Archive); set `PLANCK_LITE_DIR`. Only the data files are read, by our own implementation.
- Fermi-LAT 4LAC catalog tables (in `astro/`; Ajello et al. 2020, ApJ 892, 105; Lott et al. 2020, arXiv:2010.08406;
  Ajello et al. 2022, ApJS 263, 24)

Tested with Python 3.13, numpy 2.5, scipy 1.18, pandas 3.0, matplotlib 3.11, openpyxl 3.1, jax 0.12.
