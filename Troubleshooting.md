---

## `plasma_data_handling not found in scenario file`

```
ERROR: plasma_data_handling not found in scenario file!
  Scenario: <folder>/<name>.py
```

**Causes:**
1. The scenario file has a wrong path to a `.dat` flux data file — `pd.read_csv()` fails silently during import and `plasma_data_handling` is never assigned.
2. The scenario file does not define a module-level variable named `plasma_data_handling`.

**Fix:**
- Check every `pd.read_csv(...)` call in the scenario file. Run the scenario file interactively to see the actual error:
  ```bash
  conda activate PFC-TT
  python scenarios/my_scenario.py
  ```
- Verify that the `data_folder` path is correct **relative to the working directory from which you run the runner** (usually the repo root).
- Ensure `plasma_data_handling` is defined at module level (not inside a function or `if __name__ == "__main__"` block).

---

## `Error: $INPUT_DIR/mesh.py not found`

```
Error: /path/to/my_input_folder/mesh.py not found!
```

**Cause:** `slurm_folder_jobs.sh` treats `mesh.py` as required.

**Fix:** Create a `mesh.py` in the input folder. Use the template from [`input_files_example/mesh.py`](../input_files_example/mesh.py). At minimum it must expose `BINS_MESHES = {}` (empty dict → HISP generates default meshes for all bins).

---

## `Scenario contains BAKE/Bake+GDC pulses but baking_temp was not set`

```
ValueError: Scenario contains BAKE/Bake+GDC pulses but baking_temp was not set.
```

**Fix:** Pass `baking_temp=<value_in_K>` to the `Scenario` constructor:

```python
scenario = Scenario(pulses=[…, bake], baking_temp=493.15)
```

---

## `GDC sub-pulse duration exceeds baking active duration`

```
ValueError: GDC sub-pulse duration (Xs) exceeds baking active duration (Ys).
```

**Fix:** Ensure `gdc_ramp_up + gdc_steady_state + gdc_ramp_down ≤ ramp_up + steady_state + ramp_down` for any `Bake+GDC` pulse.

---

## `Bin.material must be a Material instance`

```
TypeError: Bin.material must be a Material instance.
```

**Cause:** The material name in `input_table.csv` does not match any key in `materials.csv`.

**Fix:**
- Check the `Material` column in `input_table.csv` for typos.
- Check `materials.csv` for the correct `Material_name` value.
- Material matching is case-insensitive but requires an exact name (after normalisation).

---

## `CSVBinLoader` raises `FileNotFoundError` for materials.csv

```
RuntimeError: Failed to load materials from input_files/materials.csv: …
```

**Cause:** When using a custom `--input-dir`, the materials file is looked for at the default path `input_files/materials.csv` if not found in the specified folder.

**Fix:** Place `materials.csv` inside your input folder. The loader will then pick it up automatically.

---

## `rtol` / `atol` convergence failures (FESTIM solver diverges)

Symptoms: long runtimes, the `.out` log shows many Newton iterations, or the run terminates with a PETSc/FESTIM error.

**Common fixes:**
- Tighten the mesh near the plasma-facing surface in `mesh.py` (decrease `h0`, e.g. from `1e-8` to `5e-10`).
- Reduce `FP max. stepsize (s)` in `input_table.csv` (e.g. from 5 s to 1 s).
- Reduce `atol` (e.g. `1e9` instead of `1e12`).
- Check that the temperature at x=0 is physically reasonable — very high temperatures with thin boron layers can cause stiffness.

---

## `conda env create` stalls or fails with channel priority error

```
PackagesNotFoundError / UnsatisfiableError
```

**Fix:** Set flexible channel priority before creating the environment:

```bash
conda config --set channel_priority flexible
conda env create -f PFC-TT.yml
```

---

## `ModuleNotFoundError: No module named 'hisp'`

**Cause:** HISP was not installed, or it was installed in a different Python environment.

**Fix:**
```bash
conda activate PFC-TT
pip install --no-deps git+https://github.com/AdriaLlealS/hisp.git@main
```

Verify:
```bash
python -c "import hisp; print(hisp.__file__)"
```

---

## `PFC_TT_PATH` not found / import errors for `bins_from_csv`

**Cause:** `run_new_csv_bin.py` sets `PFC_TT_PATH` automatically from the script's location. If you run it from an unexpected directory, the auto-detection may fail.

**Fix:** Set the variable explicitly in the conda environment (recommended):

```bash
conda env config vars set PFC_TT_PATH="/absolute/path/to/PFC-Tritium-Transport"
conda deactivate && conda activate PFC-TT
```

---

## Multiple scenario files found in input folder

```
[WARN] Multiple scenario candidates: ['scenario_a.py', 'scenario_b.py']. Using scenario_a.py
```

**Cause:** More than one `.py` file (other than `mesh.py` and `temperature_models.py`) exists in the input folder.

**Fix:** Keep exactly one scenario file per input folder. Remove or rename the others, or use a subfolder structure.
