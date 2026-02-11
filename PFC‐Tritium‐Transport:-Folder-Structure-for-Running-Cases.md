

## Overview

The project uses a modular structure that allows running simulations from custom input folders. Here's the complete folder structure and how to use it.

---

## Project Root Structure

```
PFC-Tritium-Transport/
├── data/                          # Plasma flux and ROSP/RISP data
│   ├── Binned_Flux_Data.dat
│   ├── Binned_Flux_Data_just_D_pulse.dat
│   ├── ICWC_data.dat
│   ├── GDC_data.dat
│   ├── ROSP_data/
│   ├── RISP_data/
│   └── RISP_Wall_data.dat
│
├── run_on_cluster/                # SLURM job submission scripts
│   ├── slurm_new_csv_bin          # NEW: Run cases from input folder
│   ├── slurm_new_csv_jobs.sh      # OLD: Run with default input_files/
│   ├── run_new_csv_bin.py         # Main simulation runner
│   └── run_bin_functions.py       # Helper functions
│
├── plotting/                      # Post-processing and plotting scripts
│   ├── plot_total_T_retention.py  # Plot T retention over time
│   └── plots_CV36ST_v1_2/        # Output plots
│
├── input_files/                   # DEFAULT input folder (can be used as template)
│   ├── input_table.csv            # Bin definitions
│   ├── materials.csv              # Material properties
│   ├── mesh.py                    # Mesh configuration (BINS_MESHES dict)
│   └── (no scenario file needed - loaded from scenarios/ folder)
│
├── input_files_2/                 # EXAMPLE: Custom input folder
│   ├── input_table.csv            # ✓ REQUIRED: Bin definitions
│   ├── materials.csv              # ✓ REQUIRED: Material properties
│   ├── mesh.py                    # ✓ REQUIRED: Mesh configuration
│   ├── CV36ST_v1_2.py             # ✓ REQUIRED: Scenario file (any name)
│   └── __pycache__/               # Auto-generated (ignore)
│
├── scenarios/                     # OLD: Scenario files (for default input_files/)
│   ├── do_nothing_K.py
│   ├── just_glow_K.py
│   └── ... other scenarios
│
├── results_*/                     # Output results folders
│   └── id_*_bin_num_*.json       # Per-bin results
│
│
├── bins_from_csv/                 # CSV bin system
│   └── csv_bin_loader.py
│
├── implantation_calculator.py     # Implantation parameter calculator
├── plasma_data_handling.py        # Plasma data loading and processing
│
├── README.md
├── LICENSE
└── PFC-TT.yml                     # Conda environment file
```

---

## How to Run Cases: Two Approaches

### **Approach 1: NEW - Using Custom Input Folder (Recommended)**

This is the new workflow that allows complete isolation of case definitions.

#### Command:
```bash
cd /path/to/PFC-Tritium-Transport
./run_on_cluster/slurm_new_csv_bin input_files_2
./run_on_cluster/slurm_new_csv_bin input_files_2 "1-5"          # Specific bins
./run_on_cluster/slurm_new_csv_bin input_files_2 "1-5, 10-15"   # Multiple ranges
```

#### Required Input Folder Structure:
```
input_files_2/
├── input_table.csv        ← Bin definitions (required)
├── materials.csv          ← Material properties (required)
├── mesh.py                ← Mesh definition with BINS_MESHES dict (required)
└── CV36ST_v1_2.py         ← Scenario file - any name ending .py (required)
                              (will auto-discover, must contain 'scenario' variable)
```

#### How it Works:
1. `slurm_folder_jobs` script automatically:
   - Validates all 4 files exist
   - Detects the scenario file (any .py except mesh.py)
   - Extracts scenario name from filename
   - Submits SLURM jobs with correct parameters

2. For each bin, `run_new_csv_bin.py`:
   - Loads scenario from input folder
   - Loads materials from input folder
   - Loads mesh from input folder
   - Runs FESTIM simulation
   - Saves results to `results_<scenario_name>/`

#### Advantages:
- ✓ Self-contained case definition
- ✓ Multiple variants easy to manage
- ✓ No modifications to default input_files/
- ✓ Clear separation between setup and repo

---

### **Approach 2: OLD - Using Default input_files/ Folder**

This is the original workflow using files in the `input_files/` folder.

#### Command:
```bash
cd /path/to/PFC-Tritium-Transport
./run_on_cluster/slurm_new_csv_jobs.sh scenario_name
./run_on_cluster/slurm_new_csv_jobs.sh just_glow "1-5"
./run_on_cluster/slurm_new_csv_jobs.sh --input-dir my_folder scenario_name
```

#### Required Folder Structure:
```
PFC-Tritium-Transport/
├── input_files/
│   ├── input_table.csv
│   ├── materials.csv
│   └── mesh.py
│
└── scenarios/
    ├── do_nothing_K.py
    ├── just_glow_K.py
    └── ... (scenario files with 'scenario' variable)
```

#### How it Works:
1. Scenario is loaded from `scenarios/` folder
2. Materials and mesh loaded from `input_files/` or specified folder
3. Results saved to `results_<scenario_name>/`

#### Advantages:
- ✓ Backward compatible with existing workflows
- ✓ Reuse scenarios across multiple input definitions

---

## Input File Specifications

