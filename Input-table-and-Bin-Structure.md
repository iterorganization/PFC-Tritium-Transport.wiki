# Input table and CSV Bin Structure

## Overview

The CSV-based bin system in PFC-Tritium-Transport defines the reactor geometry, material properties, and simulation parameters via CSV files. Each row in `input_files/input_table.csv` represents a unique bin configuration. The `CSVBinLoader` reads this data and creates `Bin` objects that are used by the HISP model builder.

---

## CSV Column Definitions

### Required Geometric Properties

| Column | Type | Units | Example | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **Bin number** | int | — | 1, 2, 3 | Unique bin identifier (poloidal segment index) | Must be present; used to group related bin configurations |
| **Z_start (m)** | float | meters | -2.51 | Poloidal Z-coordinate at segment start | Required; converted to float |
| **R_start (m)** | float | meters | 4.1 | Toroidal R-coordinate at segment start | Required; converted to float |
| **Z_end (m)** | float | meters | -1.5 | Poloidal Z-coordinate at segment end | Required; converted to float |
| **R_end (m)** | float | meters | 4.1 | Toroidal R-coordinate at segment end | Required; converted to float |

**Usage**: Geometric coordinates define the poloidal-toroidal position of the bin. The `length` property is calculated as:
```python
length = sqrt((Z_end - Z_start)² + (R_end - R_start)²)
```

---

### Required Material Properties

| Column | Type | Units | Example | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **Material** | string | — | W, B, SS | Material name/identifier | Must match a name in `input_files/materials.csv`; case-insensitive lookup; raises `ValueError` if not found |
| **Thickness (m)** | float | meters | 0.006, 0.01 | Armor/material thickness | Required; converted to float |
| **Cu thickness (m)** | float | meters | 0.002, 0.004 | Copper backing layer thickness | Required; converted to float; used for temperature calculations |

**Usage**: The `Material` column is matched against entries in `input_files/materials.csv` to load a `Material` object. This object contains:
- Diffusivity parameters (`D0`, `E_D`)
- Trap information (`N_traps`, trap densities, reaction parameters)
- Recombination parameters (`K_R`, `E_R`) if available

The `Thickness` and `Cu thickness` are used to:
- Define the FEM domain length for the hydrogen transport simulation
- Calculate temperature profiles (via `calculate_temperature_W` and `calculate_temperature_B`)

---

### Required Operating Properties

| Column | Type | Units | Example | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **mode** | string | — | high_wetted, low_wetted, shadowed, wetted | Operating mode | Required; used to select temperature/flux scenarios |
| **S. Area parent bin (m²)** | float | m² | 26, 26.1, 51.6 | Surface area of the parent poloidal segment | Required; converted to float |
| **Surface area (m²)** | float | m² | 0.886, 0.0999, 25.1 | Effective surface area for this bin mode | Required; converted to float; must be > 0 |
| **f (ion flux scaling factor)** | float | — | 0.919, 0.0808, 0, 1.0 | Fraction of incident ion flux reaching this surface | Required; converted to float; typically 0–1 |
| **location** | string | — | FW, DIV | Location indicator (First Wall or Divertor) | Required; used for grouping and physics selection |

**Usage**:
- **mode**: Determines plasma-facing temperature and flux conditions. Recognized modes include:
  - `high_wetted`, `hw`: High-power wetted area
  - `low_wetted`, `lw`: Low-power wetted area
  - `wetted`, `wet`: Generic wetted area
  - `shadowed`, `shadow`: Shadowed region (reduced flux, lower temperature)
- **S. Area parent bin**: Reference surface area (e.g., entire poloidal segment)
- **Surface area**: Actual area of this mode (e.g., just the wetted fraction or shadowed area)
- **f (ion flux scaling factor)**: Flux fraction relative to reference value. Typically:
  - 0.9–1.0 for high-flux areas
  - 0.01–0.1 for medium-flux areas
  - 0 for fully shadowed regions
- **location**: Used to determine:
  - Physics models (different temperature/flux scaling for FW vs. DIV)
  - Grouping for summary statistics and plotting

**Calculated Property**: `ion_scaling_factor = f_ion_flux_fraction × parent_bin_surf_area / surface_area`

---

### Optional Thermal Properties

