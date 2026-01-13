# Scenario and Pulse Reference Guide

## Overview

A **Scenario** defines the time-varying operational conditions of the reactor, consisting of a sequence of **Pulses**. Each pulse represents a distinct operational phase (e.g., full-power plasma, maintenance, thermal cycles) with specific timings, heating/cooling profiles, and hydrogen isotope composition.

Scenarios are defined as Python modules in the `scenarios/` folder. Each scenario file creates a `Scenario` object containing a list of `Pulse` objects and exports it as `scenario`.

---

## Core Classes

### `Pulse` Class

```python
class Pulse:
    pulse_type: str           # Type identifier (FP, ICWC, RISP, GDC, BAKE, etc.)
    nb_pulses: int            # Number of times this pulse repeats
    ramp_up: float            # Duration of ramp-up phase (seconds)
    steady_state: float       # Duration of flat/steady state (seconds)
    ramp_down: float          # Duration of ramp-down phase (seconds)
    waiting: float            # Duration of waiting/off phase (seconds)
    tritium_fraction: float   # Isotope fraction T/(D+T) in the incident flux (0-1)
```

**Purpose**: Represents a single type of operational pulse with defined phases and isotope composition.

**Parameters**:

| Parameter | Type | Units | Range | Example | Description |
|-----------|------|-------|-------|---------|-------------|
| **pulse_type** | str | — | varies | "FP", "ICWC", "RISP", "GDC", "BAKE" | Pulse identifier used to look up flux data. Not validated; must match a key in plasma data tables. "BAKE" has special handling (zero flux, constant temperature profile) |
| **nb_pulses** | int | count | ≥1 | 1, 5, 10 | Number of times this pulse repeats sequentially in the scenario. Used to compute total scenario duration and pulse boundaries |
| **ramp_up** | float | seconds | ≥0 | 10, 429 | Ramp-up phase duration. For "BAKE", temperature ramps up linearly. For other types, flux gradually increases using a step function |
| **steady_state** | float | seconds | ≥0 | 250, 650 | Steady-state/flat-top phase duration. Flux and temperature are constant during this period |
| **ramp_down** | float | seconds | ≥0 | 10, 455 | Ramp-down phase duration. For "BAKE", temperature ramps down. For others, flux decreases to zero |
| **waiting** | float | seconds | ≥0 | 0, 1530, 75330 | Waiting/off phase duration (no particle flux, low/constant temperature). Important for trap recovery and inventory changes |
| **tritium_fraction** | float | fraction | 0.0–1.0 | 0.0, 0.5, 1.0 | Tritium (T) fraction in the incident hydrogen flux: T_flux = tritium_fraction × total_flux; D_flux = (1 - tritium_fraction) × total_flux |

**Computed Properties**:

| Property | Type | Returns | Formula | Purpose |
|----------|------|---------|---------|---------|
| **total_duration** | property | float | ramp_up + steady_state + ramp_down + waiting | Total time for one occurrence of this pulse (s) |
| **duration_no_waiting** | property | float | total_duration − waiting | Active operating time (when flux/heating is non-zero) |

**Special Behavior**:

- **BAKE pulse**: If all time phases (ramp_up, steady_state, ramp_down, waiting) are zero, hardcoded defaults are applied with a warning:
  - ramp_up = 10 s
  - steady_state = 250 s
  - ramp_down = 10 s
  - waiting = 1530 s

- **RISP pulse**: Similar fallback if all zeros. Typical values: ramp_up=10, steady_state=250, ramp_down=10, waiting=1530

---

### `Scenario` Class

```python
class Scenario:
    _pulses: List[Pulse]  # Internal list of pulses
```

**Purpose**: Container for a sequence of pulses defining a complete operational scenario. Provides utility methods for time-pulse mapping, duration calculation, and I/O.

**Constructor**:

```python
scenario = Scenario(pulses=[pulse1, pulse2, pulse3])
```

**Key Methods**:

