This page documents the `input_files/materials.csv` file used to define material parameters consumed by the `Material` dataclass (`materials/materials.py`). The repository includes a tolerant loader that accepts two common layouts: a vertical layout (one material per row with named columns) and a horizontal/transposed block layout (parameter-name/value pairs repeated across columns). The loader is implemented in `materials/materials_loader.py` and is tolerant to small naming variations.

Location

- Default path: `input_files/materials.csv`
- Loader: `materials/materials_loader.py` (function `load_materials`).

Canonical fields and units

The material container expects the following canonical fields (recommended names shown; the loader accepts common variants):

- `Material_name` (or `Material`, `name`): string — material identifier used by `input_table.csv`.
- `Mat_density`: float — material atomic density in atoms/m^3.
- `D0`: float — pre-exponential diffusivity constant (m^2/s).
- `E_D`: float — activation energy for diffusion (eV).
- `K_R`: float (optional) — recombination rate prefactor.
- `E_R`: float (optional) — recombination activation energy (eV).
- `N_traps`: int — number of trap populations defined for this material.

Trap parameter block (per trap)

If `N_traps` > 0, define one trap block per trap with the following keys (the loader accepts both unsuffixed first-trap keys and numbered keys like `Trap_density_1`, `k_0_1`, etc.):

- `Trap_density`: float — trap density (units consistent with model, e.g., fraction or density depending on code expectations).
- `k_0`: float (optional) — trapping/detrapping rate prefactor.
- `E_k`: float (optional) — activation energy for trapping/detrapping (eV).
- `p_0`: float (optional) — detrapping prefactor.
- `E_p`: float (optional) — detrapping activation energy (eV).

Loader layout options

1) Horizontal / transposed block layout (example like the repository's `materials.csv`):

- The file is arranged as repeated blocks of two columns: the first column in a block contains parameter names (e.g., `Material_name`, `Mat_density`, `D0`, ...), the second column contains the corresponding value for that material. Blocks for different materials are placed side-by-side across the sheet. Blank columns separate blocks.

Example fragment (simplified):

```csv
Material_name,W,,Material_name,B
Mat_density,6.3382E+028,,Mat_density,1.34E+029
D0,2.06E-07,,D0,1.07E-06
E_D,0.28,,E_D,0.3
N_traps,2,,N_traps,4
Trap_density,1.00E-04,,Trap_density,6.87E-01
k_0,3.58E-16,,k_0,7.4627E-17
E_k,0.28,,E_k,0.3
p_0,1.00E+13,,p_0,1.00E+13
E_p,0.85,,E_p,1.052
```

Parsing rules & tolerance

- The loader first checks for `Material_name` markers in the first row to detect the horizontal layout. When detected it reads a deterministic parameter order and collects trap blocks according to `N_traps`.
- If markers are not found, the loader falls back to interpreting every pair of columns as a material block.
- The loader is tolerant of common key name variations (e.g., `D_0` vs `D0`, `Mat_density` vs `mat_density`).
- Trap keys can be either repeated as unsuffixed (first trap) or suffixed with an index (e.g., `Trap_density_2`). The `Material.from_dict` constructor normalizes and creates `Trap` objects accordingly.

Units and numeric formats

- Use plain numeric values; scientific notation is allowed (`1E-06`, `2.5e3`, etc.).
- Avoid adding unit suffixes inside value cells (units belong in the header or documentation only).

Common pitfalls & tips

- Mixed blank cells: keep a consistent block layout and avoid stray blank columns within a material block.
- Incorrect `N_traps`: if `N_traps` is specified but the corresponding trap rows/columns are missing, traps will be ignored or fewer traps will be created. Ensure `N_traps` matches the number of trap entries provided.
- Material name mismatches: the `CSVBinLoader` relies on `Material` names from this file. If a material name in `input_table.csv` does not match exactly (case-insensitive), the loader will raise an error. Prefer simple unique names without commas.

Example: complete horizontal block with two materials (W and B)

```csv
Material_name,W,,Material_name,B
Mat_density,6.3382E+028,,Mat_density,1.34E+029
D0,2.06E-07,,D0,1.07E-06
E_D,0.28,,E_D,0.3
N_traps,2,,N_traps,4
Trap_density,1.00E-04,,Trap_density,6.87E-01
k_0,3.58E-16,,k_0,7.4627E-17
E_k,0.28,,E_k,0.3
p_0,1.00E+13,,p_0,1.00E+13
E_p,0.85,,E_p,1.052
Trap_density,0.0001,,Trap_density,5.21E-01
k_0,3.58E-16,,k_0,7.4627E-17
E_k,0.28,,E_k,0.3
p_0,1.00E+13,,p_0,1.00E+13
E_p,1,,E_p,1.199
```

Troubleshooting loader errors

- `FileNotFoundError`: ensure `input_files/materials.csv` exists or pass an explicit path to `materials_loader.load_materials()`.
- Unexpected parsing: open the CSV in a text editor to verify it is comma-separated and that blocks align vertically. The loader reads raw cells when attempting to detect the horizontal layout.

See also

- `materials/materials_loader.py` — tolerant parser and detection logic.
- `materials/materials.py` — `Material` and `Trap` dataclasses and `Material.from_dict` constructor.

---
