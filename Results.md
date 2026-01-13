# Results Export Reference Guide

## Overview

Simulation results are exported as **JSON files** containing:
- **Time-resolved quantities**: Mobile species concentrations, surface fluxes, trap occupancies
- **Bin metadata**: Configuration, material properties, geometry
- **Temperature profile**: Surface temperature over time

Each bin simulation produces a single JSON result file with the naming convention:
```
id_{bin_id}_bin_num_{bin_number}_{material_name}_{mode_name}.json
```

**Example**: `id_1_bin_num_1_w_highwetted.json` (Bin ID 1, material W, high-wetted mode)

---

## File Organization

### Result Directory Structure

```
results_{scenario_name}/
├── id_1_bin_num_1_w_highwetted.json
├── id_2_bin_num_1_w_lowwetted.json
├── id_3_bin_num_1_w_shadowed.json
├── id_95_bin_num_1_ss_highwetted.json
├── ...
└── id_97_bin_num_1_ss_shadowed.json
```

The `results_{scenario_name}/` folder is created automatically:
- Scenario name comes from the scenario module (e.g., `test_adri_csv` → `results_test_adri_csv/`)
- One file per bin simulated
- Files are independent (no cross-bin data)

---

## JSON Structure

### Root-Level Keys

The JSON file is a flat dictionary with the following types of entries:

```json
{
    "D": { "data": [...] },                        // Mobile D concentration (part/m³)
    "T": { "data": [...] },                        // Mobile T concentration (part/m³)
    "D_inlet_flux": { "data": [...] },             // D flux at inlet/surface (part/m²/s)
    "T_inlet_flux": { "data": [...] },             // T flux at inlet/surface (part/m²/s)
    "D_outlet_flux": { "data": [...] },            // D flux at outlet/rear (part/m²/s)
    "T_outlet_flux": { "data": [...] },            // T flux at outlet/rear (part/m²/s)
    "trap1_D": { "data": [...] },                  // D in trap 1 (part/m³)
    "trap1_T": { "data": [...] },                  // T in trap 1 (part/m³)
    "trap2_D": { "data": [...] },                  // D in trap 2 (part/m³)
    "trap2_T": { "data": [...] },                  // T in trap 2 (part/m³)
    "t": [...],                                    // Time array (seconds)
    "bin_id": 1,                                   // Bin identifier
    "bin_number": 1,                               // ITER bin index
    "mode": "high_wetted",                         // Bin mode (classification)
    "material": "W",                               // Material name
    "location": "FW",                              // Location (FW=First Wall, etc.)
    "thickness": 5e-3,                             // Material thickness (m)
    "cu_thickness": 0.01,                          // Copper backing thickness (m)
    "ion_scaling_factor": 0.5,                     // Ion flux scaling factor (dimensionless)
    "surface_area": 0.25,                          // Bin surface area (m²)
    "parent_bin_surf_area": 0.5,                   // Parent bin surface area (m²)
    "bin_configuration": { ... },                  // Solver parameters (see below)
    "temperature_at_x0": [...]                     // Temperature at surface over time (K)
}
```

---

## Quantity Definitions

### Mobile Species Concentrations

#### `"D"` and `"T"` — Mobile Hydrogen Isotopes

```json
"D": { "data": [3.99e8, 5.19e8, 6.51e8, ...] }
"T": { "data": [1.23e8, 1.56e8, 2.01e8, ...] }
```

**Definition**: 
- Total amount (number) of mobile D or T atoms in the entire material volume
- **Unit**: part/m³ (particles per cubic meter)
  - Actually "total particles" if integrated over volume, but reported as concentration averaged over entire domain
- **Physical meaning**: Indicates how much hydrogen is dissolved/mobile in the material at each time step

**Physical Interpretation**:
- **Rising**: Hydrogen is implanting faster than it diffuses out or traps
- **Plateauing**: Steady-state reached; implantation = diffusion + trapping
- **Falling**: During waiting phases; hydrogen is diffusing out or being trapped

**Typical Range** (for W, flat-top plasma):
- Lower bound: ~1e8 part/m³ (fresh material, low implantation)
- Upper bound: ~1e17 part/m³ (heavily implanted, end of long flat-top)

