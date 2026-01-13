# Materials and Traps Reference Guide

## Overview

Materials in PFC-Tritium-Transport define the physical properties of armor and backing layers used in ITER simulations. Each material includes:
- Diffusion parameters (D0, E_D)
- Trap/defect information (density, trapping and detrapping energies, capture/release rates)
- Optional recombination parameters (K_R, E_R)

Materials are loaded from `input_files/materials.csv` and referenced by name in `input_files/input_table.csv`. The loader is **tolerant to multiple CSV layouts** (horizontal/transposed blocks or vertical rows) and column naming variations.

---

## Data Classes

### `Trap` Dataclass

```python
@dataclass
class Trap:
    Trap_density: float       # Atomic fraction (0–1) relative to material density
    k_0: Optional[float]      # Capture prefactor (m³/s at T=1K or atomic units)
    E_k: Optional[float]      # Capture activation energy (eV)
    p_0: Optional[float]      # Release prefactor (1/s)
    E_p: Optional[float]      # Release activation energy (eV)
```

**Purpose**: Represents a single trap/defect type within a material.

**Parameters**:

| Parameter | Type | Units | Example | Description |
|-----------|------|-------|---------|-------------|
| **Trap_density** | float | atomic fraction | 0.0001, 0.0008, 0.687 | Trap concentration as a **fraction of material atomic density**. Must be > 0 to create a trap. Absolute trap density = `Trap_density × Material.Mat_density` (atoms/m³) |
| **k_0** | float | m³/s (or atomic units) | 3.58e-16, 7.46e-17 | Trap capture rate prefactor. Used in Arrhenius form: k(T) = k_0 × exp(-E_k / (kB × T)) |
| **E_k** | float | eV | 0.28, 0.3, 0.59 | Capture activation energy.  |
| **p_0** | float | 1/s | 1e13 | Release rate prefactor. Used in Arrhenius form: p(T) = p_0 × exp(-E_p / (kB × T)) |
| **E_p** | float | eV | 0.85, 1.052, 0.7 | Release activation energy (binding energy).  |

**In FESTIM**: Traps are implemented as reactions where mobile species (D or T) capture at empty traps and release when thermally activated.

---

### `Material` Dataclass

```python
@dataclass
class Material:
    name: str                      # Material identifier (W, B, SS316L, etc.)
    Mat_density: float             # Total atomic density (atoms/m³)
    D0: float                      # Diffusivity prefactor (m²/s)
    E_D: float                     # Diffusion activation energy (eV)
    N_traps: int                   # Number of distinct trap types
    traps: List[Trap]              # List of Trap objects
    K_R: Optional[float]           # Surface recombination prefactor (optional)
    E_R: Optional[float]           # Surface recombination activation energy (optional)
```

**Purpose**: Complete material definition with diffusion, traps, and surface recombination.

**Parameters**:

| Parameter | Type | Units | Example | Default | Description |
|-----------|------|-------|---------|---------|-------------|
| **name** | str | — | "W", "B", "SS" | Required | Material name used to match CSV rows to materials. Case-insensitive in lookups |
| **Mat_density** | float | atoms/m³ | 6.34e28, 1.34e29, 8.45e28 | Required | Total atomic density. Used to convert trap atomic fractions to absolute densities |
| **D0** | float | m²/s | 2.06e-7, 1.07e-6, 1.45e-6 | Required | Diffusivity prefactor (Arrhenius). Temperature-dependent diffusivity: D(T) = D0 × exp(-E_D / (kB × T)) |
| **E_D** | float | eV | 0.28, 0.3, 0.59 | Required | Diffusion activation energy. |
| **K_R** | float | — | 7.94e-17, 0, 1.75e-24 | None | **Optional** surface recombination prefactor. Used when surface recombination BC is applied |
| **E_R** | float | eV | -2, 0, -0.594 | None | **Optional** surface recombination activation energy. Associated with K_R |
| **N_traps** | int | — | 1, 2, 4 | 0 | Number of distinct trap types in this material. If > 0, the `traps` list must have N_traps entries |
| **traps** | List[Trap] | — | — | [] | List of Trap objects. Length must equal N_traps |

---

## CSV Input Format

### Layout: Horizontal/Transposed Blocks (Current PFC-TT Format)

The file uses **paired columns** where each material occupies a **2-column block** (key | value) repeated across the sheet:

```
Material_name,W,,Material_name,B,,Material_name,SS
Mat_density,6.3382E+028,,Mat_density,1.34E+029,,Mat_density,8.45E+028
D0,2.06E-07,,D0,1.07E-06,,D0,1.45E-06
E_D,0.28,,E_D,0.3,,E_D,0.59
K_R,7.94E-17,,K_R,0,,K_R,1.75E-24
E_R,-2,,E_R,0,,E_R,-0.594
N_traps,2,,N_traps,4,,N_traps,1
Trap_density,0.0001,,Trap_density,0.687,,Trap_density,0.0008
k_0,3.58E-16,,k_0,7.4627E-17,,k_0,2.65E-16
E_k,0.28,,E_k,0.3,,E_k,0.59
p_0,10000000000000,,p_0,10000000000000,,p_0,10000000000000
E_p,0.85,,E_p,1.052,,E_p,0.7
Trap_density,0.0001,,Trap_density,0.521,,
k_0,3.58E-16,,k_0,7.4627E-17,,
E_k,0.28,,E_k,0.3,,
p_0,10000000000000,,p_0,10000000000000,,
E_p,1,,E_p,1.199,,
(repeat for additional traps)
```

**Structure**:
- Each material starts at a new column pair (columns 0–1, then 3–4, then 6–7, etc.)
- Empty columns (2, 5, 8, etc.) act as visual separators
- For each material:
  - First 7 rows: header properties (Material_name, Mat_density, D0, E_D, K_R, E_R, N_traps)
  - Remaining rows: trap data in blocks of 5 rows (Trap_density, k_0, E_k, p_0, E_p) repeated N_traps times

**Column Naming Tolerance**:
- `Material_name` ↔ `Material` ↔ `name` (all equivalent)
- `D0` ↔ `D_0`
- `E_D` ↔ `E_D_eV`
- `Mat_density` ↔ `mat_density`
- Trap parameters also accept case variations

## Loading Process

### `CSVBinLoader` Integration

When `CSVBinLoader` loads bins from `input_table.csv`:

1. **Initialization**: Calls `load_materials(materials_csv_path)` (default: `input_files/materials.csv`)
2. **Material Lookup**: For each CSV bin row, looks up the material name and retrieves the corresponding `Material` object
3. **Error Handling**: If material name doesn't match any loaded material, raises `ValueError` with list of available materials

### `load_materials()` Function Workflow

```python
materials = load_materials("input_files/materials.csv")
# Returns: Dict[str, Material] where key = material.name
```

**Steps**:

1. **Read CSV** (pandas `read_csv` with `header=None`)
2. **Detect Layout**:
   - If first row contains "material_name" tokens → use horizontal/block parser
   - Otherwise → fallback to pair-of-columns parser
3. **Parse Blocks**:
   - For each material block found:
     - Read 7 header rows (material properties)
     - Read N_traps × 5 rows (trap blocks)
4. **Construct Material**:
   - Call `Material.from_dict(flat_dict)` to normalize keys and create trap objects
5. **Return Dictionary**: keyed by material name for fast lookup

**Error Handling**:
- FileNotFoundError if CSV not found
- Raises if materials.csv cannot be loaded (caught during CSVBinLoader init)
- Tolerates missing/NaN cells (non-critical fields set to None or defaults)

---

## Material.from_dict() Constructor

Converts a flat dictionary (from CSV) to a `Material` object:

```python
mat = Material.from_dict({
    'Material_name': 'W',
    'Mat_density': 6.3382e28,
    'D0': 2.06e-7,
    'E_D': 0.28,
    'K_R': 7.94e-17,
    'E_R': -2.0,
    'N_traps': 2,
    'Trap_density_1': 0.0001,
    'k_0_1': 3.58e-16,
    'E_k_1': 0.28,
    'p_0_1': 1e13,
    'E_p_1': 0.85,
    'Trap_density_2': 0.0001,
    # ...
})
```

**Key Features**:
- **Case-insensitive key matching** (e.g., `D0` or `d0` or `D_0` all work)
- **Flexible trap numbering**: Accepts both unsuffixed (`Trap_density`) and suffixed (`Trap_density_1`, `Trap_density_2`) keys
- **Automatic trap collection**: Scans dictionary for trap parameters and groups by suffix index
- **NaN/None handling**: Converts NaN and None to None for optional fields
- **Ignores unknown keys**: Any unrecognized keys are silently dropped (no `extras` dict)

---

## Usage in Model Building

### 1. FESTIM Material Creation

In `new_mb_model.py` `make_dynamic_mb_model()`:

```python
festim_material = F.Material(
    D_0=material.D0,           # Diffusivity prefactor (m²/s)
    E_D=material.E_D,          # Activation energy (eV)
    name=material.name,        # Material name
)
```

**Impact**: Defines the hydrogen diffusivity in the domain:
$$D(T) = D_0 \exp\left(\frac{-E_D}{k_B T}\right)$$

### 2. Trap/Reaction Creation

In `create_species_and_traps()`:

```python
for i in range(1, material.N_traps + 1):
    trap_params = material.traps[i - 1]
    
    # Convert atomic fraction to absolute density
    trap_density = trap_params.Trap_density × material.Mat_density
    
    # Create FESTIM reaction
    F.Reaction(
        k_0=trap_params.k_0,
        E_k=trap_params.E_k,
        p_0=trap_params.p_0,
        E_p=trap_params.E_p,
        volume=volume_subdomain,
        reactant=[mobile_D, empty_trap],  # Mobile species + empty trap sites
        product=trapped_D,                 # Trapped species
    )
```

**Impact**: Creates trapping reactions with temperature-dependent capture and release:
- **Capture rate**: $k(T) = k_0 \exp(-E_k / k_B T)$
- **Release rate**: $p(T) = p_0 \exp(-E_p / k_B T)$
- **Trap capacity**: `trap_density` (atoms/m³) determines total trap sites

### 3. Surface Concentration (Analytical Dirichlet BC)

In `make_dynamic_mb_model()` when BC is `"Dirichlet - Analytical implantation approximation"`:

```python
k_r0 = getattr(material, "K_R", None)
e_r0 = getattr(material, "E_R", None)

c_sD, c_sT = make_surface_concentration_time_function(
    temperature,
    combined_flux,
    material.D0,
    material.E_D,
    implantation_range,
    surface_x=0.0,
    k_r=k_r0,
    E_R=e_r0,
)
```

Inside `make_surface_concentration_time_function()`:

```python
def c_S(t):
    D_T = material.D0 × exp(-E_D / (kB × T_surf))
    K_T = material.K_R × exp(-E_R / (kB × T_surf)) if K_R is not None else 0
    
    # If K_T < 1e-16 (negligible recombination), omit sqrt term
    base = (phi × R_p) / D_T
    if K_T < 1e-16:
        return base  # Implantation-limited (diffusion dominates)
    else:
        return base + sqrt(phi / K_T)  # Recombination-limited (adds sqrt term)
```

**Impact**:
- **D0, E_D**: Control Fickian diffusion limit (temperature-dependent)
- **K_R, E_R**: Control surface recombination limit (temperature-dependent)
- When both competing mechanisms are significant, the surface concentration is a sum of both limits

### 4. Temperature Function Selection

In `make_temperature_function()`:

```python
material_name = bin.material.name

if material_name in ("W", "SS316L"):
    T_value = calculate_temperature_W(...)
elif material_name == "B":
    T_value = calculate_temperature_B(...)
else:
    raise ValueError(f"Unsupported material: {bin.material}")
```

**Impact**: Material name determines which temperature calculation is used. Each function uses different heat transfer equations and coolant/backing parameters.

---

## Common Materials in PFC-TT

### Tungsten (W)

| Property | Value | Notes |
|----------|-------|-------|
| Mat_density | 6.34e28 atoms/m³ | Highest density; low diffusion |
| D0 | 2.06e-7 m²/s | Very low pre-exponential |
| E_D | 0.28 eV | Low activation; diffuses readily at high T |
| K_R | 7.94e-17 | High recombination prefactor |
| E_R | -2.0 eV | Temperature-dependent recombination |
| N_traps | 2 | Two distinct defect types |
| Traps | ~10⁻⁴–10⁻⁴ a.f. | Low trap density; intrinsic defects |

**Characteristics**: Strongest armor material; excellent thermal conductivity; dominant recombination surface mechanism.

### Boron (B)

| Property | Value | Notes |
|----------|-------|-------|
| Mat_density | 1.34e29 atoms/m³ | Moderate density |
| D0 | 1.07e-6 m²/s | Moderate pre-exponential |
| E_D | 0.3 eV | Similar to W |
| K_R | 0 | No recombination |
| E_R | 0 | N/A |
| N_traps | 4 | Four trap types |
| Traps | ~0.128–0.687 a.f. | High trap density; strong trapping material |

**Characteristics**: Excellent getter material; traps hydrogen efficiently; no active surface recombination; used in regions needing inventory control.

### Stainless Steel 316L (SS316L)

| Property | Value | Notes |
|----------|-------|-------|
| Mat_density | 8.45e28 atoms/m³ | Similar to W |
| D0 | 1.45e-6 m²/s | Higher than W |
| E_D | 0.59 eV | Higher than W; less thermal diffusion |
| K_R | 1.75e-24 | Negligible recombination |
| E_R | -0.594 eV | Small/negative; weak recombination |
| N_traps | 1 | Single trap type |
| Traps | ~0.0008 a.f. | Moderate trap density |

**Characteristics**: Structural/backing material; low recombination; moderate diffusion; used as coolant-facing or intermediate layer.

---

## Validation and Requirements

### Required Fields

| Field | Type | Validation | Error if Missing |
|-------|------|-----------|------------------|
| **name** | str | Non-empty after strip | ValueError in CSVBinLoader |
| **Mat_density** | float | > 0 | ValueError on float() conversion |
| **D0** | float | ≥ 0 | ValueError on float() conversion |
| **E_D** | float | Any (typically 0–2 eV) | ValueError on float() conversion |
| **N_traps** | int | ≥ 0 | ValueError on int conversion |