#### `get_pulse(t: float) -> Pulse`

Returns the pulse object active at simulation time `t` (seconds).

```python
pulse = scenario.get_pulse(1000.0)  # Get pulse at t=1000s
```

**Algorithm**:
1. Iterate through pulses sequentially
2. For each pulse, compute total phase duration: `phase_duration = pulse.nb_pulses × pulse.total_duration`
3. If `current_time ≤ t < current_time + phase_duration`, return that pulse
4. If `t` exceeds scenario duration, issue warning and return last pulse

**Usage**: Used by temperature functions and flux functions to determine which operational phase the solver is in.

#### `get_row(t: float) -> int`

Returns the index (0-based) of the pulse at time `t`.

```python
pulse_index = scenario.get_row(500.0)
```

**Returns**: Pulse index (same as `get_pulse(t)` but returns index instead of object)

#### `get_time_start_current_pulse(t: float) -> float`

Returns the absolute time (seconds) when the current pulse started.

```python
pulse_start = scenario.get_time_start_current_pulse(1500.0)
```

**Example**: If FP pulse (1534 s total) runs from t=0 to t=1534, then:
- `get_time_start_current_pulse(1200.0)` returns 0
- `get_time_start_current_pulse(1600.0)` returns 1534 (assuming next pulse starts there)

**Usage**: Used to compute relative time within a pulse: `t_rel = t - scenario.get_time_start_current_pulse(t)`

#### `get_pulse_type(t: float) -> str`

Returns the pulse type string at time `t`.

```python
pulse_type = scenario.get_pulse_type(750.0)  # Returns e.g., "FP"
```

#### `get_maximum_time() -> float`

Returns the total scenario duration (seconds).

```python
max_time = scenario.get_maximum_time()  # e.g., 172,800 s for 2-day scenario
```

**Computation**: `sum([pulse.nb_pulses × pulse.total_duration for pulse in pulses])`

#### `to_txt_file(filename: str)`

Exports scenario to a CSV file.

```python
scenario.to_txt_file("my_scenario.csv")
```

**Format**: CSV with columns: `pulse_type, nb_pulses, ramp_up, steady_state, ramp_down, waiting, tritium_fraction`

#### `from_txt_file(filename: str, old_format=False) -> Scenario` (static)

Loads scenario from a CSV file.

```python
scenario = Scenario.from_txt_file("my_scenario.csv")
```

**Formats**:
- **New format** (default): CSV with header row and columns as above
- **Old format** (`old_format=True`): Space-separated values, one pulse per line (no tritium_fraction)

---

## Scenario Definition (Python Module Format)

Scenarios are defined as **Python modules** in the `scenarios/` folder. Each module creates `Pulse` objects and combines them into a `Scenario`.

### Example: `scenarios/test_adri_csv.py`

```python
from scenario import Scenario, Pulse

# Define individual pulses
fp = Pulse(
    pulse_type="FP",
    nb_pulses=1,           # 1 FP cycle
    ramp_up=429,           # 429 s to reach flat-top
    steady_state=650,      # 650 s of flat-top
    ramp_down=455,         # 455 s to ramp down
    waiting=0,             # No waiting after
    tritium_fraction=0.5,  # 50% T, 50% D
)

icwc = Pulse(
    pulse_type="ICWC",
    nb_pulses=1,
    ramp_up=10,
    steady_state=280,
    ramp_down=10,
    waiting=100,
    tritium_fraction=0.0,  # No tritium during auxiliary heating
)

risp5 = Pulse(
    pulse_type="RISP",
    nb_pulses=5,           # 5 RISP pulses in sequence
    ramp_up=10,
    steady_state=250,
    ramp_down=10,
    waiting=1530,          # Long wait between RISPs
    tritium_fraction=0.0,
)

bake = Pulse(
    pulse_type="BAKE",
    nb_pulses=1,
    ramp_up=1000,          # Slow heating for thermal cycle
    steady_state=3000,     # Hold at temperature
    ramp_down=1000,        # Slow cooling
    waiting=11,            # Minimal wait
    tritium_fraction=0.0,
)

# Combine into scenario
scenario = Scenario(pulses=[fp, icwc, risp5, bake])
```

