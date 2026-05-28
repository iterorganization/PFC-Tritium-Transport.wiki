## Overview

PFC-Tritium-Transport is split into three concerns:

1. **Input handling** — parse CSVs, load materials, build `Bin` objects.
2. **Scenario / pulse sequencing** — assemble the time-domain sequence that drives every simulation.
3. **Transport backend** — HISP wraps FESTIM to solve the H/D/T diffusion–trapping PDE inside each bin.

```
                ┌──────────────────────────────────────────────────────┐
                │                 Input folder                         │
                │  input_table.csv  materials.csv  mesh.py             │
                │  <scenario>.py    temperature_models.py (optional)   │
                └───────────────────────┬──────────────────────────────┘
                                        │
                         ┌──────────────▼────────────────┐
                         │         CSVBinLoader          │
                         │  bins_from_csv/csv_bin_loader │
                         │  → Reactor(Bin, BinCollection)│
                         └──────────────┬────────────────┘
                                        │
              ┌─────────────────────────▼──────────────────────────┐
              │                   Bin  (csv_bin.py)                │
              │  flux_id, sim_id, material, thickness,             │
              │  cu_thickness, mode, location, surface_area,       │
              │  ion_scaling_factor, BinConfiguration              │
              └────────────┬──────────────┬─────────────────────┬──┘
                           │              │                     │
              ┌────────────▼───┐  ┌───────▼───────┐  ┌──────────▼───────────┐
              │  Material      │  │  Scenario     │  │  PlasmaDataHandling  │
              │  materials/    │  │  scenario.py  │  │  plasma_data_handling│
              │  materials.csv │  │  (Pulse list) │  │  (.dat flux tables)  │
              └────────────────┘  └───────────────┘  └──────────────────────┘
                                         │                     │
                         ┌───────────────▼─────────────────────▼────────┐
                         │              HISP  (hisp/src/)               │
                         │  new_mb_model.py  → FESTIM model             │
                         │  temperature functions, BCs, mesh, exports   │
                         └────────────────────────┬─────────────────────┘
                                                  │
                                    ┌─────────────▼──────────────┐
                                    │     Results (JSON + bp)    │
                                    │  results_<folder>/         │
                                    │  profiles_<folder>/        │
                                    │  checkpoints/              │
                                    └───────────────────────────-┘
```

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
