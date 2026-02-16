
# PFC‑Tritium‑Transport / FESTIM2 Physical Framework

## Simulation Setup
- The tokamak is divided into 1D bins representing segments of the tokamak cross‑section.
- Particle fluxes and heat loads from SOLPS are mapped and averaged into these regions.

## Hydrogen Transport with FESTIM2
- H‑transport simulations are performed using FESTIM2.
- Two hydrogen isotopes are considered: deuterium (D) and tritium (T). These are treated equivalently to H and D—this is purely nomenclature.
- Transport, trapping, and reaction parameters are identical for both isotopes (FESTIM2 cannot define different coefficients for each species).

## Bulk Physics
The framework uses the McNabb–Foster formulation. Let \(c_m\) be the mobile concentration and \(c_{t,i}\) the trapped concentration for trap family \(i\), with diffusivity \(D(T)\), trap density \(n_i\), trapping rate \(k_i\), detrapping rate \(p_i\), and volumetric sources \(S_j\). The flux is Fickian.

**Mobile and trapped concentrations (evolution equations)**
\[
\begin{aligned}
\frac{\partial c_m}{\partial t} &= \nabla\!\cdot\!\big(D\,\nabla c_m\big)
\;-\; \sum_i \frac{\partial c_{t,i}}{\partial t}
\;+\; \sum_j S_j,\\[4pt]
\frac{\partial c_{t,i}}{\partial t} &= k_i\,c_m\,(n_i - c_{t,i}) \;-\; p_i\,c_{t,i},\\[4pt]
\mathbf{J} &= -\,D\,\nabla c_m.
\end{aligned}
\]

## Arrhenius‑Law Coefficients
Diffusion, trapping/de‑trapping, and recombination coefficients follow Arrhenius laws with activation energies \(E_\bullet\) and pre‑exponentials \(\bullet_0\):
\[
\begin{aligned}
D(T) &= D_0\,\exp\!\left(-\frac{E_D}{k_B T}\right),\\[2pt]
k_i(T) &= k_{i,0}\,\exp\!\left(-\frac{E_{k,i}}{k_B T}\right),\quad
p_i(T) = p_{i,0}\,\exp\!\left(-\frac{E_{p,i}}{k_B T}\right),\\[2pt]
K_r(T) &= K_{r,0}\,\exp\!\left(-\frac{E_{Kr}}{k_B T}\right),\quad
K_d(T) = K_{d,0}\,\exp\!\left(-\frac{E_{Kd}}{k_B T}\right).
\end{aligned}
\]

## Boundary Conditions (Affect Mobile Species Only)

### Plasma‑Facing Surface
**Plasma implantation approximation (analytical surface concentration).**  
We set the surface mobile concentration using an analytical approximation for plasma implantation. Let \(\varphi_{\mathrm{imp}}\) be the implantation flux, \(R_p\) the implantation range, and \(R_d(t)\) the diffusion depth. The steady‑state flux balance is
\[
\varphi_{\mathrm{imp}}=\varphi_{\mathrm{recomb}}+\varphi_{\mathrm{bulk}},\quad
\varphi_{\mathrm{bulk}} = D\cdot\frac{c_m}{R_d(t)-R_p}.
\]
When \(R_d\gg R_p\), \(\varphi_{\mathrm{bulk}}\to 0\) and the near‑surface relation becomes
\[
\varphi_{\mathrm{recomb}} = D\cdot\frac{c_m - c_0}{R_p} = \varphi_{\mathrm{imp}}
\;\;\Rightarrow\;\;
c_m = \frac{\varphi_{\mathrm{imp}}\,R_p}{D} + c_0.
\]
With second‑order recombination at the surface,
\[
\varphi_{\mathrm{recomb}} = K_r\,c_0^2 = \varphi_{\mathrm{imp}}
\;\;\Rightarrow\;\;
c_0 = \sqrt{\frac{\varphi_{\mathrm{imp}}}{K_r}},
\]
so that
\[
c_m \;=\; \frac{\varphi_{\mathrm{imp}}\,R_p}{D} \;+\; \sqrt{\frac{\varphi_{\mathrm{imp}}}{K_r}}.
\]
Including dissociation at pressure \(P\),
\[
c_m \;=\; \frac{\varphi_{\mathrm{imp}}\,R_p}{D} \;+\; \sqrt{\frac{\varphi_{\mathrm{imp}} + K_d P}{K_r}}.
\]
In the fast recombination limit (\(K_r \to \infty\)),
\[
c_m \;=\; \frac{\varphi_{\mathrm{imp}}\,R_p}{D}.
\]

**Surface recombination (Robin BC).**  
Volumetric sources of D and T (as mobile species) are defined in the material. A recombination flux at the surface is then applied based on the surface mobile concentration and material properties:
\[
\mathbf{J}\!\cdot\!\mathbf{n} \;=\; -D\,\nabla c_m\!\cdot\!\mathbf{n} \;=\; K_d P \;-\; K_r\,c_m^{\,n},
\quad n\in\{1,2\}.
\]

**Zero‑concentration boundary.**  
Fixing the mobile concentration to zero at the surface:
\[
c_m = 0 \quad \text{(surface)}.
\]
This overestimates the recombination flux to the vacuum vessel, but is a reasonable approximation for fast‑recombination materials such as W.

### Rear Surface
- **No‑flux:** \(\mathbf{J}\!\cdot\!\mathbf{n} = 0\) (conservative for retention).
- **Zero concentration:** \(c_m = 0\) (conservative for permeation).

## Additional Notes
- **Soret effect:** NOT IMPLEMENTED (not available in FESTIM2 yet).
- **Material properties:** Material diffusion, surface, and trap properties are defined by the user in `materials.csv`, located in the `input_files` folder.

## Pulse and Thermal Conditions
- **FP pulse (Q=10):** Particle fluxes and heat loads are extracted from SOLPS simulations.
- These heat loads are used to calculate maximum surface temperatures (plasma side and rear side) based on material thickness, thermal properties, thickness of the copper interface before cooling water, and the coolant temperature. The specific equations can be found here: *(insert reference/equations location)*.
- A **linear temperature profile** is assumed within the material slab.
- **Linear ramp‑up** of both particle fluxes and temperature is considered. They increase simultaneously from zero‑power steady‑state values to full‑power steady‑state within the same time interval.
- In the pulse definitions, **flux and heat scaling factors** can be specified. These are multipliers applied to the particle fluxes and heat loads read from the SOLPS output file. This allows different pulse types (e.g., varying plasma current and density, heating power, fusion power) to be represented using a single SOLPS dataset.
