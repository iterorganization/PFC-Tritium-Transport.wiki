Every simulation is driven by an **input folder** containing up to five files.

| File | Required | Purpose |
|---|---|---|
| `input_table.csv` | Yes | One row per simulation unit (bin + mode) |
| `materials.csv` | Yes | Material parameters (diffusivity, traps, …) |
| `<scenario>.py` | Yes | Pulse sequence and plasma data file paths |
| `mesh.py` | Recommended | Custom vertex arrays per bin; default mesh used if absent |
| `temperature_models.py` | Optional | Per-material temperature callables overriding HISP defaults |

A fully working example lives in [`input_files_example/`](../input_files_example/).

---

## `input_table.csv`

Each row defines **one simulation run** (one physical bin + one operating mode).  
Multiple rows can share the same `Bin number` / `Flux ID` value — those are called sub-bins of the same parent geometry bin (e.g. `high_wetted`, `low_wetted`, `shadowed`).

Column names are matched **case-insensitively** and tolerate spaces, underscores, and parentheses.

### Required columns

| Canonical name | Accepted aliases | Type | Description |
|---|---|---|---|
| `Bin number` / `Flux ID` | `flux_id`, `FluxID` | int | Links this row to `Bin_Index` in the flux data files. Multiple rows can share the same value. |
| `Material` | `material`, `mat` | str | Material name; must match a key in `materials.csv` |
| `Thickness (m)` | `thickness` | float | Total PFC layer thickness in metres |
| `Cu thickness (m)` | `cu_thickness` | float | Copper heat-sink thickness in metres (0 if none) |
| `mode` | `Mode` | str | Operating mode label (`high_wetted`, `low_wetted`, `shadowed`, `wetted`, …) |
| `S. Area parent bin (m^2)` | `parent_area`, `sareaparentbin` | float | Total surface area of the parent geometry bin (m²) |
| `Surface area (m^2)` | `surface_area`, `surfacearea` | float | Surface area belonging to *this* mode of the bin (m²) |
| `f (ion flux scaling factor)` | `Ion flux wetted fraction`, `ion_flux_wetted_fraction` | float | Fraction of the ion flux that reaches this mode (0–1) |
| `location` | `Location`, `loc` | str | Region label (`FW` for First Wall, `DIV` for Divertor, etc.) |

### Optional columns

| Column | Default | Description |
|---|---|---|
| `Sim. ID` | 1-based row number | Unique integer ID for this simulation row; used by runners and SLURM |
| `Z_start (m)` | 0.0 | Poloidal Z start coordinate (m) |
| `R_start (m)` | 0.0 | Toroidal R start coordinate (m) |
| `Z_end (m)` | 0.0 | Poloidal Z end coordinate (m) |
| `R_end (m)` | 0.0 | Toroidal R end coordinate (m) |
| `Coolant Temp. (K)` | 343.0 | Coolant temperature (K) |
| `rtol` | `1e-10` | Relative solver tolerance (FESTIM) |
| `atol` | `1e10` | Absolute solver tolerance (FESTIM) |
| `FP max. stepsize (s)` | `5.0` | Maximum timestep during FP pulses (s) |
| `Max. stepsize no FP (s)` | `100.0` | Maximum timestep outside FP pulses (s) |
| `BC Plasma Facing Surface` | `Robin - Surf. Rec. + Implantation` | Plasma-facing BC (see below) |
| `BC rear surface` | `Neumann - no flux` | Rear surface BC (see below) |
| `Calculate Implantation Parameters` | `Yes` | `Yes`/`No` — whether to derive implantation range from flux data |
| `Atom view factor` | 1.0 | Multiplier on atom flux for this bin |

### Derived quantity

`ion_scaling_factor = f × S_parent / S_bin`

This is computed automatically from the three CSV columns and stored on the `Bin` object.

### Valid BC values

**Plasma-facing surface (`BC Plasma Facing Surface`)**

