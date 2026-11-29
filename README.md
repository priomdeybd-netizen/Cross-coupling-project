# Do reaction-yield models generalise to unseen ligands, additives and substrates?
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24656628.svg)](https://doi.org/10.5281/zenodo.24656628)

Code and results for the manuscript "Do reaction-yield models generalise to unseen ligands, additives and substrates? Out-of-distribution validation, ranking regret and uncertainty on cross-coupling high-throughput data".

Authors: Priom Dey (corresponding), Avro Talukder, Yuvraj Roy. Department of Chemistry, Shahjalal University of Science and Technology, Sylhet, Bangladesh.

## Contents

| Path | What it is |
| --- | --- |
| `notebooks/Yield_OOD_Colab.ipynb` | Google Colab notebook: random CV, leave-component-out CV, five models, ranking regret, conformal coverage, controls, figures |
| `notebooks/Yield_OOD_PartB_Colab.ipynb` | Part B robustness analyses: eight model families, ten partitions, level-wise recalibrated intervals, learning curves by number of training levels (Buchwald-Hartwig, structure-based) |
| `results/partB/` | Outputs of the Part B notebook (CSV, figures, `partB_summary.json`) |
| `results/run1/` | Output of the reported run: tables (CSV), figures (PNG and PDF) and `results_summary.json` for the Buchwald-Hartwig and Suzuki-Miyaura data |

## How to reproduce

1. Get the reaction data (not redistributed here):
   - Buchwald-Hartwig (Ahneman et al., Science 2018, 360, 186): `Dreher_and_Doyle_input_data.xlsx` from the `rxn_yields` repository of Schwaller et al. (Mach. Learn.: Sci. Technol. 2021, 2, 015016). It contains component SMILES.
   - Suzuki-Miyaura (Perera et al., Science 2018, 359, 429): the supplementary data file of that paper.
2. Open the notebook in Google Colab, choose Runtime, Run all (set `FAST_MODE = True` for a short test), and upload the data file(s) if the automatic download does not work. Random seed 42.

Environment of the reported run (Google Colab): numpy 2.4.6, pandas 2.2.3, scipy 1.16.3, scikit-learn 1.6.1, rdkit 2026.9.2, openpyxl 3.1.5.

## Notes on the results

- Buchwald-Hartwig: 3,955 reactions; components ligand (4 levels), additive (22), base (3), aryl halide (15); descriptors from RDKit (Morgan count fingerprint, 128 bits, plus 8 properties).
- Suzuki-Miyaura: 4,620 reactions with a yield and all components; the file gives component names, not structures, so the descriptor models there use text n-grams of the names and carry no chemistry. Only the identity-only results are interpreted in the manuscript. Reactant 1 appears twice in the table (name and short name) and was treated as two components in this run.
- The leave-ligand-out and leave-base-out results rest on only 4 and 3 held-out levels. Ranking regret was computed only for components with more than five levels.

## License

Code: MIT, see `LICENSE`. The reaction data belong to their original authors; please cite the original papers.

## How to cite

Archived on Zenodo: DOI [10.5281/zenodo.24656629](https://doi.org/10.5281/zenodo.24656629) (concept DOI [10.5281/zenodo.24656628](https://doi.org/10.5281/zenodo.24656628)). Repository: https://github.com/priomdeybd-netizen/Cross-coupling-project

## Notes and limitations
- The Suzuki-Miyaura file has component names only (no structures) and duplicate `Reactant_1` columns; its row count (4,620 vs 5,760 reported in the literature) was not verified. Treat those results as secondary.
- Part B learning-curve crossover points are indicative (large spread; confounded with number of reactions).
