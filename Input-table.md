# `input_table.csv` — Format and field descriptions

This page documents the expected format and semantics of `input_files/input_table.csv`, the primary per-bin configuration used by the CSV-driven pipeline.

Location

- Default path: `input_files/input_table.csv`
- Loader: `bins_from_csv/csv_bin_loader.py` (class `CSVBinLoader`). The loader validates required columns and raises an informative error if any required column is missing.

File format

- Standard CSV (comma-separated). The loader expects a header row with column names.
- Required columns (exact strings expected by the loader):
  - `Bin number` — integer. Logical identifier for the bin (can repeat when a single bin has multiple rows for different "modes").
  - `Z_start (m)` — float. Start coordinate Z in meters (geometry coordinate system used by your reactor mesh).
  - `R_start (m)` — float. Start coordinate R in meters.
  - `Z_end (m)` — float. End coordinate Z in meters.
  - `R_end (m)` — float. End coordinate R in meters.
  - `Material` — string. Name of the material as defined in `input_files/materials.csv` (case-insensitive match is performed).
  - `Thickness (m)` — float. Material thickness (m).
  - `Cu thickness (m)` — float. Copper backing thickness (m) or 0 if none.
  - `mode` — string. Human-readable mode label describing e.g. `high_wetted`, `low_wetted`, `shadowed`, `wetted`. Used for bookkeeping and may control flux scaling logic in scenario scripts.
  - `S. Area parent bin (m^2)` — float. Parent bin surface area in square meters (used when bins are subdivisions of a parent patch).
  - `Surface area (m^2)` — float. Surface area of this specific row/patch in m^2.
  - `f (ion flux scaling factor)` — float. Fraction or scaling factor for the ion flux assigned to this bin. (Some CSV versions used the older column name `f (ion flux fraction)`; the loader accepts the canonical `f (ion flux scaling factor)`.)
  - `location` — string. Physical location group for the bin, e.g. `FW` (first wall), `Div` (divertor), etc. Used by scenario scripts to pick flux tables or boundary conditions.

Optional columns and simulation settings

The loader recognizes several optional columns (with defaults shown):

- `Coolant Temp. (K)` — float (default: `343.0`). Bulk coolant temperature used as a boundary condition or reference.
- `rtol` — float (default: `1e-10`). Relative tolerance used by the numerical solver for this bin.
- `atol` — float (default: `1e10`). Absolute tolerance used by the numerical solver.
- `FP max. stepsize (s)` — float (default: `5.0`). Maximum time-step when using fixed-point iteration (if relevant).
- `Max. stepsize no FP (s)` — float (default: `100.0`). Maximum time-step when not using fixed-point iteration.
- `BC Plasma Facing Surface` — string (default: `Robin - Surf. Rec. + Implantation`). Boundary condition description for the plasma-facing surface. Typical values used in the repository:
  - `Robin - Surf. Rec. + Implantation`
  - `Dirichlet - 0 concentration + Implantation`
  - `Dirichlet - Analytical implantation approximation`
- `BC rear surface` — string (default: `Neumann - no flux` or `Dirichlet - 0 concentration`). Rear-surface boundary condition.

Behaviour and validation

- The loader (`CSVBinLoader._validate_csv`) will raise `ValueError` listing any missing required columns. Make sure header names exactly match those listed above (including capitalization and parentheses).
- Material matching is case-insensitive but must match an entry loaded from `input_files/materials.csv`. If no material match is found the loader raises a `ValueError` listing available materials.
- Numeric fields should be parseable as floats/integers. Scientific notation (e.g., `1E-06`) is accepted.
- Rows are read in order; `bin_id` is assigned as the 1-based row number and is available in the created `Bin` objects.
- The `mode` and `location` fields are primarily for bookkeeping and scenario selection; ensure they match the strings used by your scenario scripts.

Examples

Minimal example row (single-line CSV with header and a single bin):

```csv
Bin number,Z_start (m),R_start (m),Z_end (m),R_end (m),Material,Thickness (m),Cu thickness (m),mode,S. Area parent bin (m^2),Surface area (m^2),f (ion flux scaling factor),location
1,-2.51,4.1,-1.5,4.1,W,0.006,0.002,high_wetted,26,0.886,0.919,FW
```

Example with optional solver columns:

```csv
...,f (ion flux scaling factor),location,rtol,atol,FP max. stepsize (s),Max. stepsize no FP (s),BC Plasma Facing Surface,BC rear surface
...,0.9,FW,1e-8,1e-6,10,100,Robin - Surf. Rec. + Implantation,Neumann - no flux
```

Common issues & troubleshooting

- Missing required column error: verify header names and that the file is saved as a CSV (not Excel or with semicolons).
- Unknown material error: check `input_files/materials.csv` for exact material names. Material matching is case-insensitive but must exist.
- Non-numeric values in numeric columns: remove stray characters (units in the cell) and use numeric-only values; units must be indicated only in the header.

See also

- `bins_from_csv/csv_bin_loader.py` — implementation of the CSV loader.
- `bins_from_csv/csv_bin.py` — `Bin` and `BinConfiguration` dataclasses that describe how values from the CSV are used.

---