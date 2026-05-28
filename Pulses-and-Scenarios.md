Defined in [`scenario.py`](../scenario.py).

---

## `Pulse` class

A `Pulse` represents one repeatable block of plasma (or non-plasma) activity.

### Constructor parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `pulse_type` | str | — | Operation type (see [Pulse types](#pulse-types) below) |
| `nb_pulses` | int | — | How many back-to-back repetitions of this pulse block |
| `pulse_def` | str | `'classic'` | Shape definition mode: `'classic'`, `'steps'`, or `'timing'` |
| `tritium_fraction` | float | `0.5` | T/(T+D) atomic ratio at the source |
| `heat_scaling` | float | `1.0` | Global multiplier on heat loads for this pulse |
| `flux_scaling` | float | `1.0` | Global multiplier on all particle fluxes for this pulse |

### Pulse definition modes

#### `classic` (default)

Simple trapezoidal shape.

| Parameter | Description |
|---|---|
| `ramp_up` | Linear rise duration (s) |
| `steady_state` | Flat-top duration (s) |
| `ramp_down` | Linear fall duration (s) |
| `waiting` | Inter-pulse idle duration (s) |

```
value ─────────────────────╮     ╭──────╮
       /                    \   /        \
0 ───╯                      ╰─╯          ╰── (waiting)
     |──────|──────────────|──────|──────────|
     ramp_up  steady_state ramp_down  waiting
```

`total_duration = ramp_up + steady_state + ramp_down + waiting`

```python
fp = Pulse(
    pulse_type="FP",
    nb_pulses=5,
    ramp_up=429,
    steady_state=650,
    ramp_down=455,
    waiting=3600,
    tritium_fraction=0.5,
)
```

#### `steps`

Multi-level pulse with arbitrary plateau steps.

| Parameter | Type | Constraint | Description |
|---|---|---|---|
| `transition` | list[float] | len = N+1 | Ramp durations: `[ru, inter-step ramps…, rd]` |
| `steady_STATE` | list[float] | len = N | Duration of each plateau |
| `fraction` | list[float] | len = N | Fraction of peak value at each plateau (0–1) |
| `waiting` | float | — | Inter-pulse idle time (s) |

```python
cplx = Pulse(
    pulse_type="FP",
    nb_pulses=1,
    pulse_def='steps',
    transition=[200, 229, 455],   # ru=200s, inter-step=229s, rd=455s
    steady_STATE=[200, 400],       # step1=200s @ 50%, step2=400s @ 100%
    fraction=[0.5, 1.0],
    waiting=3600,
    tritium_fraction=0.5,
)
```

#### `timing`

Fully general piecewise-linear waveform specified by absolute time points.

| Parameter | Type | Constraint | Description |
|---|---|---|---|
| `timing` | list[float] | len ≥ 3, sorted | Absolute time points within one period (s) |
| `fraction` | list[float] | len = len(timing) | Fraction of peak value at each time point |

```python
cplx_t = Pulse(
    pulse_type="FP",
    nb_pulses=1,
    pulse_def='timing',
    timing=[0, 200, 400, 629, 1029, 1484, 5084],
    fraction=[0.0, 0.5, 0.5, 1.0, 1.0, 0.0, 0.0],
    tritium_fraction=0.5,
)
```

---

## Pulse types

| `pulse_type` | Plasma regime | Data source | Notes |
|---|---|---|---|
| `"FP"` | Full-Power DT plasma | `Binned_Flux_Data.dat` (or similar) | Ion + atom fluxes, heat_ion, heat_total |
| `"FP_D"` | Full-Power D-only plasma | `Binned_Flux_Data_just_D_pulse.dat` | Use with `tritium_fraction=0.0` |
| `"ICWC"` | Ion Cyclotron Wall Conditioning | `ICWC_data.dat` | — |
| `"GDC"` | Glow Discharge Conditioning | `GDC_data.dat` | — |
| `"RISP"` | Ramp-up / Reversed Ion Strike-Point | `RISP_data/` directory | Time-resolved per-bin; interpolated against RISP time tables |
| `"ROSP"` | Outer Strike-Point equivalent | `ROSP_data/` directory | — |
| `"BAKE"` | Baking — zero flux | (none) | Temperature follows pulse profile; requires `Scenario(baking_temp=…)` |
| `"Bake+GDC"` | Baking + GDC sub-pulse | `GDC_data.dat` | Temperature from bake profile, flux from GDC; requires extra timing parameters |

### `Bake+GDC` extra parameters

| Parameter | Description |
|---|---|
| `gdc_ramp_up` | GDC sub-pulse ramp-up duration (s) |
| `gdc_steady_state` | GDC sub-pulse flat-top duration (s) |
| `gdc_ramp_down` | GDC sub-pulse ramp-down duration (s) |

**Constraint:** `gdc_ramp_up + gdc_steady_state + gdc_ramp_down ≤ ramp_up + steady_state + ramp_down`

---

## `Scenario` class

A `Scenario` is an ordered list of `Pulse` objects.

```python
scenario = Scenario(
    pulses=[pulse_a, pulse_b, pulse_c],
    baking_temp=493.15,   # K — required if any pulse is BAKE or Bake+GDC
)
```

| Parameter | Type | Description |
|---|---|---|
| `pulses` | list[Pulse] | Ordered pulse sequence |
| `baking_temp` | float or None | Wall temperature during baking (K). **Must be set** if any pulse has `pulse_type="BAKE"` or `"Bake+GDC"`. |

### Key methods

| Method | Returns | Description |
|---|---|---|
| `get_pulse(t)` | `Pulse` | Pulse object active at absolute time `t` |
| `get_pulse_type(t)` | str | Pulse type string at time `t` |
| `get_maximum_time()` | float | Total simulation duration (s) = Σ `nb_pulses × total_duration` |
| `get_time_start_current_pulse(t)` | float | Start time of the current pulse block |
| `to_txt_file(filename)` | — | Export scenario as CSV |
| `Scenario.from_txt_file(filename)` | `Scenario` | Load scenario from CSV |

---

## Composing a scenario — worked example

```python
from scenario import Scenario, Pulse
import pandas as pd
from plasma_data_handling import PlasmaDataHandling

# --- Plasma data ---
plasma_data_handling = PlasmaDataHandling(
    pulse_type_to_data={
        "FP":   pd.read_csv("data/Binned_Flux_Example.dat"),
        "GDC":  pd.read_csv("data/GDC_data.dat"),
    },
    path_to_RISP_data="data/RISP_data",
)

# --- Pulses ---
fp1 = Pulse(pulse_type="FP",   nb_pulses=10,
            ramp_up=429, steady_state=650, ramp_down=455, waiting=3600,
            tritium_fraction=0.5, heat_scaling=0.5, flux_scaling=0.5)

gdc = Pulse(pulse_type="GDC",  nb_pulses=1,
            ramp_up=1, steady_state=172798, ramp_down=1, waiting=172800,
            tritium_fraction=0.0)

bake = Pulse(pulse_type="BAKE", nb_pulses=1,
             ramp_up=151200, steady_state=345600, ramp_down=108000, waiting=11,
             tritium_fraction=0.0)

# --- Scenario ---
scenario = Scenario(pulses=[fp1, gdc, bake], baking_temp=493.15)
```

The `plasma_data_handling` variable **must** also be defined at module level in the scenario file so the runner can import it automatically.

```python
# bottom of <scenario>.py
scenario.plasma_data_handling = plasma_data_handling  # attach for convenience
# (the runner also imports 'plasma_data_handling' directly as a module variable)
```
