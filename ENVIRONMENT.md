# Running environment

## Regenerate revised prediction tables (no training)

Requires Python 3.12 and NumPy/pandas. The scientific run used NumPy 2.3.5
and pandas 3.0.6; these versions are pinned in `requirements-tables.txt`.
No GPU, network access, external checkpoint or full job cache is needed after
installation and extraction. From the extracted `PPK-FIP-v2026.12.09` directory:

```sh
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements-tables.txt
python verify_files.py
python reproduce_tables.py
```

The table script checks all supplied equal-source method/window scores at
1e-10 tolerance and writes `regenerated/validation.json`. Expected LOTO RMSE:
ORIG 2.6210593858, PPK-FIP 2.1184570037; four sources improve, and 109/145
time folds improve. The six forward training windows are 35, 40, 50, 60,
65 and 70 percent of each profile's final observation time. The first window
contains eight eligible profiles and the others nine.

## Full scientific fitting environment

The fits were run on ASUS GX10 (NVIDIA GB10), Linux ARM64, Python 3.12.
`requirements.lock` is the resolved scientific package inventory;
`requirements-core.lock` is its mechanistic/core subset. The same files
appear under `run/` in the extracted package. Key versions are NumPy 2.3.5,
SciPy 1.18.1, pandas 3.0.6, Numba 0.68.1, scikit-learn 1.9.1, PyTorch 2.9.1
and TabICL 2.0.3. These locks describe the original Linux ARM64 environment;
wheel availability and GPU support must be checked for other platforms.

The staged runner uses POSIX `fcntl` and directory fsync and therefore requires
Linux (or a compatible POSIX environment); it does not run natively on Windows.
`run/engine.py` sets OMP/OpenBLAS/MKL/Numba thread counts to one per worker.
From a fresh extracted directory on Linux:

```sh
python -m pip install -r run/requirements.lock
python run/plan.py
python freeze_code.py
python run/runner.py --workers 8
```

Planning and freezing do not fit models. The last command launches the expensive
staged experiment suite and writes results, state, logs and backups in this
directory. Existing valid job caches are reused on restart. Do not use `--probe`
for a fresh run; it expects a separate recovery job plan.

The TabICL jobs require `weights/tabicl-regressor-v2-20260212.ckpt` acquired
separately from the TabICL authors under its applicable terms. Automatic download
is disabled in the runner. Without this checkpoint those jobs will fail; saved
predictions in this package still allow all published tables to be regenerated.
Audits retain original provenance paths and require adapting ROOT for a fresh
audit/refit. Full historical job caches are not bundled. The main job runner's
outputs and supplementary audit results are distinct; a new full run is not
claimed to have been completed as part of this packaging update.

The original repository root `code/`, `results/`, `paper/` and `requirements.txt`
belong to the initial analysis. Revised prediction scores must be regenerated
from the versioned revision package, not mixed with legacy scoring conventions.