**D vs T Ratio**:
- Determined by incident flux composition (tritium_fraction in Pulse)
- If tritium_fraction=0.5 (50/50 D/T), then D ≈ T in steady state
- If tritium_fraction=0.0 (deuterium only), then T ≈ 0, D dominant

---

### Surface Flux Quantities

#### `"D_inlet_flux"`, `"T_inlet_flux"` — Inlet/Surface Flux

```json
"D_inlet_flux": { "data": [2.56e14, 2.89e14, 3.21e14, ...] }
"T_inlet_flux": { "data": [5.12e13, 6.78e13, 8.92e13, ...] }
```

**Definition**:
- Integrated particle flux crossing the plasma-facing surface (x=0) per unit time
- **Unit**: part/m²/s (particles per square meter per second)
- **Physical meaning**: How fast hydrogen atoms/ions are hitting the surface

**Drivers**:
- Plasma flux from scenario (pulse type, phase)
- Ion scaling factor (for ion component)
- Tritium fraction (splits D vs T components)

**Relationship**:
- Total incident flux = D_inlet_flux + T_inlet_flux
- During ramp-up/ramp-down phases: flux smoothly transitions
- During steady-state: constant
- During waiting phase: zero (no plasma)

**Typical Example** (FP pulse with tritium_fraction=0.5):
- Flat-top: ~1e14 part/m²/s total
- Ramp-up (0–429 s): Linear increase from 0 to 1e14
- Steady-state (429–1079 s): Constant 1e14
- Ramp-down (1079–1534 s): Linear decrease from 1e14 to 0

---

#### `"D_outlet_flux"`, `"T_outlet_flux"` — Outlet/Rear Flux

```json
"D_outlet_flux": { "data": [0.0, 1.23e10, 5.67e10, ...] }
"T_outlet_flux": { "data": [0.0, 0.32e10, 1.89e10, ...] }
```

**Definition**:
- Integrated particle flux crossing the rear surface (x=thickness) per unit time
- **Unit**: part/m²/s
- **Physical meaning**: How fast hydrogen is escaping through the back of the material

**Interpretation**:
- **Zero or very small**: Hydrogen hasn't reached the rear yet, or it's trapped
- **Increasing over time**: Hydrogen is diffusing through the material
- **Plateau**: Hydrogen has broken through; now diffusing at steady rate

**Time-to-Breakthrough**:
- Depends on material thickness, temperature, and diffusivity
- **W at 343 K**: ~1000–10000 s for breakthrough
- **B at 343 K**: Faster (~100–1000 s due to lower D0)
- **SS at 343 K**: Similar to B

**Integration Over Time**:
To get total integrated flux (moles or atoms that escaped):
```python
total_escaped = np.trapz(outlet_flux_data, x=time_array)  # area under curve
```

---

### Trap Occupancy Quantities

#### `"trap1_D"`, `"trap1_T"`, `"trap2_D"`, `"trap2_T"`

```json
"trap1_D": { "data": [6.94e10, 1.23e11, 1.89e11, ...] },
"trap1_T": { "data": [2.31e10, 4.56e10, 6.78e10, ...] },
"trap2_D": { "data": [1.23e9, 2.56e9, 4.12e9, ...] },
"trap2_T": { "data": [0.0, 0.0, 1.23e8, ...] }
```

**Definition**:
- Total number of D or T atoms trapped in a specific trap site
- **Unit**: part/m³ (similar to mobile species; actually total in volume)
- **Physical meaning**: How much hydrogen is "stuck" in each trap type

**Trap Identification**:
- `trap1`: First trap from material definition (typically shallow, E_p ~0.1–0.2 eV)
- `trap2`: Second trap from material definition (typically deeper, E_p ~0.5–1.0 eV)
- Material defines number and properties of traps (see `MATERIALS_REFERENCE.md`)

**Physical Interpretation**:
- **Rising**: Hydrogen is being captured by traps faster than it's released
- **Plateau**: Trap saturation or equilibrium; capture rate = release rate
- **Falling**: During waiting phases; trapped hydrogen is thermally released

**Temperature Dependence**:
- Release rate ∝ exp(-E_p / kB T)
- Cold material (low T): Traps fill and stay filled
- Hot material (high T): Traps fill but hydrogen escapes quickly
- **W at 343 K**: Traps can fill significantly
- **W at 600 K**: Traps fill less; more thermal release