**Pattern**:
1. Import `Scenario` and `Pulse` from `scenario` module
2. Create individual `Pulse` objects with appropriate parameters
3. Combine into `Scenario(pulses=[...])` and assign to variable `scenario`
4. Runners use `importlib` to dynamically load and extract the `scenario` object

---

## Loading Scenarios at Runtime

Scenarios are loaded dynamically using `load_scenario_variable()` from `run_bin_functions.py`:

```python
def load_scenario_variable(scenario_folder, scenario_name, variable_name="scenario"):
    """Load a Scenario object from a Python module."""
    script_path = f"{scenario_folder}/{scenario_name}.py"
    spec = importlib.util.spec_from_file_location(scenario_name, script_path)
    module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(module)
    return getattr(module, variable_name)
```

**Usage in Runners**:

```bash
python run_new_csv_bin.py scenarios test_adri_csv 1
#                        ^folder  ^scenario_name  ^bin_id
```

This loads `scenarios/test_adri_csv.py` and extracts the `scenario` object.

---

## Usage in Model and Flux Calculation

### 1. Time-Based Pulse Lookup

In `make_temperature_function()` and `make_particle_flux_function()`:

```python
def temperature_function(x, t):
    pulse = scenario.get_pulse(t)
    t_rel = t - scenario.get_time_start_current_pulse(t)
    relative_time = t_rel % pulse.total_duration  # Time within current pulse occurrence
    
    if pulse.pulse_type == "BAKE":
        # Special temperature handling for baking
        T_value = periodic_pulse_function(relative_time, pulse=pulse, value=483, value_off=343)
    else:
        # Lookup heat flux from plasma data
        heat_flux = plasma_data_handling.get_heat(pulse, bin, relative_time)
        T_value = calculate_temperature_W(...)  # Material-specific temperature calculation
    
    return T_value
```

### 2. Tritium Fraction Splitting

In `make_particle_flux_function()`:

```python
def particle_flux_function(t):
    pulse = scenario.get_pulse(t)
    incident_flux = plasma_data_handling.get_particle_flux(pulse, bin, ...)
    
    if tritium:
        # Return tritium component
        value = incident_flux * pulse.tritium_fraction
    else:
        # Return deuterium component
        value = incident_flux * (1 - pulse.tritium_fraction)
    
    return value
```

**Impact**: The tritium fraction determines the D/T ratio in mobile species and influences mobile concentrations, trapping behavior, and surface reactions.

### 3. Flux Phase Function

In `plasma_data_handling.get_particle_flux()`:

```python
return periodic_pulse_function(
    t_rel,
    pulse=pulse,
    value=flux_value,        # Steady-state flux
    value_off=0.0,           # Zero flux during waiting
)
```

The `periodic_pulse_function()` applies a step function that:
- Ramps from 0 to `value` during ramp_up
- Holds at `value` during steady_state
- Ramps from `value` to 0 during ramp_down
- Stays at 0 during waiting

---

## Pulse Type Handling

### Standard Pulse Types

| Type | Flux | Heat | Data Source | tritium_fraction Typical | Usage |
|------|------|------|-------------|-------------------------|-------|
| **FP** | Plasma-dependent | Yes | FP data table | 0.0–0.5 | Main operational phase (full-power) |
| **ICWC** | Low (auxiliary) | Yes | FP or ICWC data | 0.0 | Sustained low power or ramp-up |
| **RISP** | Time-varying (stored) | Yes | RISP CSV files | 0.0 | Repeating transient pulses (maintenance, testing) |
| **GDC** | Very low | Low | GDC data | 0.0 | Glow discharge cleaning |
| **BAKE** | Zero (special) | Yes (ramped) | N/A (hardcoded T ramp) | 0.0 | Thermal conditioning cycle |

