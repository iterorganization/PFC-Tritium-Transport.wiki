## Output folder structure

After each bin completes, three output locations are populated inside the input folder:

```
my_input_folder/
├── results_my_input_folder/          # scalar time-series → one JSON per sim
│   ├── sim_1_flux_1_w_highwetted.json
│   ├── sim_2_flux_1_w_lowwetted.json
│   └── …
├── profiles_my_input_folder/         # 1-D concentration profiles → one JSON per sim
│   ├── sim_1_flux_1_w_highwetted_profiles.json
│   └── …
└── checkpoints/                      # VTX/ADIOS2 restart files
    ├── checkpoint_sim_1_flux_1.bp/
    └── …
```

### Naming convention

```
sim_<sim_id>_flux_<flux_id>_<material>_<mode>.json
```

| Token | Source |
|---|---|
| `sim_id` | `Sim. ID` column in `input_table.csv` (or 1-based row number) |
| `flux_id` | `Bin number` / `Flux ID` column |
| `material` | `material.name.lower()` |
| `mode` | `mode.lower().replace("_", "")` |

---

## Scalar results JSON (`results_*/`)

Each file contains a flat JSON object. All time-series arrays have the same length as `"t"`.

### Metadata fields

| Field | Type | Description |
|---|---|---|
| `sim_id` | int | Simulation ID |
| `flux_id` | int | Flux ID (links to plasma data tables) |
| `mode` | str | Operating mode (e.g. `high_wetted`) |
| `material` | str | Material name |
| `location` | str | Region (`FW`, `DIV`, etc.) |
| `thickness` | float | Bin thickness (m) |
| `cu_thickness` | float | Copper layer thickness (m) |
| `ion_scaling_factor` | float | Computed ion flux scaling factor |
| `surface_area` | float | Bin surface area (m²) |
| `parent_bin_surf_area` | float | Parent bin surface area (m²) |

### Simulation configuration sub-object

`"bin_configuration"` contains:

| Field | Description |
|---|---|
| `rtol` | Relative solver tolerance |
| `atol` | Absolute solver tolerance |
| `fp_max_stepsize` | Maximum timestep during FP pulses (s) |
| `max_stepsize_no_fp` | Maximum timestep outside FP pulses (s) |
| `bc_plasma_facing_surface` | Plasma-facing boundary condition string |
| `bc_rear_surface` | Rear boundary condition string |

### Time array

| Field | Type | Description |
|---|---|---|
| `t` | list[float] | Absolute simulation time points (s) |

### FESTIM quantity arrays (one per species)

Species tracked: `D`, `T`, `trap1_D`, `trap1_T`, `trap2_D`, `trap2_T`, … (number of traps depends on material).

| Field pattern | Description |
|---|---|
| `"D"` | Mobile deuterium total volume inventory (mol/m²) |
| `"T"` | Mobile tritium total volume inventory (mol/m²) |
| `"trap<N>_D"` | Deuterium trapped in trap N — total volume (mol/m²) |
| `"trap<N>_T"` | Tritium trapped in trap N — total volume (mol/m²) |
| `"D_inlet_flux"` | Deuterium surface flux at plasma-facing surface (mol/m²/s) |
| `"D_outlet_flux"` | Deuterium surface flux at rear surface (mol/m²/s) |
| `"T_inlet_flux"` | Tritium surface flux at plasma-facing surface (mol/m²/s) |
| `"T_outlet_flux"` | Tritium surface flux at rear surface (mol/m²/s) |

Each quantity entry has the structure:

```json
"D": {"data": [0.0, 1.23e-8, …]}
```

### Temperature arrays

| Field | Description |
|---|---|
| `temperature_at_x0` | Temperature at plasma-facing surface (x=0) in K |
| `temperature_at_rear` | Temperature at rear surface (x=thickness) in K |

---

## Profile results JSON (`profiles_*/`)

Contains 1-D concentration profiles exported at specific timesteps.

```json
{
  "D_profile": {
    "x":   [0.0, 1e-10, 2e-10, …],   // position array (m)
    "t":   [1000.0, 5000.0, …],       // export times (s)
    "data": [[…], […], …]             // one array per time point
  },
  "T_profile": { … },
  "trap1_D_profile": { … },
  …
}
```

---

## VTX checkpoints (`checkpoints/`)

ADIOS2/VTX `.bp` files contain the full FESTIM solution state at the final simulation time.  
These are exported in case a restart functionality is implemented, allowing simulations to be resumed from the final state.

---

## Post-processing

This repository includes a set of scripts for post-processing simulation results.  
The organization of the output files allows straightforward access to the data for each bin and simulation.

Using these tools, a variety of analyses and visualizations can be performed, including:

- Instantaneous concentration profiles for selected bins  
- Hydrogen isotope (HI) inventory evolution over time, either for individual bins or aggregated  
- Poloidal maps of retention  
- Inventory distributions across different depth ranges  

Examples of these post-processing outputs are shown below.

### Poloidal retention map

<p align="center">
  <img src="https://github.com/user-attachments/assets/13605082-894d-4c36-895a-b1eca0da6a16"
       alt="Poloidal retention map"
       style="max-width: 700px; width: 100%; height: auto;">
  <br>
  <em>Figure X: Poloidal map of tritium retention across the tokamak cross-section.</em>
</p>

---

### Inventory in depth bands over time

<p align="center">
  <img src="https://github.com/user-attachments/assets/1587c312-26de-4a69-b8ec-45992b9ff476"
       alt="Inventory in depth bands over time"
       style="max-width: 900px; width: 100%; height: auto;">
  <br>
  <em>Figure X: Time evolution of hydrogen isotope inventory separated into distinct depth bands.</em>
</p>

---

### Inventory for a single bin over time

<p align="center">
  <img src="https://github.com/user-attachments/assets/fe036fee-7f88-4cc0-aa29-6b25694b1a2a"
       alt="Single bin inventory over time"
       style="max-width: 900px; width: 100%; height: auto;">
  <br>
  <em>Figure X: Time evolution of hydrogen isotope inventory in a representative single bin.</em>
</p>
