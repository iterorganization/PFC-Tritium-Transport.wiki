Welcome to the PFC-Tritium-Transport wiki!

**PFC-Tritium-Transport** estimates hydrogen (H/D/T) inventory in Plasma Facing Components for custom reactor and plasma scenarios. It drives [FESTIM](https://github.com/festim-dev/FESTIM) simulations through the [HISP](https://github.com/AdriaLlealS/hisp) backend, assembling bin geometry, material properties, and pulse sequences from a compact set of CSV and Python input files.

---

## Installation

```bash
# 1. Clone
git clone --branch main https://github.com/iterorganization/PFC-Tritium-Transport.git
cd PFC-Tritium-Transport

# 2. Ensure flexible channel priority (required for setuptools resolution)
conda config --set channel_priority flexible

# 3. Create environment (pins FESTIM, FEniCSx, PETSc, pandas, numpy, …)
conda env create -f PFC-TT.yml
conda activate PFC-TT

# 4. Register the repo path (needed by HISP at runtime)
conda env config vars set PFC_TT_PATH="$(pwd)"
conda deactivate && conda activate PFC-TT

# 5. Install HISP and h_transport_materials
pip install --no-deps git+https://github.com/AdriaLlealS/hisp.git@main
pip install h_transport_materials
```

See [README.md](../README.md) for full prerequisites.

---

## Getting started

A complete working example is in [`input_files_example/`](../input_files_example/).

```bash
conda activate PFC-TT
python main.py
# Input folder name: input_files_example
# Simulation ID    : 1
```

---

## Wiki pages

| Page | Contents |
|------|----------|
| [Architecture](Architecture.md) | Data flow, module responsibilities, plugging in a new backend |
| [Input-Files-Reference](Input-Files-Reference.md) | `input_table.csv`, `materials.csv`, `mesh.py` column reference |
| [Pulses-and-Scenarios](Pulses-and-Scenarios.md) | `Pulse` / `Scenario` classes, all pulse types, pulse definition modes |
| [Pulse-Scaling-Factors](Pulse-Scaling-Factors.md) | `heat_scaling`, `flux_scaling`, `ion_scaling_factor` explained |
| [Implantation-Calculator](Implantation-Calculator.md) | Range, width, reflection coefficient — models, inputs, how they feed into FESTIM |
| [Temperature-Models](Temperature-Models.md) | Built-in W / B / SS models, custom `temperature_models.py` |
| [Running-on-Cluster](Running-on-Cluster.md) | SLURM script usage, folder structure, monitoring jobs |
| [Results](Results.md) | Output folder layout, JSON format, plotting scripts |
| [Troubleshooting](Troubleshooting.md) | Common errors and fixes |