| Value | Description |
|---|---|
| `Robin - Surf. Rec. + Implantation` | Gaussian volumetric source + surface recombination (default) |
| `Dirichlet - 0 concentration + Implantation` | Gaussian volumetric source + zero concentration Dirichlet |
| `Dirichlet - Analyttical implantation approximation` | Analytical surface concentration (no volumetric source) |

**Rear surface (`BC rear surface`)**

| Value | Description |
|---|---|
| `Neumann - no flux` | Zero outward flux (default, conservative) |
| `Dirichlet - 0 concentration` | Zero concentration (permeation allowed) |
| `Robin - Surf. Rec.` | Surface recombination at rear |

---

## `materials.csv`

The file uses a **horizontal (transposed) layout**: each material occupies two consecutive columns — the first column holds parameter names, the second holds values. Multiple materials sit side-by-side, separated by blank columns.

### Material-level parameters

| Parameter | Type | Description |
|---|---|---|
| `Material_name` | str | Name referenced in `input_table.csv` (case-insensitive when loading) |
| `Mat_density` | float | Atomic number density (atoms/m³) |
| `D0` | float | Pre-exponential diffusion coefficient (m²/s) |
| `E_D` | float | Diffusion activation energy (eV) |
| `K_R` | float | Recombination coefficient pre-exponential (optional) |
| `E_R` | float | Recombination activation energy (eV) (optional) |
| `N_traps` | int | Number of trapping sites defined below |

### Per-trap parameters (repeated N_traps times)

| Parameter | Description |
|---|---|
| `Trap_density` | Trap density as atomic fraction |
| `k_0` | Trapping rate pre-exponential (m³/s) |
| `E_k` | Trapping activation energy (eV) |
| `p_0` | De-trapping rate pre-exponential (1/s) |
| `E_p` | De-trapping activation energy (eV) |

The three materials shipped in `input_files/materials.csv` are `W` (2 traps), `B` (4 traps), and `SS` (1 trap).

---

## `mesh.py`

`mesh.py` must expose a dict called `BINS_MESHES`:

```python
BINS_MESHES: Dict[int, MeshBin]  # sim_id → MeshBin
```

`MeshBin` (from `meshing`) links a `sim_id` to a NumPy array of vertex positions.

### Graded mesh helper

```python
def graded_vertices(L, h0, r):
    """
    L  : domain length = bin.thickness (m)
    h0 : first element size at x=0 (plasma-facing surface)
    r  : growth ratio (>1 → elements grow away from surface)
    """
```

**Typical values**

| Material | h0 | r | Notes |
|---|---|---|---|
| W (FP pulses) | `5e-10` | `1.03` | Fine surface resolution for FP |
| W (analytical BC) | `1e-8` | `1.02` | Coarser — faster |
| B | Thin layer; default mesh generated from thickness | — | Default if not in `BINS_MESHES` |

If a `sim_id` is not in `BINS_MESHES`, HISP generates a default graded mesh with `h0=1e-10`, `r=1.05`.

---

## `<scenario>.py`

The scenario file must define two module-level variables:

| Variable | Type | Description |
|---|---|---|
| `scenario` | `Scenario` | The pulse sequence to simulate |
| `plasma_data_handling` | `PlasmaDataHandling` | Paths to all `.dat` flux and heat-load files |

All data file paths are set **inside this file** — no paths are hardcoded in the runners. See [Pulses-and-Scenarios](Pulses-and-Scenarios.md) for how to build a `Scenario`, and [`input_files_example/example_scenario.py`](../input_files_example/example_scenario.py) for a complete example.

---

## `temperature_models.py` (optional)

Declares custom temperature callables for specific materials, overriding HISP's built-in models.  
The file must expose either:

- `TEMPERATURE_MODELS: dict[str, callable]`, or
- `get_temperature_models() -> dict[str, callable]`

Keys are material names (case-insensitive). Values are callables accepting any subset of:  
`x, heat_flux, coolant_temp, thickness, copper_thickness, bin, pulse, t, scenario, plasma_data_handling`.

See [`input_files_example/temperature_models.py`](../input_files_example/temperature_models.py) for a worked example.