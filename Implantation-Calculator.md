`implantation_calculator.py` at the repository root.

---

## Purpose

Before each bin simulation runs, PFC-Tritium-Transport computes three particle-stopping parameters — implantation range, distribution width, and reflection coefficient — for both ions and atoms. These feed directly into the FESTIM model as the spatial shape of the volumetric particle source and as a flux attenuation factor.

The calculations are performed by `ImplantationCalculator`, with energy and angle of incidence read at runtime from the plasma flux data tables.

---

## Inputs

| Argument | Type | Unit | Description |
|---|---|---|---|
| `energy` | float or None | eV | Incident particle kinetic energy |
| `angle` | float or None | degrees | Angle of incidence (0° = normal to surface) |
| `material` | str or None | — | Target material: `'W'`, `'SS'`, or other (see below) |
| `particle_type` | str | — | `'ion'` or `'atom'` (currently does not change range/width; affects model dispatch context only) |

The energy and angle for each bin are not set by the user in CSV — they are read at runtime from the plasma flux data table columns `E_ion`, `alpha_ion`, `E_atom`, `alpha_atom` (keyed by `Bin_Index` = `flux_id`). This happens in `Bin.get_implantation_data()` inside `bins_from_csv/csv_bin.py`.

The first `FP` pulse is used to extract energy/angle; if no `FP` pulse exists, the first `GDC` or `Bake+GDC` pulse is tried instead. See [Pulses-and-Scenarios](Pulses-and-Scenarios.md) for pulse types.

---

## Outputs

`compute_implantation_params()` returns a dict with three keys:

| Key | Unit | Physical meaning |
|---|---|---|
| `implantation_range` | m | Mean projected range $R_p$ — depth of the peak of the implanted-particle distribution |
| `width` | m | Standard deviation $\sigma$ of the implanted distribution (straggle) |
| `reflection_coefficient` | — | Fraction of incident particles that are reflected (0–1); the rest are implanted |

Separate dicts are computed for ions and atoms and stored on the bin as:

```python
bin.implantation_params = {
    'ion':  {'implantation_range': …, 'width': …, 'reflection_coefficient': …},
    'atom': {'implantation_range': …, 'width': …, 'reflection_coefficient': …},
}
```

---

## Supported materials and parameters

### W (Tungsten) — `_compute_W()`

Range and width use a **linear-in-angle × power-law-in-energy** form:

$$R_p(E,\theta) = (a\,\theta + b) \cdot E^{\,c\,\theta + d}$$

$$\sigma(E,\theta) = (a'\,\theta + b') \cdot E^{\,c'\,\theta + d'}$$