| Column | Type | Units | Default | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **Coolant Temp. (K)** | float | K | 343.0 | Coolant temperature (rear boundary condition) | If missing or NaN, defaults to 343.0 K; used by temperature calculation functions |

**Usage**: Sets the rear boundary condition (coolant) temperature for the material slab.

---

### Optional Solver Configuration

| Column | Type | Units | Default | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **rtol** | float | — | 1e-10 | Relative tolerance for ODE solver | If missing or NaN, defaults to 1e-10; must be > 0 |
| **atol** | float | — | 1e10 | Absolute tolerance for ODE solver | If missing or NaN, defaults to 1e10; must be > 0 |
| **FP max. stepsize (s)** | float | seconds | 5.0 | Maximum time step during flat-top (FP) phase | If missing or NaN, defaults to 5.0 s; must be > 0 |
| **Max. stepsize no FP (s)** | float | seconds | 100.0 | Maximum time step outside flat-top | If missing or NaN, defaults to 100.0 s; must be > 0 |

**Usage**: Control FESTIM's numerical solver behavior:
- **rtol**: Tighter (lower) values increase accuracy but slow the solver
- **atol**: Absolute tolerance; typically large for concentration units
- **FP max. stepsize**: Smaller steps during sensitive flat-top phases
- **Max. stepsize no FP**: Larger steps during ramp-up/down to save computation

These are stored in `BinConfiguration` and used by FESTIM's time-stepping scheme.

---

### Optional Boundary Condition Configuration

| Column | Type | Units | Default | Description | Handling |
|--------|------|-------|---------|-------------|----------|
| **BC Plasma Facing Surface** | string | — | "Robin - Surf. Rec. + Implantation" | Boundary condition at plasma-facing surface | If missing or NaN, defaults to "Robin - Surf. Rec. + Implantation"; must match one of the supported BC types |
| **BC rear surface** | string | — | "Neumann - no flux" | Boundary condition at rear (coolant-facing) surface | If missing or NaN, defaults to "Neumann - no flux"; typically "Dirichlet - 0 concentration" or "Neumann - no flux" |

**Supported BC Types**:

**Plasma-facing surface**:
- `"Robin - Surf. Rec. + Implantation"`: Combines surface recombination (Robin) with volumetric implantation sources
- `"Dirichlet - 0 concentration + Implantation"`: Fixed zero concentration at surface with volumetric implantation
- `"Dirichlet - Analyttical implantation approximation"`: Analytical surface concentration (Dirichlet) approximating implantation effects

**Rear surface**:
- `"Dirichlet - 0 concentration"`: Zero concentration at rear (trapping only)
- `"Neumann - no flux"`: No particle flux at rear (sealed boundary)

**Usage**: Selects which boundary condition implementation to use in `make_dynamic_mb_model`. Each BC type affects:
- How implantation is modeled (volumetric sources vs. Dirichlet approximation)
- Whether surface recombination is active

---

## Bin Class Structure

### Core Properties (stored in `Bin` instance)

```python
class Bin:
    # Geometric
    bin_number: int                 # CSV bin number
    z_start, r_start: float         # Start coordinates (m)
    z_end, r_end: float             # End coordinates (m)
    
    # Material
    material: Material              # Material object (from materials.csv)
    thickness: float                # Armor thickness (m)
    cu_thickness: float             # Copper backing (m)
    
    # Operating
    mode: str                       # Operating mode (hw, lw, shadowed, etc.)
    parent_bin_surf_area: float     # Parent segment area (m²)
    surface_area: float             # This bin's area (m²)
    f_ion_flux_fraction: float      # Ion flux fraction (0–1)
    location: str                   # Location (FW, DIV)
    coolant_temp: float             # Coolant temperature (K)
    
    # Configuration
    bin_configuration: BinConfiguration  # Solver & BC settings
    bin_id: int                     # CSV row index (1-based)
    
    # Calculated
    ion_scaling_factor: float       # = f × parent_area / surface_area
```

### Computed Properties