### FP (Full-Power)

- **Flux**: Constant during steady state, ramped during ramp_up/ramp_down
- **Data Source**: Single flux value per bin from FP data table
- **Temperature**: Calculated from heat flux + coolant temperature
- **Typical Duration**: 429 s ramp-up + 650 s steady + 455 s ramp-down

### ICWC (Ion Cyclotron Wall Conditioning)

- **Flux**: Similar to FP but typically lower
- **Purpose**: Auxiliary heating or wall cleaning
- **Isotopes**: Usually deuterium-only (tritium_fraction=0)

### RISP (Repetitive Ion Cyclotron Shock Pulses)

- **Flux**: Time-varying, read from RISP CSV files based on t_rel
- **Data Source**: `data/RISP_data/time*.dat` files (indexed by time slot)
- **Used for**: Transient plasma events, testing plasma control scenarios
- **Repeats**: Typically 5–10 pulses per scenario phase

### GDC (Glow Discharge Cleaning)

- **Flux**: Very low (maintenance/cleaning only)
- **Purpose**: Remove surface contaminants
- **Temperature**: Low; no significant implantation expected

### BAKE (Thermal Bake-out Cycle)

- **Flux**: **Zero** (no particle input)
- **Temperature**: Constant ramp-up/down to condition material thermally
- **Purpose**: Outgassing, defect annealing, recovery of trap sites
- **Special Handling**: If ramp_up/steady_state/ramp_down/waiting are all 0, hardcoded defaults applied

---

## Data Flow: Scenario → Fluxes → Model

```
scenarios/test_adri_csv.py (or other)
           ↓
    Scenario object with [Pulse1, Pulse2, ...]
           ↓
  At runtime: t (simulation time)
           ↓
  scenario.get_pulse(t) → Pulse
           ↓
  Parallel lookups:
     ├─ scenario.get_time_start_current_pulse(t) → t_pulse_start
     ├─ t_rel = t - t_pulse_start
     ├─ t_within_pulse = t_rel % pulse.total_duration
     │
     ├─ Temperature function:
     │   ├─ If BAKE: use ramped temperature profile
     │   └─ Else: lookup heat flux from plasma data table
     │
     ├─ Particle flux function (D):
     │   ├─ Lookup base flux for pulse.pulse_type
     │   ├─ Scale by (1 - pulse.tritium_fraction)
     │   └─ Apply phase ramp (ramp_up, steady_state, ramp_down, waiting)
     │
     └─ Particle flux function (T):
         ├─ Same base flux lookup
         ├─ Scale by pulse.tritium_fraction
         └─ Apply phase ramp
           ↓
  FESTIM solver uses these fluxes/temperature at each time step
```

---

## Time Mapping Examples

### Example Scenario

```
FP: nb_pulses=1, total_duration=1534 s
ICWC: nb_pulses=1, total_duration=400 s
RISP: nb_pulses=2, total_duration=1800 s per occurrence = 3600 s total
```

**Scenario Timeline**:
- t ∈ [0, 1534): FP
- t ∈ [1534, 1934): ICWC
- t ∈ [1934, 5534): RISP (2 cycles)
- t ≥ 5534: Out of bounds (warning)

**Queries**:
- `scenario.get_pulse(750)` → FP (750 < 1534)
- `scenario.get_pulse(1700)` → ICWC (1534 ≤ 1700 < 1934)
- `scenario.get_pulse(3500)` → RISP (1934 ≤ 3500 < 5534)
- `scenario.get_time_start_current_pulse(3500)` → 1934
- `scenario.get_maximum_time()` → 5534

---

## Special Parameters and Edge Cases

### Waiting Phase

The `waiting` parameter is crucial for:
- **Defect trapping**: Trapped hydrogen can be released during long waits at low temperature
- **Inventory recovery**: Outgassing from deep traps occurs over hours/days
- **Cycle efficiency**: Long waiting periods allow material state to stabilize