### Optional Fields

| Field | Type | Default | Validation |
|-------|------|---------|-----------|
| **K_R** | float | None | If None, no surface recombination |
| **E_R** | float | None | Only used if K_R is present |
| **traps** | List[Trap] | [] | If N_traps > 0, must have ≥ N_traps entries |

### Per-Trap Validation

| Field | Type | Validation | Impact if Missing |
|-------|------|-----------|-------------------|
| **Trap_density** | float | > 0 for trap to be active | If 0 or NaN, trap is skipped |
| **k_0** | float | > 0 (typically 1e-17 – 1e-16) | If None/NaN, no capture (trap inactive) |
| **E_k** | float | Typically 0–1 eV | Controls temperature-dependence of capture |
| **p_0** | float | > 0 (typically 1e12 – 1e14) | If None/NaN, infinite trap hold (no release) |
| **E_p** | float | Typically 0–2 eV (positive) | Controls trap binding; higher = stronger |

---

## Handling of Missing/NaN Values

### In `materials_loader.py`

```python
def _is_nan(x):
    return x is None or (isinstance(x, float) and (x != x))
```

**Behavior**:
- NaN cells in CSV are converted to None
- None values are preserved through parsing
- When building Material.from_dict, None optional fields remain None
- Missing columns result in None (treated as NaN)

### In `Material.from_dict()`

```python
def _maybe_float(x):
    try:
        if x is None or (isinstance(x, float) and (x != x)):
            return None
        return float(x)
    except Exception:
        return None
```

**Behavior**:
- Tries to convert to float
- Returns None if conversion fails, x is None, or x is NaN
- Used for K_R, E_R, and trap parameters

### In Trap Collection

```python
if td_key is None or data.get(td_key) in (None, '', float('nan')):
    # no trap density for this index -> skip
    continue
```

**Behavior**:
- If a trap's `Trap_density` is missing/NaN, that trap is **skipped entirely**
- Other traps in the same material are unaffected
- Allows sparse trap definitions (e.g., only Trap 1 and 3 defined)

---

## Data Flow: CSV → Material Object → FESTIM Model

```
input_files/materials.csv
         ↓
    load_materials()
         ↓
  Dict[str, Material]  (e.g., {"W": Material(...), "B": Material(...), ...})
         ↓
  CSVBinLoader references materials by name from input_table.csv
         ↓
  Bin objects created with Material instances
         ↓
  new_mb_model.py uses material properties:
         ├─ D0, E_D → FESTIM diffusivity
         ├─ N_traps, traps → FESTIM reactions
         ├─ K_R, E_R → Surface concentration (analytical BC)
         ├─ Mat_density → Absolute trap densities
         └─ name → Temperature function selection
         ↓
  FESTIM model fully configured and ready to solve
```

---

## Common Issues and Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "Unknown material" error | Material name in input_table.csv doesn't match materials.csv | Check exact spelling and case (case-insensitive match is attempted but names must still be close) |
| "Unsupported material" in temperature | Material name not in {"W", "B"} and doesn't start with "SS" | Add temperature calculation function for new material in `new_mb_model.py` |
| CSV fails to parse | Horizontal/transposed layout not detected correctly | Ensure first row contains "Material_name" token or use simple 2-column-pair layout |
| Material names not consistent | CSV writing tool normalizes spaces or capitalization | Use consistent names across materials.csv and input_table.csv |

---

## Best Practices

1. **Material Names**: Use short, consistent names (e.g., "W", "B", "SS"). Avoid spaces or special characters.

2. **Trap Parameters**: Ensure all traps have non-null k_0, E_k, p_0, E_p if you want them to be active. Missing values mean that trap is not created.

3. **Temperature Dependence**: Choose E_k and E_p carefully; they strongly affect transient behavior.

4. **Recombination**: K_R values vary wildly, check literature for your material.

5. **Atomic Fractions**: Keep Trap_density values small (0.0001–0.7) to represent realistic defect concentrations. Very large values (>1) are physically unrealistic.

6. **CSV Format**: Use the horizontal/transposed block format (current standard) or ensure clear material block detection. Add "Material_name" labels in first row for robustness.

---

## Related Files

- **`input_files/materials.csv`**: Material definitions (horizontal/transposed format)
- **`materials/materials.py`**: `Material` and `Trap` dataclasses + `Material.from_dict()`
- **`materials/materials_loader.py`**: CSV parser and `load_materials()`
- **`bins_from_csv/csv_bin_loader.py`**: Loads materials and matches to bin rows
- **`hisp/src/hisp/festim_models/new_mb_model.py`**: Uses material properties to build FESTIM models
- **`docs/CSV_BIN_REFERENCE.md`**: Companion document for bin/CSV structure