| Property | Type | Returns | Computation |
|----------|------|---------|-------------|
| **material_name** | property | str | `material.name` or fallback to string representation |
| **copper_thickness** | property | float | Alias for `cu_thickness` (for HISP compatibility) |
| **start_point** | property | (float, float) | `(z_start, r_start)` |
| **end_point** | property | (float, float) | `(z_end, r_end)` |
| **length** | property | float | Poloidal-toroidal distance: `sqrt((z_end - z_start)² + (r_end - r_start)²)` |
| **is_first_wall** | property | bool | `location.upper() == "FW"` |
| **is_divertor** | property | bool | `location.upper() in ["DIV", "DIVERTOR"]` |
| **is_shadowed** | property | bool | `mode.lower() in ["shadowed", "shadow"]` |
| **is_wetted** | property | bool | `mode.lower() in ["wetted", "wet", "hw", "lw", "high_wetted", "low_wetted"]` |

---

## Loading Process

### `CSVBinLoader` Workflow

1. **Initialize**:
   ```python
   loader = CSVBinLoader("input_files/input_table.csv")
   ```
   - Reads CSV file (searches `input_files/` if relative path given)
   - Validates presence of required columns
   - Loads materials from `input_files/materials.csv` (default location)

2. **Validation**:
   - Checks for required columns: `Bin number`, `Z_start (m)`, `R_start (m)`, `Z_end (m)`, `R_end (m)`, `Material`, `Thickness (m)`, `Cu thickness (m)`, `mode`, `S. Area parent bin (m^2)`, `Surface area (m^2)`, `f (ion flux scaling factor)`, `location`
   - Raises `ValueError` if any required column is missing

3. **Load Bins**:
   ```python
   reactor = loader.load_reactor()  # or bins = loader.load_all_bins()
   ```
   - For each CSV row:
     - Extract required geometric, material, and operating properties
     - Look up material in loaded materials dictionary (case-insensitive)
     - Raise `ValueError` if material not found
     - Extract optional properties (thermal, solver, BC) with defaults
     - Create `BinConfiguration` with these parameters
     - Create `Bin` instance
   - Returns `Reactor` (or `BinCollection`)

### Error Handling

| Condition | Error Type | Message |
|-----------|-----------|---------|
| CSV file not found | `FileNotFoundError` | "CSV file not found at '{csv_path}' or '{alt}'" |
| Missing required column | `ValueError` | "Missing required columns in CSV: {missing_columns}" |
| Material not in materials.csv | `ValueError` | "Unknown material '{material}' in CSV row {row_index + 1}. Available materials: {list}" |
| Non-Material object passed to Bin | `TypeError` | "Bin.material must be a Material instance. Ensure CSVBinLoader matches material names to materials.csv" |
| Invalid solver parameters (e.g., rtol ≤ 0) | `ValueError` | "rtol must be positive, got {value}" (similar for atol, fp_max_stepsize, max_stepsize_no_fp) |

---

## Default Values Summary

When a CSV column is missing or contains NaN:

| Property | Default | Applied in |
|----------|---------|-----------|
| `Coolant Temp. (K)` | 343.0 | CSVBinLoader.load_bin_from_row |
| `rtol` | 1e-10 | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `atol` | 1e10 | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `FP max. stepsize (s)` | 5.0 | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `Max. stepsize no FP (s)` | 100.0 | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `BC Plasma Facing Surface` | "Robin - Surf. Rec. + Implantation" | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `BC rear surface` | "Neumann - no flux" | CSVBinLoader.load_bin_from_row → BinConfiguration |
| `bin_configuration` (entire object) | Default BinConfiguration | Bin.__init__ (if None passed) |

**Default BinConfiguration** (if bin_configuration is not provided or all solver/BC columns are missing):
```python
BinConfiguration(
    rtol=1e-10,
    atol=1e10,
    fp_max_stepsize=5.0,
    max_stepsize_no_fp=100.0,
    bc_plasma_facing_surface="Robin - Surf. Rec. + Implantation",
    bc_rear_surface="Neumann - no flux"
)
```

---

## Usage Examples

### Load a Reactor and Inspect Bins

```python
from bins_from_csv.csv_bin_loader import CSVBinLoader

loader = CSVBinLoader("input_files/input_table.csv")
reactor = loader.load_reactor()

print(f"Total bins: {len(reactor)}")
print(f"First-wall bins: {len(reactor.first_wall_bins)}")
print(f"Divertor bins: {len(reactor.divertor_bins)}")

# Access specific bin
bin_1 = reactor.get_bin_by_number(1)
print(f"Bin mode: {bin_1.mode}, location: {bin_1.location}")
print(f"Length: {bin_1.length:.3f} m")
print(f"Ion scaling factor: {bin_1.ion_scaling_factor:.4f}")
```

