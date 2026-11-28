# TESS Multiplanet Search Pipeline

A Jupyter notebook that searches light curves from NASA's Transiting Exoplanet Survey Satellite (TESS) for extra planets around stars that already have at least one known planet candidate.

## Why it matters

Many stars observed by TESS have one flagged planet candidate (a "TESS Object of Interest", or TOI). Some of them have more planets that the standard searches missed, especially around fainter stars. This pipeline was built to look for those missing planets. The search behind it led to 8 planet discoveries, published in *The Astronomical Journal*:

> Munavar Hussain, M. J., & Kunimoto, M. (2025). Eight New Candidate Multiplanet Systems among TESS Objects of Interest. *The Astronomical Journal*, 169(2), 91. [doi:10.3847/1538-3881/ad9a6c](https://doi.org/10.3847/1538-3881/ad9a6c)

## What the pipeline does

For each star (identified by its TESS Input Catalog number, or TIC ID):

1. **Get the data.** Downloads every TESS sector of the star's light curve from the Quick-Look Pipeline (QLP) using `lightkurve`, stitches the sectors together, and drops bad-quality points.
2. **Flatten it.** Removes slow brightness trends with a biweight filter (`wotan`, 0.4-day window), so only short dips like transits remain.
3. **Look up the star.** Gets stellar mass, radius and limb-darkening values from the TESS Input Catalog, through the `catalog_info` helper in Transit Least Squares (TLS).
4. **Recover the known planets.** Runs TLS near each known TOI period (within 10%), records the period, epoch, duration, depth and signal-to-noise, and then masks those transits out of the data.
5. **Search for new ones.** Runs a blind TLS search on what is left, for periods from 1 day up to half of the longest continuous stretch of data, and repeats up to 3 times, masking each new signal before the next search.
6. **Save everything.** Writes plots (raw light curve, detrended light curve, periodogram, phase-folded transit, transit locations) and CSV tables of the results into `Results/TIC <id>/`.

The last cells loop the search over a list of TIC IDs taken from the TOI catalog, skip stars with 5 or more sectors, and record any stars that fail.

Signals found this way still need vetting. In the published work, signals went through vetting before any were reported.

## What's in here

| File | What it is |
|---|---|
| `Pipeline (final version).ipynb` | The pipeline notebook |
| `toicatalogue.csv` | Snapshot of the TOI catalog used as input |
| `Results/` | Partial example outputs for three stars (full known-planet search results for TIC 231663901 only) |
| `SETUP_INSTRUCTIONS.md` | Step-by-step environment setup |

## How to run

```bash
conda create -n tess-pipeline python=3.9
conda activate tess-pipeline
conda install pandas numpy matplotlib scipy astropy
pip install lightkurve wotan transitleastsquares jupyter ipykernel
python -m ipykernel install --user --name=tess-pipeline
```

Open the notebook with the `tess-pipeline` kernel. Run the cells from the top down to the `run_search` definition, but skip the cell marked "DEAD CODE" (the old detrending function; it raises an error). Then, to search one star, call `run_search(<TIC ID>)`. The test cells along the way download data for TIC 278683844 as a check. An internet connection is needed to download light curves. Output goes to `./Results` (set by `RESULTS_BASE_PATH` in the first cell).

## Status

- The search method is the one used for the paper. I wrote the original pipeline in Python during my 2023-2024 internship at the MIT Kavli Institute for Astrophysics and Space Research.
- In late 2025 I cleaned up the notebook with help from an AI coding tool: replaced hard-coded paths, made the TLS results save to CSV, and added progress messages.
- Still open: a combined results table for vetting, removing the old detrending cell, and tidying the batch cells at the end (`error_ids` is never initialized, and one cell uses `TIC_IDS_LIST` before it is defined). Run those batch cells only after fixing them.

## Credits

Mohamed Jassim Munavar Hussain, advised by Dr. Michelle Kunimoto (MIT Kavli Institute). Built on [lightkurve](https://github.com/lightkurve/lightkurve), [wotan](https://github.com/hippke/wotan) and [Transit Least Squares](https://github.com/hippke/tls). TESS data from the QLP.
