------------------------------------------------------------------------------------------
1.  OVERVIEW
------------------------------------------------------------------------------------------

  Each row in input_table.csv defines a 'subbin' — a subdivision of a
  geometric parent bin into different wetted-area modes:
    • high_wetted  (hw)  — surfaces with highest plasma exposure
    • low_wetted   (lw)  — surfaces with lower plasma exposure
    • wetted             — single wetted mode (no hw/lw split)
    • shadowed           — surfaces not directly exposed to plasma

  Multiple subbins share the SAME bin_number (= same parent bin) but
  differ in mode, surface area, and ion-flux-scaling fraction f.

  The heat load from Binned_Flux_Data.dat is indexed by bin_number
  (0-based, one row per parent bin). Every subbin of the same parent
  bin sees the same raw (heat_total, heat_ion) values, but each subbin
  receives a different effective heat flux because the ion-heat
  component is scaled by the subbin's ion_scaling_factor.

------------------------------------------------------------------------------------------
2.  EFFECTIVE HEAT FLUX  (FP steady state, heat_scaling = 1)
------------------------------------------------------------------------------------------

  From PlasmaDataHandling.get_heat() for pulse_type == 'FP':

      q_eff = (heat_total + q_photon) - heat_ion × (1 - ion_scaling_factor)

  where:
      q_photon               = 1.10e+05 W/m²  (constant photon heat radiation)
      heat_total, heat_ion    = values from Binned_Flux_Data.dat[bin_number]
      ion_scaling_factor      = f × S_parent / S_subbin

  Columns from Binned_Flux_Data.dat used:
      heat_total  — total heat flux to the bin surface (W/m²)
      heat_ion    — ion-only contribution to the heat flux (W/m²)

  The ion_scaling_factor:
      In input_table.csv each subbin row has:
          f             = 'f (ion flux scaling factor)'
          S_parent      = 'S. Area parent bin (m²)'
          S_subbin      = 'Surface area (m²)'

      ion_scaling_factor = f × S_parent / S_subbin

      This factor effectively represents how much of the parent bin's
      ion flux (and ion heat) is concentrated onto this subbin's area.
      For shadowed subbins, f = 0 so ion_scaling_factor = 0, meaning
      all ion heat is subtracted from the total → lower q_eff.
      For highly-wetted subbins, ion_scaling_factor >> 1, meaning the
      ion heat contribution is amplified → higher q_eff.

  After computing q_eff, the code multiplies by pulse.heat_scaling.
  Here heat_scaling = 1.0 (Full Power), so q_eff is used directly.