### Filter Bins by Criteria

```python
# Get all tungsten bins
w_bins = reactor.get_bins_by_material("W")

# Get all divertor wetted bins
div_wetted = [b for b in reactor.get_bins_by_location("DIV") if b.is_wetted]

# Get all shadowed regions
shadowed = [b for b in reactor if b.is_shadowed]
```

### Access Bin Configuration

```python
bin_1 = reactor.bins[0]
config = bin_1.bin_configuration

print(f"Solver rtol: {config.rtol}")
print(f"Plasma-facing BC: {config.bc_plasma_facing_surface}")
print(f"Rear BC: {config.bc_rear_surface}")
```

---

## Special Handling and Quirks

### 1. Material Matching
- Material names in CSV are matched **case-insensitively** against `materials.csv`
- If exact match fails, a case-insensitive search is performed
- **No** fuzzy matching; names must match exactly (ignoring case)

### 2. Ion Flux Fraction
- `f (ion flux scaling factor)` = 0 means **no ion flux to this surface** (fully shadowed)

### 3. Mode Variations
- The loader accepts any string for `mode` (no validation)
- The **model builder** (`new_mb_model.py`) does not use `mode` to select physics, it creates the ion flux function based on the surface areas and the ion flux scaling factor. Mode option is kept for consistency with previous (and current) nomenclature of iter subbins.
- Common conventions:
  - `high_wetted`, `hw`: When a bin has 3 different subbins, the region receiving higher ion fluxes is represented by the high_wetted subbin.
  - `low_wetted`, `lw`: Similarly as before, the region receiving lower ion fluxes, but still higher than zero, is represented by the lw_wetted subbin.
  - `wetted`, `wet`: Subbin mode representing the region receiving ion fluxes when there are only two types of subbins.
  - `shadowed`, `shadow`: Subbins representing the areas completely shadowed and not receiving ion fluxes.
- 

### 4. Boundary Condition Selection
- The model builder (`make_dynamic_mb_model`) reads `bin_configuration.bc_plasma_facing_surface` and `bin_configuration.bc_rear_surface`
- Each BC string must exactly match one of the supported types
- Typos or variants (e.g., "Robin" vs "robin", extra spaces) will cause a `ValueError: Unsupported plasma-facing BC`

### 5. Temperature Calculation
- Material name determines which temperature function is used:
  - `"W"` or starting with `"SS"`: uses `calculate_temperature_W`
  - `"B"`: uses `calculate_temperature_B`
  - Other names: raises `ValueError("Unsupported material")`
- The `cu_thickness` is passed to temperature functions to account for copper backing

### 6. Solver Tolerances
- **rtol** (relative tolerance) should be tight (e.g., 1e-9 to 1e-10) for accuracy
- **atol** (absolute tolerance) is typically large (1e10) because concentrations can be very large (particle/m³)
- Tighter tolerances slow the solver; typical production values are around the defaults

---

## Common Pitfalls

| Issue | Cause | Solution |
|-------|-------|----------|
| "Unknown material" error | Material name in CSV doesn't match `materials.csv` | Check spelling and case in both files |
| "Unsupported material" in temperature | Material name doesn't start with W/SS or isn't B | Add temperature function for new materials in `new_mb_model.py` |
| "Unsupported plasma-facing BC" | BC string has typo or extra space | Check exact spelling against supported BC list |
---

## Related Files

- **`input_files/input_table.csv`**: Actual bin data (rows = bin configurations)
- **`input_files/materials.csv`**: Material properties referenced by bin rows
- **`bins_from_csv/csv_bin.py`**: `Bin`, `BinConfiguration`, `BinCollection`, `Reactor` classes
- **`bins_from_csv/csv_bin_loader.py`**: `CSVBinLoader` and loading logic
- **`hisp/src/hisp/festim_models/new_mb_model.py`**: Uses `Bin` to build FESTIM models
- **`materials/materials_loader.py`**: Loads materials from CSV
- **`materials/materials.py`**: `Material` and `Trap` dataclasses