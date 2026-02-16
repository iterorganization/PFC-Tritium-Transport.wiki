
## Simulation Setup
- The tokamak is divided into 1D bins representing segments of the tokamak cross‑section.
- Particle fluxes and heat loads from SOLPS are mapped and averaged into these regions.

## Hydrogen Transport with FESTIM2
- H‑transport simulations are performed using FESTIM2.
- Two hydrogen isotopes are considered: deuterium (D) and tritium (T). These are treated equivalently to H and D—this is purely nomenclature.
- Transport, trapping, and reaction parameters are identical for both isotopes (FESTIM2 cannot define different coefficients for each species).

## Bulk Physics
- The framework uses the McNabb and Foster equations.
- **Mobile and trapped concentrations evolution:** *(insert equation image or LaTeX here)*

## Arrhenius‑Law Coefficients
- Diffusion, trapping/de‑trapping, and recombination coefficients follow the Arrhenius law.
- *(insert Arrhenius equation image or LaTeX here)*

## Boundary Conditions (Affect Mobile Species Only)

### Plasma‑Facing Surface
- **Plasma implantation approximation:** The surface mobile concentration is fixed according to the analytical approximation of the maximum mobile concentration for plasma implantation.  
  *(insert equation image or LaTeX here)*
- **Surface recombination:** Volumetric sources of D and T (as mobile species) are defined within the material. A recombination flux at the surface is then simulated based on the mobile concentrations at the surface and material properties.  
  *(insert equation image or LaTeX here)*
- **Zero concentration:** The mobile concentration is fixed to zero at the surface. This overestimates the recombination flux to the vacuum vessel, but for fast‑recombination materials such as W, it is a reasonable approximation.

### Rear Surface
- **No‑flux** (conservative for retention).
- **Zero concentration** (conservative for permeation).

## Additional Notes
- **Soret effect:** Not implemented (not available in FESTIM2 yet).
- **Material properties:** Material diffusion, surface, and trap properties are defined by the user in `materials.csv`, located in the `input_files` folder.

## Pulse and Thermal Conditions
- **FP pulse (Q=10):** Particle fluxes and heat loads are extracted from SOLPS simulations.
- These heat loads are used to calculate maximum surface temperatures (plasma side and rear side) based on material thickness, thermal properties, thickness of the copper interface before cooling water, and the coolant temperature. The specific equations can be found here: *(insert reference/equations location)*.
- A **linear temperature profile** is assumed within the material slab.
- **Linear ramp‑up** of both particle fluxes and temperature is considered. They increase simultaneously from zero‑power steady‑state values to full‑power steady‑state within the same time interval.
- In the pulse definitions, **flux and heat scaling factors** can be specified. These are multipliers applied to the particle fluxes and heat loads read from the SOLPS output file. This allows different pulse types (e.g., varying plasma current and density, heating power, fusion power) to be represented using a single SOLPS dataset.
``