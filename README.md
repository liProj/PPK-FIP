# PPK-FIP

**Pseudo-processive kinetics with a fingerprint-informed prior** for
lipase-catalysed trimethylolpropane (TMP) esterification.

Canonical repository: https://github.com/liProj/PPK-FIP

The repository was renamed from `Biomass` to the method name to avoid confusion
with the journal. The original analysis remains in the history at commit
`01c5673083963887e8e5f47792dcddfa797dc96a`.

## Revised reproducibility package

Download [PPK-FIP-v2026.12.09.zip](PPK-FIP-v2026.12.09.zip), extract it, and
follow [ENVIRONMENT.md](ENVIRONMENT.md). The archive includes revised source
code, digitised input data, per-observation predictions, 10-seed predictions,
all six forward-window scores, numerical audits and exact environment locks.
It preserves the validated December 7 numerical evidence under a method-named
December 9 packaging version.

```sh
cd PPK-FIP-v2026.12.09
python -m pip install -r requirements-tables.txt
python verify_files.py
python reproduce_tables.py
```

This quick path regenerates the reported tables without training or a GPU.
It checks source-equal LOTO RMSE (ORIG 2.6210593858; PPK-FIP 2.1184570037),
4/4 improved sources, 109/145 improved time folds, and every supplied
method/window score. It writes `regenerated/validation.json`.

| Training window | ORIG | PPK-FIP | ORIG-GP | PPK-FIP-GP |
|---|---:|---:|---:|---:|
| 35% | 10.42 | 18.79 | 10.41 | 18.83 |
| 40% | 9.70 | 11.50 | 9.85 | 11.51 |
| 50% | 8.12 | 8.13 | 8.17 | 8.14 |
| 60% | 6.53 | 6.75 | 6.67 | 6.75 |
| 65% | 6.73 | 6.75 | 6.84 | 6.70 |
| 70% | 6.15 | 5.91 | 6.22 | 5.88 |

Scores are equal-source means of profile RMSE in molar percentage points.
The 35% window includes eight eligible profiles; other windows include nine.
LOTO PPK-FIP-GP/ORIG-GP RMSE is 1.53/1.59. Short windows remain a challenging
extrapolation setting; the hybrid is not uniformly better than ORIG-GP.
Source-level inference is limited to four literature sources; see the package
README for conditional intervals and exact-test resolution.

## Environment and traceability

[ENVIRONMENT.md](ENVIRONMENT.md) documents Python, hardware, dependencies,
reproduction commands, Linux requirements and the separately acquired TabICL
checkpoint. [requirements.lock](requirements.lock) and
[requirements-core.lock](requirements-core.lock) preserve the scientific run's
resolved package versions. [SHA256SUMS.txt](SHA256SUMS.txt) identifies the archive;
its internal SHA256SUMS.json covers individual files. Downloaded copies can be
verified and retained independently of the hosting service.

## Initial analysis

The root [code](code), [data](data), [figures](figures), [results](results) and
[paper](paper) directories preserve the initial analysis. Its original
dependency lists are requirements.txt and requirements-ml.txt. Use the revised
package for the updated source-held-out selection, source-equal statistics and
six forward windows; do not mix the two sets of scores or manuscripts.

The concentration profiles derive from the supplementary tables of
Nishimura et al. (2026), [DOI: 10.3390/biomass6010012](https://doi.org/10.3390/biomass6010012),
which credit the underlying experimental studies. The input CSV and source
provenance are included. No new licence grant is made by this packaging update;
existing third-party rights remain applicable.