### 1. **input_table.csv**
Defines all bins to simulate. Example structure:
```csv
Bin number,Surface area (m^2),Thickness (mm),mode,location,material,Cu thickness (mm),Ion scaling factor
1,2.5,5.0,highwetted,FW,W,0.5,1.0
2,2.5,5.0,lowwetted,FW,W,0.5,1.0
...
```

### 2. **materials.csv**
Defines material properties. Example:
```csv
name,density (kg/m^3),specific_heat (J/kg/K),thermal_conductivity (W/m/K),diffusivity (m^2/s)
W,19250,140.0,173.0,1.2e-5
...
```

### 3. **mesh.py**
Python file containing mesh definitions. Must define `BINS_MESHES` dictionary:
```python
from hisp.mesh import Mesh

BINS_MESHES = {
    1: Mesh(x_n=1000, start=0, stop=0.005),
    2: Mesh(x_n=1000, start=0, stop=0.005),
    # ... one entry per bin
}
```

### 4. **Scenario File** (any name ending .py)
Python file defining the simulation scenario. Must contain a `scenario` variable:
```python
from run_bin_functions import Scenario, Pulse

scenario = Scenario(
    pulses=[
        Pulse(pulse_type="FP", total_duration=591.8, ramp_up=10.0, ramp_down=10.0),
        Pulse(pulse_type="BAKE", total_duration=168.0),
        # ... more pulses
    ]
)
```

---

## Example: Creating a New Case

### Step 1: Create input folder
```bash
mkdir my_case
cd my_case
```

### Step 2: Copy and modify template files
```bash
# Copy from default input_files
cp ../input_files/input_table.csv .
cp ../input_files/materials.csv .
cp ../input_files/mesh.py .

# Create or copy scenario file
cp ../scenarios/just_glow_K.py my_scenario.py
# OR create custom scenario
echo 'scenario = Scenario(...)' > my_scenario.py
```

### Step 3: Customize files as needed
- Edit `input_table.csv` to select/modify bins
- Edit `materials.csv` to change material properties
- Edit `mesh.py` to refine mesh
- Edit `my_scenario.py` to change pulses/conditions

### Step 4: Run the simulation
```bash
cd /path/to/PFC-Tritium-Transport
./run_on_cluster/slurm_new_csv_bin my_case
```

### Step 5: Check results
```bash
ls results_my_scenario/
# Should contain: id_*.json files for each bin
```

---

## Output Structure

After running simulations, results are saved as:
```
PFC-Tritium-Transport/
└── results_<scenario_name>/
    ├── id_1_bin_num_1_w_highwetted.json
    ├── id_1_bin_num_1_w_highwetted_profiles.json
    ├── id_2_bin_num_1_w_lowwetted.json
    ├── id_2_bin_num_1_w_lowwetted_profiles.json
    └── ...
```

Each .json file contains:
- Time array (seconds)
- Concentration profiles (atoms/m³)
- Total inventory (atoms)
- Surface fluxes
- Temperature profiles
- Metadata (bin_id, material, mode, etc.)

---

## Key Files and Their Roles

| File | Location | Purpose |
|------|----------|---------|
| `slurm_new_csv_bin` | `run_on_cluster/` | NEW: Submit SLURM jobs from custom input folder |
| `run_new_csv_bin.py` | `run_on_cluster/` | Core simulation runner (works with both approaches) |
| `run_bin_functions.py` | `run_on_cluster/` | Helper functions (scenario loading, etc.) |
| `implantation_calculator.py` | Project root | Calculate implantation ranges/widths |
| `plasma_data_handling.py` | Project root | Load and manage plasma flux data |
| `csv_bin_loader.py` | `bins_from_csv/` | Parse and load CSV bin definitions |

---

## Tips & Troubleshooting

### Missing Files Error
```
Error: input_files_2/input_table.csv not found!
```
→ Ensure all 4 required files are in the input folder

### Scenario File Not Found
```
Error: No scenario .py file found in 'input_files_2' (excluding mesh.py)!
```
→ Ensure your scenario file has a `.py` extension and contains a `scenario` variable

### Mesh Not Loading
```
Warning: Could not load mesh from input_files_2/mesh.py
```
→ Check that `mesh.py` defines `BINS_MESHES` dictionary properly

### Material Not Found
```
Warning: No surface area found for bin 1 mode highwetted, skipping
```
→ Check that `input_table.csv` and `materials.csv` are consistent

---

## Quick Reference

### Create and run a new case
```bash
cd /path/to/PFC-Tritium-Transport

# 1. Create case folder with required files
mkdir my_new_case
cp input_files/* my_new_case/
cp scenarios/just_glow_K.py my_new_case/my_scenario.py

# 2. Customize the files
nano my_new_case/input_table.csv
nano my_new_case/my_scenario.py

# 3. Run all bins
./run_on_cluster/slurm_new_csv_bin my_new_case

# 4. Run specific bins (1-10)
./run_on_cluster/slurm_new_csv_bin my_new_case "1-10"

# 5. Monitor jobs
squeue -u $USER

# 6. Check results
ls results_my_scenario/
```

---

## Environment Setup

Make sure you have the conda environment activated:
```bash
source /home/ITER/llealsa/miniconda3/etc/profile.d/conda.sh
conda activate PFC-TT
```

Or use the provided SLURM script which handles this automatically.