| Coeff | Range value | Width value |
|---|---|---|
| $a$ (/ $a'$) | `-1.489e-13` | `-4.758e-14` |
| $b$ (/ $b'$) | `1.364e-10` | `7.699e-11` |
| $c$ (/ $c'$) | `3.327e-4` | `2.378e-4` |
| $d$ (/ $d'$) | `6.372e-1` | `6.342e-1` |

Reflection coefficient uses a **decay + asymptote** form with angle-dependent polynomial coefficients:

$$R(E,\theta) = C(\theta)\,e^{-E/E_0(\theta)} + R_\infty(\theta)$$

| Polynomial (quadratic in $\theta$) | Coefficients |
|---|---|
| $C(\theta)$ | `1.18563425e-05 θ² − 3.59873804e-03 θ + 0.2794883505` |
| $R_\infty(\theta)$ | `2.27921626e-05 θ² + 3.91091848e-03 θ + 2.80846081e-01` |
| $E_0(\theta)$ [eV] | `0.395762077 θ² − 52.5960886 θ + 2794.65408` |

<p align="center">
  <img src="https://github.com/user-attachments/assets/5dd638ad-a078-4520-9aec-382d27049c7b"
       alt="Fitted implantation parameters for tungsten"
       style="max-width: 900px; width: 100%; height: auto;">
  <br>
  <em>Figure 1: Fitted curves of the implantation parameters for tungsten (W).</em>
</p>

### SS (Stainless Steel) — `_compute_SS()`

Range and width use a **quadratic-in-angle × power-law-in-energy** form, fitted to TRIM data at 0°, 45°, 60°, 80°:

$$R_p(E,\theta) = A_R(\theta) \cdot E^{B_R(\theta)}$$

$$\sigma(E,\theta) = A_W(\theta) \cdot E^{B_W(\theta)}$$

| Polynomial | Coefficients |
|---|---|
| $A_R(\theta)$ [m/eV^B] | `3.20810e-15 θ² − 5.35410e-15 θ + 1.01511e-10` |
| $B_R(\theta)$ | `−5.80605e-6 θ² − 3.44069e-4 θ + 7.15748e-1` |
| $A_W(\theta)$ [m/eV^B] | `1.5099807e-15 θ² − 4.00416709e-14 θ + 7.216342e-11` |
| $B_W(\theta)$ | `−6.30609947e-6 θ² + 8.22290724e-5 θ + 0.667578617` |

Reflection coefficient uses the same functional form as W with SS-specific coefficients:

| Polynomial | Coefficients |
|---|---|
| $C(\theta)$ | `−5.86020535e-5 θ² + 3.06110162e-3 θ + 0.31582` |
| $R_\infty(\theta)$ | `1.1236e-4 θ² − 3.13524e-3 θ + 0.07494` |
| $E_0(\theta)$ [eV] | `−0.100817948 θ² + 6.34713048 θ + 1844.87181` |


<p align="center">
  <img src="https://github.com/user-attachments/assets/f6990cf3-a8ee-40b7-8359-77cc669eacc9"
       alt="Fitted implantation parameters for stainless steel"
       style="max-width: 900px; width: 100%; height: auto;">
  <br>
  <em>Figure 2: Fitted curves of the implantation parameters for stainless steel (SS).</em>
</p>


### B (Boron) and other materials

There is no dedicated boron model. B and all unrecognised materials fall back to `_compute_W()` with the tungsten coefficients.

```python
# dispatch in _compute_physics_based()
if mat == 'SS':
    return self._compute_SS(energy, angle, particle_type)
# Default to tungsten formula for W, B, and any other material
return self._compute_W(energy, angle, particle_type)
```

---

## Default fallback values

When `use_physics_model=False` (disabled) **or** when `energy` / `angle` / `material` is `None`, fixed constants are returned regardless of any inputs:

| Parameter | Default value |
|---|---|
| `implantation_range` | `3e-9` m (3 nm) |
| `width` | `1e-9` m (1 nm) |
| `reflection_coefficient` | `0.0` |

The `Calculate Implantation Parameters` column in `input_table.csv` controls whether the physics calculation is attempted. Setting it to `No` forces the bin to use these defaults even when energy/angle data exists. See [Input-Files-Reference](Input-Files-Reference.md#optional-columns).

---

## How results feed into the FESTIM simulation

The physics model is always called with `use_physics_model=True` in `run_new_csv_bin.py`. After computation, `bin.implantation_params` is passed to HISP's `make_dynamic_mb_model()` in `hisp/src/hisp/festim_models/new_mb_model.py`, where it drives two things:

### 1. Gaussian volumetric particle source (for implantation BCs)

When `BC Plasma Facing Surface` is `Robin - Surf. Rec. + Implantation` or `Dirichlet - 0 concentration + Implantation`, particles are deposited as a truncated Gaussian source term inside the material (FESTIM `ParticleSource`):

$$S(x) = \frac{\Gamma_\text{eff}}{\sigma\sqrt{2\pi}} \cdot \frac{\exp\!\left(-\frac{(x - R_p)^2}{2\sigma^2}\right)}{\int_0^L \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x'-R_p)^2}{2\sigma^2}}\,\mathrm{d}x'}$$

where:
- $R_p$ = `implantation_range` (separate values for ions and atoms)
- $\sigma$ = `width` (separate values for ions and atoms)
- The denominator renormalises the Gaussian to the actual material thickness $L$, conserving total particle current
- $\Gamma_\text{eff}$ = effective particle flux after applying the reflection coefficient (see below)

Ion and atom distributions use their respective $R_p$ and $\sigma$ independently.

### 2. Reflection coefficient — flux attenuation

Before building the source term, every flux function is wrapped to reduce it by the reflection coefficient:

```python
effective_flux(t) = raw_flux(t) × (1 − reflection_coefficient)
```

This is applied independently to ions and atoms:

- `deuterium_ion_flux × (1 − ion_reflection_coefficient)`
- `tritium_ion_flux   × (1 − ion_reflection_coefficient)`
- `deuterium_atom_flux × (1 − atom_reflection_coefficient)`
- `tritium_atom_flux   × (1 − atom_reflection_coefficient)`

### 3. Weighted range for analytical Dirichlet BC

When `BC Plasma Facing Surface = Dirichlet - Analyttical implantation approximation`, no volumetric source is used. Instead, HISP computes a time-dependent weighted average implantation range for the analytical surface concentration:

$$R_p^\text{weighted}(t) = \frac{\Gamma_\text{atom}(t) \cdot R_p^\text{atom} + \Gamma_\text{ion}(t) \cdot R_p^\text{ion}}{\Gamma_\text{atom}(t) + \Gamma_\text{ion}(t)}$$

This weighted range enters the analytical approximation for the surface concentration boundary condition.

---

## Model method and validity

The empirical fits for W were derived from TRIM stopping data. The comments in the source code describe the SS and W fits as covering angles 0°, 45°, 60°, 80°, which is the angular range over which polynomial interpolation is reliable.


---

## Known limitations and approximations

| Limitation | Detail |
|---|---|
| No dedicated B model | Boron bins use the tungsten polynomial fits |
| Unrecognised materials use W fallback | Any material not in `{'SS'}` falls back to `_compute_W()` |
| `particle_type` not yet used | The `particle_type` argument (`'ion'` vs `'atom'`) does not currently alter the range or width formulas — both use the same fit; only the dispatch to ion vs atom data lookup differs |
| No energy bounds checking | The fits are valid over the energy/angle range sampled in TRIM; extrapolation outside that range is not guarded |
| Steady-state flux for energy/angle lookup | Energy and angle are read from the steady-state values in the flux table (first FP or GDC pulse) — time-varying energy during ramps is not captured |
| No D vs T distinction | The same implantation range is applied to both deuterium and tritium; the mass difference (~10%) is not accounted for |
