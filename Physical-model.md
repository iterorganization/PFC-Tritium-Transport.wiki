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
