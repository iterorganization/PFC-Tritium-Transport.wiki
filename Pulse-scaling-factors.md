## What They Do

Scaling factors adjust the intensity of particle fluxes and heat loads during pulses without changing the pulse structure or timing.

---

## Basic Structure

```python
from scenario import Scenario, Pulse

scenario = Scenario(
    pulses=[
        Pulse(
            pulse_type="FP",
            nb_pulses=10,
            ramp_up=429,
            steady_state=650,
            ramp_down=455,
            waiting=3600,
            tritium_fraction=0.5,
            flux_scaling=1.0,          # Multiply particle flux by this factor
            heat_scaling=1.0,          # Multiply heat load by this factor
        ),
        Pulse(pulse_type="BAKE", nb_pulses=1, ramp_up=1, steady_state=604797,
              ramp_down=1, waiting=1, tritium_fraction=0.0),
    ]
)
```

---

## Scaling Factor Effects

| Factor | Effect | Use Case |
|--------|--------|----------|
| `1.0` | No change (baseline) | Use measured/calibrated data |
| `0.5` | Half the flux/heat | Test lower exposure |
| `2.0` | Double the flux/heat | Test higher exposure |
| `0.0` | No particles/heat (disabled) | Isolate thermal or particle effects |

---

## Example: Testing Different Exposure Levels

```python
from scenario import Scenario, Pulse

# Conservative (50% exposure)
scenario_conservative = Scenario(
    pulses=[
        Pulse(pulse_type="FP", nb_pulses=10, ramp_up=429, steady_state=650,
              ramp_down=455, waiting=3600, tritium_fraction=0.5,
              flux_scaling=0.5, heat_scaling=0.5),
        Pulse(pulse_type="BAKE", nb_pulses=1, ramp_up=1, steady_state=604797,
              ramp_down=1, waiting=1, tritium_fraction=0.0),
    ]
)

# Nominal (100% exposure)
scenario_nominal = Scenario(
    pulses=[
        Pulse(pulse_type="FP", nb_pulses=10, ramp_up=429, steady_state=650,
              ramp_down=455, waiting=3600, tritium_fraction=0.5,
              flux_scaling=1.0, heat_scaling=1.0),
        Pulse(pulse_type="BAKE", nb_pulses=1, ramp_up=1, steady_state=604797,
              ramp_down=1, waiting=1, tritium_fraction=0.0),
    ]
)

# Advanced: Different Scaling for Flux vs Heat
Pulse(
    pulse_type="FP",
    nb_pulses=10,
    ramp_up=429,
    steady_state=650,
    ramp_down=455,
    waiting=3600,
    tritium_fraction=0.5,
    flux_scaling=1.0,   # Use full particle flux
    heat_scaling=0.5,   # Use half heat load
)
```
---