# ASTR 519 | Oceanus rotation periods

## Reproduce the presentation

NOTE: This file was created by Codex. I (Nick) took Atchuthan's Lomb-Scargle periodogram code and combined it with my reference cluster + contour plotting code, as we began working on the two tasks separately. 

Unzip and launch Jupyter **from this folder**. Use Python 3.12; these commands work on macOS or Linux:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab ASTR519_Oceanus.ipynb
```

In Jupyter, use **Restart Kernel and Run All Cells**. Keep `RECOMPUTE_PERIODS = False`. Once the environment is installed, this run needs no internet, Gaia login, or TESS downloads. It regenerates the figures from tables, not stored images. The notebook checks the exact 13 presentation names, one row per star, including 7 BF, 1 CM, 3 HM, and 2 LM.

### Outputs

- `oceanus_merged_out/rotation_period_color.png`: main period–color scatter plot.
- `oceanus_merged_out/rotation_period_color_cubic_all_clusters.png`: reference spline bands with the Oceanus overlay. `finalplot.png` is the higher-resolution version.
- `oceanus_merged_out/agreement_counts.csv`: 1σ, 2σ, and 3σ agreement counts and percentages.
- `oceanus_merged_out/project1/period_color_*.png`: group overlays, half-period and double-period comparisons, and the reference-only plot.

The nominal 1σ counts are **Coma Berenices 7/13, Hyades 7/13, M67 0/5, Group X 8/13, NGC 2547 3/11, and Praesepe 10/13**. Denominators are smaller when a cluster's reference sequence does not cover all Oceanus colors. The lower and upper percentages describe sensitivity to the interval `[P/2, 2P]`; they are not confidence intervals or a gyrochronology age fit.

## Saved intermediate and how it was made

`intermediate/oceanus_presentation_periods.csv` is the **13-row period–color table used for the presentation**, exported from the saved Project (1) results as recorded in the group's Final Version notebook. It holds `Type` (membership category), `Name` (target), `best_period_d` (adopted period in days), and `bp_rp` (Gaia BP−RP in magnitudes). It is the saved output of the slow measurement step, not a table of published periods or simulated values.

Project (1) searched public TESS light curves at MAST using Lightkurve, kept a selected light-curve product per star, and computed a Lomb–Scargle periodogram on a 10,000-point grid from 0.05 to 5 cycles/day. The notebook shows the sampling-window diagnostic and phase-fold plots and preserves the group's adopted per-target harmonic adjustments and cuts. Only the presentation targets feed the reference analysis. The Gaia table provides BP−RP; the archived BP−RP for HD 77006 A is supplied separately because it is absent from the group's checked-in Gaia CSV.

The same notebook contains the measurement code. To rerun it, set `RECOMPUTE_PERIODS = True` and restart/run all cells. This mode needs internet. It writes its candidate periods, plots, and product manifest to `oceanus_live_out/` without overwriting the intermediate or the reproduced presentation figures. A fresh search can time out or change product order; the exact product IDs for the historical presentation run were not frozen. Thus rerunning the archive search is **not** required to recover the presentation numbers. The light-curve and fold diagnostics are generated in the live mode, not in the offline comparison run.

## Input sources

- Oceanus membership: [Gagné et al. (2023), Table 1](https://doi.org/10.3847/1538-4357/acb8b7). Gaia matches and reference files as used in the [group repository](https://github.com/cray-qwater/Rotation-Periods-for-Oceanus-ASTR519). Astrometry and photometry: [Gaia DR3 archive](https://gea.esac.esa.int/archive/). HD 77006 A cross-identification: [SIMBAD](https://simbad.idia.ac.za/simbad/sim-id?Ident=HD%2077006).
- Time-series input for the optional rerun: [MAST TESS archive](https://archive.stsci.edu/missions-and-data/tess) via [Lightkurve](https://docs.lightkurve.org/).
- Praesepe: [Rampalli et al. (2021)](https://doi.org/10.3847/1538-4357/ac0c1e).
- Hyades: [Freund et al. (2020)](https://arxiv.org/abs/2006.05135).
- Group X: [Messina et al. (2022)](https://doi.org/10.1051/0004-6361/202142276).
- Coma Berenices: [Agüeros et al. (2025), machine-readable Table 2](https://arxiv.org/abs/2509.03461).
- NGC 2547: [Douglas et al. (2024), Table 4](https://doi.org/10.3847/1538-4357/ad0fe3), with [Irwin et al. (2008)](https://doi.org/10.1111/j.1365-2966.2007.12669.x) fallback periods.
- M67: [Gruner et al. (2023), Table C.4](https://doi.org/10.1051/0004-6361/202345942).

The two mislabeled files in the original group repository were renamed here: Rampalli is **Praesepe** and Messina is **Group X**. Their data were not changed. The notebook reads the Coma Berenices fixed-width table directly and skips the Gaia membership CSV when plotting reference clusters.