**D vs T in Traps**:
- If incident tritium_fraction=0.5, expect trap1_D ≈ trap1_T
- T may show slower filling (lower incident flux for T during some pulses)
- T may show more rapid release (slightly different E_p or k_0 values if defined)

---

### Time Array

#### `"t"` — Simulation Time Points

```json
"t": [0.001, 0.002, 0.0041, 0.0055, ..., 1534.0]
```

**Definition**:
- Array of simulation time points where quantities are evaluated
- **Unit**: seconds
- **Type**: List of floats

**Properties**:
- **Non-uniform spacing**: Denser at the beginning and during phase transitions, sparser during waiting
- **Driven by adaptive timestepper**: 
  - Smaller steps during ramp-up/ramp-down and plasma pulses
  - Larger steps during waiting phases
  - Key milestones at pulse boundaries

**Typical Values**:
- Starts at ~0.001 s (very small for initialization)
- Ends at scenario maximum time (e.g., 1534 s for 1 FP pulse in test_adri_csv)
- Number of points: 1000–10000 (depends on scenario complexity)

**Example (test_adri_csv)**: 
- FP pulse: 429+650+455 = 1534 s
- Most time points in FP period
- Only 1 entry for waiting (waiting=0 in test_adri_csv FP pulse)

---

## Bin Metadata

### Bin Configuration and Properties

#### Geometry

```json
"bin_id": 1,                    // Unique identifier (from input table row)
"bin_number": 1,                // ITER bin index (multi-bin per location)
"thickness": 0.005,             // Material thickness in meters (5 mm)
"cu_thickness": 0.01,           // Copper backing thickness (10 mm)
"surface_area": 0.25,           // This bin's surface area (m²)
"parent_bin_surf_area": 0.5     // Parent bin (containing structure) surface area (m²)
```

**Usage**:
- Convert total inventory to areal density: `areal_density = inventory / surface_area`
- Compute fraction of parent: `fraction = surface_area / parent_bin_surf_area`
- Scale fluxes to mass flow: `mass_flow = flux * surface_area * atomic_mass`

#### Material and Location

```json
"material": "W",                // Material name (W, B, SS316L, etc.)
"location": "FW",               // Location code (FW=First Wall, DIV=Divertor, etc.)
"mode": "high_wetted"           // Mode (high_wetted, low_wetted, shadowed, etc.)
```

**Usage**:
- Filter results by material or location for analysis
- Group bins for inventory totals or comparisons

#### Flux Scaling

```json
"ion_scaling_factor": 0.5       // Scale factor for ion component of flux
```

**Meaning**:
- Ion flux = base_flux × ion_scaling_factor
- Atom flux = base_flux × 1.0 (not scaled)
- `0.5` means ions are reduced to 50% of incident particle flux due to shadowing/attenuation
- Used to model reduced flux in shadowed regions

---

### Solver Configuration

#### `"bin_configuration"` — Numerical Parameters

```json
"bin_configuration": {
    "rtol": 1e-09,                              // Relative tolerance (ODE solver)
    "atol": 1e+11,                              // Absolute tolerance (part/m³)
    "fp_max_stepsize": 10.0,                    // Max step during plasma (FP) phase (s)
    "max_stepsize_no_fp": 100.0,                // Max step during non-plasma phases (s)
    "bc_plasma_facing_surface": "Robin - Surf. Rec. + Implantation",  // Inlet BC type
    "bc_rear_surface": "Neumann - no flux"      // Outlet BC type
}
```

**Interpretation**:

| Parameter | Range | Meaning |
|-----------|-------|---------|
| **rtol** | 1e-6 to 1e-12 | Relative error tolerance; smaller = more accurate, slower |
| **atol** | 1e6 to 1e12 | Absolute error tolerance (part/m³); tighter for small inventories |
| **fp_max_stepsize** | 1–100 s | Time step during plasma pulses; smaller = finer resolution, longer runtime |
| **max_stepsize_no_fp** | 10–1000 s | Time step during waiting/non-plasma; can be larger (fewer points) |
| **bc_plasma_facing** | See types below | Boundary condition at plasma-facing surface |
| **bc_rear** | See types below | Boundary condition at rear surface |

**BC Types**:

- **Plasma-facing surface**:
  - `"Robin - Surf. Rec. + Implantation"`: Mobile + implanted; with recombination (current default)
  - `"Dirichlet - c_0"`: Fixed surface concentration (analytical formula)
  - `"Robin - Surf. Rec. Only"`: Recombination-only; no implantation