**Example**: 
- RISP pulse: waiting=1530 s (25.5 minutes) between pulses allows trap recovery
- Extended GDC: waiting=75330 s (~21 hours) for outgassing

### Zero-Duration Phases

It's valid to set any phase to 0:
```python
Pulse(..., ramp_up=0, steady_state=100, ramp_down=0, waiting=0)
```

This creates an instantaneous step to steady flux, then step down — physically unrealistic but useful for numerical testing.

### Very Large Waiting Times

Long waiting periods (e.g., 1-day GDC with waiting=86400 s) are common and handled correctly by:
- Solver using adaptive time stepping (respects FP max. stepsize during steady, larger steps during waiting)
- Material relaxation captured via trap release kinetics

---

## Best Practices

1. **Isotope Composition**:
   - FP and main operations: tritium_fraction=0.5 (50/50 D/T mix typical for ITER)
   - Maintenance/test pulses (RISP, GDC, ICWC): tritium_fraction=0 (deuterium only)
   - Baking: tritium_fraction=0 (no particles)

2. **Phase Durations**:
   - **ramp_up/ramp_down**: Typically 10–500 s (plasma ramp times)
   - **steady_state**: 100–1000 s for testing, up to 10,000 s for long pulses
   - **waiting**: 0 for consecutive pulses, 100–100,000 s for separated phases

3. **Pulse Sequences**:
   - Order matters: pulses are processed sequentially
   - Realistic scenarios often have: FP (main) → ICWC (auxiliary) → RISP (maintenance) → BAKE (recovery)
   - Keep total scenario duration under ~1 million seconds for reasonable solver runtime

4. **Data Consistency**:
   - Ensure all `pulse.pulse_type` values have corresponding entries in plasma data tables
   - "BAKE" is special-cased; unknown types default to plasma data lookup

5. **Tritium Fraction**:
   - Must be 0–1 (validated at runtime in flux functions)
   - Use 0.0 for deuterium-only phases
   - Use 0.5 for typical ITER 50/50 D/T operations

---

## Common Issues and Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "Pulse type not found in data tables" | Unknown `pulse_type` string | Check spelling; ensure FP/ICWC/RISP data tables are loaded |
| "Zero flux throughout scenario" | All pulses have `pulse_type` not in data | Add data for that type or change pulse_type to a known value |
| "Time t out of bounds" warning | Solver attempts to access t > scenario.get_maximum_time() | Extend scenario with additional pulses or increase pulse durations |
| Inventory doesn't change during BAKE | `tritium_fraction=0` (correct) but expecting hydrogen implantation | BAKE has zero flux by design; outgassing/annealing is via temperature, not implantation |
| Traps filling during RISP but emptying quickly | Long `waiting` phase allows release | Expected; adjust E_p (trap binding) to control release rate |
| D and T inventories identical | `tritium_fraction` not being used correctly | Check that flux functions multiply by (1-tf) for D and tf for T |

---

## Related Files and Integration

- **`scenario.py`**: Defines `Scenario` and `Pulse` classes (PFC-TT root)
- **`scenarios/`**: Folder containing all scenario definition modules
- **`scenarios/test_adri_csv.py`**: Example scenario used in tests
- **`run_on_cluster/run_bin_functions.py`**: `load_scenario_variable()` for dynamic loading
- **`run_on_cluster/run_new_csv_bin.py`**: Main runner that loads and executes scenario
- **`hisp/src/hisp/festim_models/new_mb_model.py`**: Uses scenario in `make_temperature_function()` and `make_particle_flux_function()`
- **`hisp/src/hisp/plasma_data_handling/main.py`**: `PlasmaDataHandling.get_particle_flux()` uses pulse type and tritium fraction
- **`docs/CSV_BIN_REFERENCE.md`**: Companion document for bin structure
- **`docs/MATERIALS_REFERENCE.md`**: Companion document for material properties