------------------------------------------------------------------------------------------
3.  TEMPERATURE MODELS BY MATERIAL
------------------------------------------------------------------------------------------

  3a. Tungsten (W) — slab model  (copper_thickness is not None)
  ────────────────────────────────────────────────────────────────
      Model: tungsten_slab_temperature(q, D_W, D_Cu, T_cool)

      IMPORTANT: the actual simulation code (new_mb_model.py) selects this
      model whenever copper_thickness is not None.  Since the CSV always
      provides a numeric Cu thickness (0 for divertor/FW bins without Cu),
      ALL W bins in practice use this slab model — including those with
      D_Cu = 0.

      Steady-state 1-D heat conduction through a multi-layer stack:
          [Plasma] → W slab (thickness D_W) → Cu slab (D_Cu) → Water (T_cool)

      Temperature drops:
          ΔT_interface = q / h_Cu_water       (h = 10000 W/m²·K)
          ΔT_Cu        = q · D_Cu / k_Cu      (k_Cu = 400 W/m·K)
          ΔT_W         = q · D_W  / k_W       (k_W  = 170 W/m·K)

      Temperatures:
          T_w_interface = T_cool + ΔT_interface + ΔT_Cu   (W/Cu boundary = rear)
          T_w_surface   = T_w_interface + ΔT_W             (plasma-facing surface)

      When D_Cu = 0 (divertor bins, some FW bins):
          ΔT_Cu = 0, but ΔT_interface = q / 10000 is still present.
          This interface term represents the coolant-to-wall heat transfer
          coefficient and adds significant temperature at high heat fluxes
          (e.g. +836 K at 8.36 MW/m²).

      Within the W layer the profile is linear:
          T(x) = T_surface + (T_rear - T_surface) / D_W × x
      where x = 0 is the plasma-facing surface and x = D_W is the rear.

      References:
          • T. Wauters (thermal model)

  3b. Tungsten (W) — Delaporte-Mathurin model  (copper_thickness is None)
  ───────────────────────────────────────────────────────────────────────────
      NOTE: This model is only used when copper_thickness is explicitly None.
      With the current CSV loader, this NEVER happens — all W bins have a
      numeric Cu thickness (0 or positive) and use the slab model above.

      T_surface = 1.1×10⁻⁴ × q + T_cool
          (from Delaporte-Mathurin et al., Sci Rep 10, 17798 (2020))

      T_rear = slope × q + T_cool
          slope = 2.279508e-05  K·m²/W
          (linear regression from Hodille et al., Nucl. Fusion 61 (2021) 126003,
           Table I — heat fluxes 1, 5, 10 MW/m² → T_rear 347, 436, 552 K)

      Linear profile T(x) same as 3a.

  3c. Stainless Steel (SS)
  ────────────────────────
      Model: linear scaling from a reference point at 0.35 MW/m²

      At q = 0.35 MW/m²:
          T_PFS  = 250 °C  (plasma-facing surface)
          T_rear = 175 °C  (backside)
      Base temperature = 70 °C (subtracted before scaling)

      T_plasmasurf = q / 3.5×10⁵ × (250 - 70) + T_cool
      T_rearsurf   = q / 3.5×10⁵ × (175 - 70) + T_cool

      Linear profile through thickness:
          T(x) = T_plasmasurf + (T_rearsurf - T_plasmasurf) / L × x

  3d. Boron (B)
  ──────────────
      Model: uniform temperature (homogeneous in the B layer)

      T_B = R_c × q + T_surface_W
          R_c = 5×10⁻⁴  m²·K/W  (thermal contact resistance, from JET-ILW JPN#98297)
          T_surface_W = 1.1×10⁻⁴ × q + T_cool  (W surface correlation)

      References:
          • Delaporte-Mathurin et al., Sci Rep 10, 17798 (2020)
          • Jae-Sun Park et al., Nucl. Fusion 63 (2023) 076027

------------------------------------------------------------------------------------------
4.  COOLANT TEMPERATURE
------------------------------------------------------------------------------------------

  Default coolant temperature T_cool = 343.0 K (70 °C) unless
  overridden by the 'Coolant Temp. (K)' column in input_table.csv.
  In DT1_60/input_table.csv this column is absent, so all bins use 343.0 K.

------------------------------------------------------------------------------------------
5.  HOW SUBBINS AFFECT TEMPERATURE
------------------------------------------------------------------------------------------

  Within one parent bin_number, subbins with different modes receive
  different temperatures because they have different ion_scaling_factors.

      Example: parent bin 0 (FW, W, thickness=6mm, Cu=2mm)

        Subbin     mode           f       S_parent  S_sub   ion_sf    q_eff
        ────────   ────────────   ─────   ────────  ─────   ──────   ──────
          1        high_wetted    0.9190      26.0  0.886  26.968   0.461940 MW/m²
          2        low_wetted     0.0808      26.0  0.100  21.029   0.461894 MW/m²
          3        shadowed       0.0000      26.0  25.100   0.000   0.461730 MW/m²

  The shadowed subbin has f=0 → ion_scaling_factor=0:
      q_eff = (heat_total + q_photon) - heat_ion × 1
            = radiative + neutral heat only (no ion heating)

  The high_wetted subbin has f ≈ 0.92, S_parent >> S_sub:
      ion_scaling_factor = 0.92 × 26 / 0.886 ≈ 27.0
      q_eff = (heat_total + q_photon) - heat_ion × (1 - 27.0)
            = heat_total + q_photon + 26 × heat_ion   (amplified!)

  This models the physical concentration of parallel ion heat flux
  onto the small highly-wetted area of the angled first-wall surface.

------------------------------------------------------------------------------------------
6.  DATA SOURCE: Binned_Flux_Data.dat
------------------------------------------------------------------------------------------

  Columns: Bin_Index, Flux_Ion, Flux_Atom, E_ion, E_atom,
           alpha_ion, alpha_atom, heat_total, heat_ion

  This file contains 62 rows (indices 0–61), one per parent bin.
  heat_total and heat_ion are in W/m².
  The file represents the reference FP (full-power DT) plasma state.

------------------------------------------------------------------------------------------
7.  PULSE HEAT SCALING
------------------------------------------------------------------------------------------

  In the scenario file (e.g. CV36ST_v1_2.py), each Pulse object has
  a heat_scaling parameter. The effective heat is multiplied by this:

      q_final = q_eff × pulse.heat_scaling

  For this calculation we use heat_scaling = 1.0 (full nominal power).
  Other pulses in the DT1_60 scenario use values like 0.17, 0.33, 0.67,
  etc., representing ramp-up phases at fractional power.

------------------------------------------------------------------------------------------
8.  TIME DEPENDENCE (periodic_pulse_function)
------------------------------------------------------------------------------------------

  During a pulse, the heat flux varies in time:
      • Ramp-up   : linear from 0 to q_eff over ramp_up seconds
      • Steady     : constant at q_eff for steady_state seconds
      • Ramp-down  : linear from q_eff back to 0 over ramp_down seconds
      • Waiting    : zero heat for waiting seconds

  This calculation reports the STEADY-STATE value (maximum temperature).

------------------------------------------------------------------------------------------
9.  MATHEMATICAL SUMMARY OF FORMULAS
------------------------------------------------------------------------------------------

  Given:
      q_raw       = heat_total[bin_number]     (from Binned_Flux_Data.dat)
      q_ion       = heat_ion[bin_number]        (from Binned_Flux_Data.dat)
      q_photon    = 1.10e+05 W/m²
      f           = ion flux fraction           (from input_table.csv)
      S_parent    = parent bin surface area     (from input_table.csv)
      S_sub       = subbin surface area         (from input_table.csv)
      T_cool      = coolant temperature         (default 343 K)
      D_W         = W thickness                 (from input_table.csv)
      D_Cu        = Cu thickness                (from input_table.csv)

  Step 1 — ion scaling factor:
      ion_sf = f × S_parent / S_sub

  Step 2 — effective heat flux:
      q = (q_raw + q_photon) - q_ion × (1 - ion_sf)

  Step 3 — temperature (depends on material + Cu layer):

      (a) W with Cu interlayer (D_Cu > 0):
          T_rear    = T_cool + q/10000 + q·D_Cu/400
          T_surface = T_rear + q·D_W/170

      (b) W without Cu (D_Cu = 0):
          T_surface = 1.1e-4 · q + T_cool
          T_rear    = 2.279508e-05 · q + T_cool

      (c) SS:
          T_surface = q / 3.5e5 × 180 + T_cool
          T_rear    = q / 3.5e5 × 105 + T_cool

      (d) B:
          T = 5e-4 · q + (1.1e-4 · q + T_cool)   [uniform]

------------------------------------------------------------------------------------------