- **Rear surface**:
  - `"Neumann - no flux"`: Zero-flux (material doesn't penetrate backing)
  - `"Dirichlet - 0 concentration"`: Fixed zero concentration at rear

**Typical Usage**:
- For convergence studies: compare results with tighter rtol/atol
- For runtime reduction: increase max_stepsizes (coarser time grid)
- For physics validation: check impact of different BCs on surface/rear fluxes

---

## Temperature Profile

### `"temperature_at_x0"` — Surface Temperature Over Time

```json
"temperature_at_x0": [343.0, 343.1, 343.2, ..., 483.0, 480.0, 343.0]
```

**Definition**:
- Temperature at the plasma-facing surface (x=0) evaluated at each time point
- **Unit**: Kelvin (K)
- **Length**: Same as time array (`len(temperature_at_x0) == len(t)`)

**Calculation**:
- For W: Computed from heat flux using linear interpolation with coolant temperature
- For B: Computed from W surface temperature + thermal contact resistance
- For SS: Simplified correlation
- For BAKE pulses: Special hardcoded temperature profile

**Typical Profiles**:

**FP (flat-top) pulse with ramp**:
```
0–429 s (ramp-up):        343 K → 483 K (linear)
429–1079 s (steady):      483 K (constant)
1079–1534 s (ramp-down):  483 K → 343 K (linear)
1534+ s (waiting):        343 K (coolant temperature)
```

**BAKE pulse** (thermal conditioning):
```
0–1000 s (heat ramp):      343 K → 550 K (or configured value)
1000–4000 s (hold):        550 K (constant high T)
4000–5000 s (cool ramp):   550 K → 343 K (linear)
```

**RISP pulse** (maintenance):
```
Throughout:  Low heat, T ≈ 343–400 K
```

**Usage**:
- Verify temperature evolution matches scenario pulses
- Identify temperature-dependent effects (trap filling, diffusivity changes)
- Cross-check with plasma data heat flux (if available)

---

## Example Data Analysis

### Computing Integrated Quantities

#### Total Inventory (Integrated Over Time)

To compute how much hydrogen is in a bin at each time:

```python
import json
import numpy as np

with open("id_1_bin_num_1_w_highwetted.json") as f:
    data = json.load(f)

# Mobile + trapped inventory
t = np.array(data["t"])
D_mobile = np.array(data["D"]["data"])
T_mobile = np.array(data["T"]["data"])
trap1_D = np.array(data["trap1_D"]["data"])
trap1_T = np.array(data["trap1_T"]["data"])
trap2_D = np.array(data["trap2_D"]["data"])
trap2_T = np.array(data["trap2_T"]["data"])

# Total inventory per bin (part/m³, normalized to volume)
D_total = D_mobile + trap1_D + trap2_D
T_total = T_mobile + trap1_T + trap2_T
H_total = D_total + T_total  # Total (D+T)

# Convert to areal density (part/m² on surface)
surface_area = data["surface_area"]
D_areal = D_total / surface_area  # part/m²
```

#### Breakthrough Time (Time to First Detection at Rear)

```python
D_outlet = np.array(data["D_outlet_flux"]["data"])

# Find when flux first exceeds detection threshold (e.g., 1% of peak)
threshold = 0.01 * np.max(D_outlet)
breakthrough_indices = np.where(D_outlet > threshold)[0]

if len(breakthrough_indices) > 0:
    breakthrough_time = t[breakthrough_indices[0]]
    print(f"Breakthrough time: {breakthrough_time:.1f} s")
else:
    print("No breakthrough detected in this scenario")
```

#### Permeation Flux (Time-Averaged)

```python
# Average flux during steady-state (e.g., flat-top)
steady_indices = np.where((t >= 429) & (t <= 1079))[0]  # Example: FP steady state
avg_outlet_flux = np.mean(D_outlet[steady_indices])

print(f"Average permeation flux (steady-state): {avg_outlet_flux:.2e} part/m²/s")
```

#### Trap Saturation Analysis

```python
# Ratio of trapped to mobile
trap_ratio = (trap1_D + trap2_D) / D_mobile
trap_ratio_final = trap_ratio[-1]  # At end of simulation

print(f"Final trap/mobile ratio: {trap_ratio_final:.2f}")

# Interpretation:
# < 0.1: Material is mobile-dominated (diffusion-limited)
# 0.1–10: Significant trapping (steady-state behavior)
# > 10: Trap-saturated (most hydrogen is trapped)
```

---

## Data Format Details

### JSON Structure of Quantity Entries

Each quantity (except time and scalars) is stored as a nested dictionary:

```json
{
    "data": [value1, value2, value3, ...]
}
```

**Reason**: FESTIM's TotalVolume and SurfaceFlux objects export with metadata; the `"data"` key extracts the numeric array.

**Extraction in Python**:

```python
import json

with open("result.json") as f:
    data = json.load(f)

D_concentration = data["D"]["data"]  # Extract numeric array
t = data["t"]                         # Scalars/arrays stored directly
```

### Numeric Precision

- **Floating-point format**: IEEE 754 double precision (64-bit)
- **Typical values**: Ranges from 1e-10 to 1e20 (parts/m³)
- **JSON serialization**: Uses Python's default JSON encoder (15–17 significant digits)
- **File size**: 1–50 MB per result file (depends on time point count and scenario duration)

---

## Post-Processing and Visualization

### Common Post-Processing Steps

1. **Load multiple bins**:
```python
import json
import glob

result_files = glob.glob("results_test_adri_csv/id_*.json")
all_data = {}
for filename in result_files:
    with open(filename) as f:
        bin_id = json.load(f)["bin_id"]
        all_data[bin_id] = json.load(f)
```

2. **Aggregate to reactor level**:
```python
# Sum inventories over all bins
total_D = sum(data["D"]["data"][-1] for data in all_data.values())
total_T = sum(data["T"]["data"][-1] for data in all_data.values())
```

3. **Filter by material or location**:
```python
W_bins = {k: v for k, v in all_data.items() if v["material"] == "W"}
FW_bins = {k: v for k, v in all_data.items() if v["location"] == "FW"}
```

4. **Time-series plots**:
```python
import matplotlib.pyplot as plt

t = data["t"]
D_inv = data["D"]["data"]

plt.plot(t, D_inv, label="D inventory")
plt.xlabel("Time (s)")
plt.ylabel("Inventory (part/m³)")
plt.legend()
plt.show()
```

### Plotting Scripts in Repository

- **`plotting/post_process_data.py`**: Loads all bins, aggregates by material/location, creates inventory files
- **`plotting/plot_1_bin.py`**: Plots single bin results (inventory, fluxes, temperature)
- **`plotting/cycle_plot.py`**: Multi-cycle analysis (tracking inventory changes across pulses)
- **`plotting/loop_plots.py`**: Generates all plots for a scenario

**Example run**:
```bash
cd plotting
python loop_plots.py  # Automatically processes all results_* folders
```

---

## Common Issues and Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| **Missing quantity** (e.g., no `trap2_D`) | Material has only 1 trap, not 2 | Check material definition; adjust expected trap count |
| **Zero outlet flux** | Breakthrough hasn't occurred | Increase scenario duration or check diffusion parameters |
| **NaN in results** | Simulation failed to converge | Check rtol/atol; reduce max_stepsize; review BC setup |
| **Huge inventory values** (>1e20) | Incorrect units or dimensional error | Verify D0, E_D, R_p values; check against literature |
| **Temperature constant** | BAKE pulse with zero durations | BAKE applies hardcoded ramp if all phases are 0 |
| **JSON file too large** | Too many time points | Increase max_stepsize to reduce output points |
| **Inlet flux ≠ temperature phase** | Flux and T data misaligned | Check scenario loading; verify pulse parameters |

---

## Related Files and Integration

- **`run_on_cluster/run_new_csv_bin.py`**: Main script that generates JSON results
- **`hisp/src/hisp/new_model.py`**: NewModel.run_bin() creates quantities dictionary
- **`hisp/src/hisp/festim_models/new_mb_model.py`**: Defines what quantities are exported (TotalVolume, SurfaceFlux)
- **`docs/CSV_BIN_REFERENCE.md`**: Bin input structure
- **`docs/MATERIALS_REFERENCE.md`**: Material properties that affect results
- **`docs/SCENARIO_PULSE_REFERENCE.md`**: Scenario/pulse definitions that drive fluxes and temperature
- **`plotting/`**: Post-processing and visualization scripts
