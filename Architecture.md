## Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/8a535db8-9faa-4f1c-93eb-e213a21f32a8"
       width="600"
       alt="PFC-Tritium-Transport workflow"><br>
  <em>Figure 1: PFC-Tritium-Transport workflow</em>
</p>


The tool has three top-level stages: **data preparation**, **simulation** (via HISP/FESTIM), and **post-processing**.

### 1. Data preparation — inside PFC-Tritium-Transport

**Input folder** (`input_table.csv`, `materials.csv`, `scenario.py`, `mesh.py`, `temperature_models.py`) defines the geometry, materials, and pulse sequence for a campaign.

**Auto-binning** (optional, `binning/auto_binning.py`) takes plasma edge code output (e.g. SOLPS-ITER) and reactor coordinates and produces the binned flux/energy/heat-load tables used by `PlasmaDataHandling`. This step is run once per plasma scenario; its output (`.dat` files) is referenced from `scenario.py`.

**`PlasmaDataHandling`** (`plasma_data_handling/`) combines the binned data files with the pulse sequence from `scenario.py` to produce time- and bin-resolved flux and heat-load callables for every pulse type.

**`ImplantationCalculator`** (`implantat
<img width="3504" height="2844" alt="workflow_PFCTT" src="https://github.com/user-attachments/assets/0bf80f3c-0782-40a7-b010-f55eea8af13d" />
ion_calculator.py`) derives $R_p$, $\sigma$, and the reflection coefficient $\gamma$ from TRIM-based empirical fits using the energy and angle columns in the binned data. Results are attached to each `Bin` object before the simulation runs.

### 2. Simulation — HISP + FESTIM

The **Runner** (`run_on_cluster/slurm_folder_jobs.sh` for cluster, `main.py` for local) submits one job per simulation ID. Each job calls **HISP**'s Simulation Builder, which assembles a FESTIM hydrogen-transport model for that bin (mesh, BCs, traps, temperature function, Gaussian source) and runs it. Bins are independent and can run in parallel.

Per-bin outputs — retention over time, concentration profiles $C(x,t)$, and surface fluxes — are written as JSON files back to the input folder.

### 3. Post-processing — Final Results

Post-processing scripts (e.g. `cm_retention_analysis.py`, `depth_penetration.py`) aggregate per-bin JSON results into campaign-level outputs: total inventory over time, a poloidal retention map, and cumulative permeation.

---

## Module responsibilities

| Module / file | Role |
|---|---|
| `bins_from_csv/csv_bin_loader.py` | Reads `input_table.csv` with flexible column matching; instantiates `Bin` objects |
| `bins_from_csv/csv_bin.py` | `Bin`, `BinCollection`, `Reactor`, `BinConfiguration` dataclasses |
| `materials/materials_loader.py` | Parses `materials.csv` (supports horizontal/transposed layout) into `Material` objects |
| `materials/materials.py` | `Material` and `Trap` dataclasses |
| `scenario.py` | `Pulse` and `Scenario` classes; pulse shape logic (`classic`, `steps`, `timing`) |
| `plasma_data_handling/main.py` | `PlasmaDataHandling` — translates pulse type + bin index + time into scalar flux/heat values |
| `plasma_data_handling/helpers.py` | `periodic_pulse_function`, `periodic_step_function` — time-shape interpolators |
| `implantation_calculator.py` | Computes implantation range, width, and reflection coefficient from energy/angle |
| `meshing/bin_meshing.py` | `MeshBin` — links a sim_id to a vertex array |
| `run_on_cluster/run_new_csv_bin.py` | Main entry point per bin: loads everything, calls `NewModel.run_bin()`, writes JSON |
| `run_on_cluster/run_bin_from_folder.py` | Local runner (called by `main.py`); delegates to `run_new_csv_bin.py` |
| `run_on_cluster/run_bin_functions.py` | `load_scenario_variable()` — dynamically imports a Python variable from a scenario file |
| `run_on_cluster/resolve_input_dir.py` | Resolves bare folder names to absolute paths |
| `hisp/src/hisp/festim_models/new_mb_model.py` | Builds and runs the FESTIM H-transport model |
| `main.py` | Interactive local runner (prompts for folder + sim_id) |

---

## Why this separation exists

- **HISP** is the simulation engine. It knows about FESTIM, meshes, and PDEs, but nothing about ITER-specific geometry or scenarios.
- **PFC-Tritium-Transport** is the data layer. It defines bins, materials, scenarios, and plasma data files. It passes fully resolved objects (fluxes as callables, temperature functions, `Bin` dataclasses) to HISP.
- This means HISP can be updated independently without touching scenario or bin definitions, and vice versa.

---

## How to plug in a different transport backend

`run_new_csv_bin.py` calls:

```python
from hisp.new_model import NewModel
my_new_model = NewModel(scenario, plasma_data_handling, bins_meshes, ...)
model, quantities = my_new_model.run_bin(target_bin, exports=True, folder=checkpoints_dir)
```

To replace HISP with another solver:

1. Implement a class (or function) that accepts a `Bin`, a `Scenario`, a `PlasmaDataHandling`, and an optional mesh dictionary.
2. Return a `quantities` dict with at least a `"t"` time array and scalar result arrays (matching the JSON schema in [Results](Results.md)).
3. Replace the `NewModel` import and the `run_bin()` call in `run_new_csv_bin.py`.

The rest of the pipeline (CSV loading, scenario building, JSON output) is backend-agnostic.