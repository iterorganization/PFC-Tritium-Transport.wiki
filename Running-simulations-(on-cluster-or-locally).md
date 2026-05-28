The SLURM script `run_on_cluster/slurm_folder_jobs.sh` submits one SLURM job per simulation ID. It is tailored for ITER's Science Division Computer Cluster (SCDCC) but can be adapted for other HPC systems.

---

## Prerequisites

- The `PFC-TT` conda environment must be installed on the cluster (see [Home](Home.md)).
- The `PFC_TT_PATH` environment variable should be set in the conda environment:
  ```bash
  conda env config vars set PFC_TT_PATH="/path/to/PFC-Tritium-Transport"
  conda deactivate && conda activate PFC-TT
  ```
- Your input folder must be accessible from the compute nodes (shared filesystem).

---

## Required input folder structure

```
my_input_folder/
├── input_table.csv          # bin definitions
├── materials.csv            # material parameters
├── mesh.py                  # mesh configuration (exposes BINS_MESHES dict)
└── <scenario_name>.py       # scenario + plasma_data_handling
                             # (any .py file except mesh.py and temperature_models.py)

# Optional:
└── temperature_models.py    # custom per-material temperature callables
```

All data files referenced in the scenario (`.dat` files for fluxes, heat loads, etc.) must be accessible via the paths specified in the scenario file.

---

## Submitting jobs

Run `slurm_folder_jobs.sh` from the repository root:

```bash
cd PFC-Tritium-Transport

# Submit all bins in the input folder
bash run_on_cluster/slurm_folder_jobs.sh my_input_folder

# Submit a range of sim IDs
bash run_on_cluster/slurm_folder_jobs.sh my_input_folder "0-4"

# Submit specific non-contiguous sim IDs
bash run_on_cluster/slurm_folder_jobs.sh my_input_folder "0-4, 10-12, 20"
```

The folder argument accepts:
- An **absolute path**: used as-is.
- A **relative path** (contains `/`): resolved relative to CWD.
- A **bare folder name**: searched in order: `simulations/<name>`, `<repo_root>/<name>`, `<parent_dir>/<name>`. An error is raised if found in more than one location.

The sim ID argument (second positional) matches the `Sim. ID` column in `input_table.csv`.  
If that column is absent, 1-based row numbers are used instead.

---

## What the script does

1. Validates the input folder and required files.
2. Detects the scenario file (first `.py` file that is not `mesh.py` or `temperature_models.py`).
3. Expands the bin specification into individual sim IDs.
4. Creates a `logs/` subdirectory inside the input folder.
5. Submits one `sbatch` here-doc job per sim ID; each job calls:

```bash
python run_on_cluster/run_new_csv_bin.py \
    <sim_id> <scenario_folder> <scenario_name> <csv_file> \
    --input-dir <input_folder>
```

---

## SLURM job parameters (defaults)

| Parameter | Value | Notes |
|---|---|---|
| `--time` | `300:00:00` | 300-hour wall time per job |
| `--ntasks` | `1` | Single task per bin |
| `--cpus-per-task` | `1` | Single CPU (FESTIM serial mode) |
| `--mem` | `1gb` | 1 GB RAM per job |
| `--partition` | `all` | SCDCC default partition |

To change these, edit the `sbatch` here-doc block inside `slurm_folder_jobs.sh`.

---

## Module environment

The script loads the IMAS module and then **unloads** the following to avoid conflicts with the conda environment:

```
SciPy-bundle, Python-bundle-PyPI, Python, numpy, mpi4py, scifem
```

It also sets `PYTHONNOUSERSITE=1` and `unset PYTHONPATH` to prevent user-site packages from interfering.

---

## Log files

Logs are written to `<input_folder>/logs/`:

```
logs/
├── sim_1_<jobid>.out    # stdout for sim ID 1
├── sim_1_<jobid>.err    # stderr for sim ID 1
├── sim_2_<jobid>.out
└── …
```

---

## Monitoring jobs

```bash
# Check running jobs
squeue -u $USER

# Watch job queue
watch -n 30 squeue -u $USER

# Read stdout for a specific sim
cat my_input_folder/logs/sim_1_<jobid>.out

# Check for errors
cat my_input_folder/logs/sim_1_<jobid>.err
```

---

## Checking results

Results appear in `<input_folder>/results_<folder_name>/` as JSON files, one per completed sim ID (see [Results](Results.md)).  
VTX checkpoint files (`.bp`) appear in `<input_folder>/checkpoints/`.

```bash
# Count completed results
ls my_input_folder/results_my_input_folder/*.json | wc -l

# Check which sim IDs are done
ls my_input_folder/results_my_input_folder/
# → sim_1_flux_1_w_highwetted.json
# → sim_2_flux_1_w_lowwetted.json
# → …
```

---

## Running locally (interactive)

For single-bin testing without SLURM:

```bash
conda activate PFC-TT
python main.py
# Input folder name: my_input_folder
# Simulation ID    : 1
```

Or directly:

```bash
python run_on_cluster/run_bin_from_folder.py my_input_folder 1
```
