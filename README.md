# AiSE-Hack Runtime Rebel's

Earlier work from team Runtime Rebels for AISEHack 2.0, a Kaggle-style competition on predicting polymer properties from SMILES strings. The repo has two Kaggle notebooks, each one a single self-contained script that trains models and writes `submission.csv`.

## What the pipeline does

- Reads `train.csv` and `test.csv` (long format, one row per polymer and `target_type`). The code trains on two target types, `tg` and `egc`.
- Canonicalizes the SMILES and computes Murcko scaffold IDs so the cross-validation folds are grouped by scaffold (6 folds, several fold seeds).
- Builds feature sets with RDKit: fingerprints, descriptor counts, several "backbone" feature groups (flexibility, conjugation, bond types, rings, volume), topology features, dimer-junction features, known Tg group features, and cross-target features. 3D conformer features were dropped from these notebooks.
- Trains a model plan per target: Ridge (`tg`) or BayesianRidge (`egc`) on count features, LightGBM on each feature set, a character-level neural net on the SMILES, and a small graph neural net. XGBoost, CatBoost and ExtraTrees variants exist but are switched off by default.
- Chooses blend weights from the out-of-fold predictions, then runs a pseudo-labeling pass on confident test rows (blend weight 0.3) before writing the submission.
- Caches built features to disk so a restarted Kaggle session does not repeat feature engineering.

## Notebooks

| File | Notes |
| --- | --- |
| `notebook0c645ff4ab.ipynb` | The "consolidated pipeline". Header comments explain which earlier runs it was merged from and why the 3D block was removed. |
| `notebook99904b297a.ipynb` | The "consolidated peak pipeline". Same base, plus randomized-SMILES augmentation for the character model and a joint multi-task character model (`mtl_char`) added as an extra blend candidate. |

## Tech stack

Python, RDKit, PyTorch, scikit-learn, LightGBM, pandas, NumPy. The notebooks install missing packages themselves.

## Running

Meant to run on Kaggle. `find_input_dir()` looks for a folder with `train.csv` and `test.csv` under `/kaggle/input` (including `aisehack-2-0` and a few other known names) or the current directory. Upload the notebook, attach the competition data, and run all. The submission is written to `/kaggle/working/submission.csv`, or `submission.csv` in the current directory if that folder does not exist.

## License

See `LICENSE.md` (ANRF Open License).
