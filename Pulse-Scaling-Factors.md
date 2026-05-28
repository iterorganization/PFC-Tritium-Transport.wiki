There are three independent multipliers that scale the particle flux or heat load received by a bin.  They operate at different levels and are **multiplicative** — the final value applied to the FESTIM model is their product.

---

## The three scalings

### 1. `ion_scaling_factor` — per-bin, set in `input_table.csv`

```
ion_scaling_factor = f × S_parent / S_bin
```

| Symbol | CSV column | Description |
|---|---|---|
| `f` | `f (ion flux scaling factor)` / `Ion flux wetted fraction` | Fraction of the parent bin's ion flux that reaches this mode |
| `S_parent` | `S. Area parent bin (m^2)` | Total surface area of the parent geometry bin (m²) |
| `S_bin` | `Surface area (m^2)` | Surface area of this specific sub-bin / mode (m²) |

**Purpose:** accounts for wetted-area fractions when a single flux-data bin covers several operational modes with different exposed areas.

- A `shadowed` sub-bin typically has `f = 0.0`, giving `ion_scaling_factor = 0`.
- A `high_wetted` sub-bin might have `f ≈ 0.98` and a smaller area, giving `ion_scaling_factor > 1`.

This factor is applied **only to ion flux**. Atom flux is scaled separately by `atom_view_factor` (column `Atom view factor`, default 1.0).

---

### 2. `flux_scaling` — per-pulse, set in the scenario file

```python
Pulse(flux_scaling=0.5, ...)
```

A global multiplier on **both ion and atom particle fluxes** for the entire pulse duration.  
Applied after the time-shape function (`periodic_pulse_function`), so:

```
effective_flux(t) = base_flux_from_table × ion_scaling_factor × flux_scaling × shape(t)
```

**Typical use:** represent a plasma scenario operating at a fraction of the reference power level (e.g. FPO1 pulses at 25 %, 50 %, 75 % of full flux).

---

### 3. `heat_scaling` — per-pulse, set in the scenario file

```python
Pulse(heat_scaling=0.33, ...)
```

A global multiplier on **heat loads** for the entire pulse.  Applied identically to `flux_scaling` but acts on the heat-flux values used by the temperature model:

```
effective_heat(t) = base_heat_from_table × heat_scaling × shape(t)
```

Independent of `flux_scaling` — you can scale heat and particle flux by different amounts.

---

## Scaling in `steps` and `timing` modes

When `pulse_def='steps'` or `'timing'`, a per-step `fraction[]` array further modulates the value **on top of** the above scalings:

```
effective_value(t) = base × ion_scaling_factor × flux_scaling × fraction(t)
```

`fraction(t)` is linearly interpolated between consecutive `fraction` entries as a function of relative time within the pulse.

---

## Summary table

| Factor | Where defined | Applies to | Stacks with |
|---|---|---|---|
| `ion_scaling_factor` | `input_table.csv` | Ion flux only | `flux_scaling`, `fraction` |
| `atom_view_factor` | `input_table.csv` (optional) | Atom flux only | `flux_scaling`, `fraction` |
| `flux_scaling` | `Pulse(…)` in scenario | Ion + atom fluxes | `ion_scaling_factor`, `fraction` |
| `heat_scaling` | `Pulse(…)` in scenario | Heat load | `fraction` (for `steps`/`timing`) |
| `fraction(t)` | `steps`/`timing` pulse modes | All quantities | All above |

---

## Example: fully worked effective ion flux

For a `high_wetted` sub-bin with `f=0.98`, `S_parent=26 m²`, `S_bin=0.886 m²`, driven by an FP pulse with `flux_scaling=0.5` at the `steady_state` fraction:

```
base_ion_flux (from table)     = 1.2e20 particles/m²/s
ion_scaling_factor             = 0.98 × 26 / 0.886  ≈ 28.76
flux_scaling                   = 0.5
fraction (classic, steady_state) = 1.0

effective_ion_flux = 1.2e20 × 28.76 × 0.5 × 1.0  ≈ 1.73e21 particles/m²/s
```
