Welcome to the PFC-Tritium-Transport wiki!

This repository provides a workflow for estimating hydrogen and tritium retention in plasma-facing components (PFCs) of fusion devices. All geometric reactor data, particle and heat fluxes are handled by the PFC-Tritium-Transport (PFC-T-T) side of the workflow and stored in structured dataclasses — notably `bins`, `materials` and `pulses` — which together define the inputs for per-bin simulations.

Design and data flow

- Input handling (PFC-T-T): the full description of the reactor surface patches (bins), their geometry, material assignments and surface areas, together with time-dependent particle and heat fluxes and scenario pulse definitions, is prepared by the PFC-T-T workflow.
- Structured dataclasses: the pipeline stores this information in `bins`, `materials` and `pulses` dataclasses so it can be passed to simulation backends.
- Simulation backend (hisp/festim): this fork uses a modified version of `hisp` that accepts the `bins/materials/pulses` input and builds FESTIM models to run independent simulations for each bin. Each bin becomes a standalone FESTIM model with geometry, material parameters, boundary conditions and time-dependent source/flux expressions derived from the input dataclasses.

Input files

- Primary CSV inputs: the main CSV inputs live in the repository `input_files/` folder. The two primary files are `input_files/input_table.csv` (bin definitions and per-bin parameters) and `input_files/materials.csv` (material property definitions).
- Flux and measurement data: time-dependent flux tables and diagnostic data are stored under the `data/` directory (for example `data/RISP_data/`, `data/ROSP_data/`, `data/imas_data/`) and are referenced by scenario scripts and the CSV loader when building per-bin pulses and flux expressions.
- Examples and scenarios: example scenario scripts and example CSVs are provided under `examples/` and `scenarios/` to help users get started with typical configurations.

Why this architecture

The intention of separating data handling (PFC-T-T) from the simulation backend is to give users maximum flexibility when defining simulation conditions: the same input dataset can be used to run retention studies for different devices (different tokamaks or even stellarators) and with different hydrogen transport codes. To use a different transport solver, implement a small adapter module that consumes the `bins/materials/pulses` dataclasses and converts them to that solver's model definition (the current `hisp` adapter is an example of such a module).

Current implementation

- At present this repository provides the input handling and adapters for a modified `hisp` + FESTIM backend only. The hisp adapter builds per-bin FESTIM models and runs them independently, exporting per-bin results for aggregation.

Future improvements and known limitations

This version is intended to be stable and ready to run simulations, but several useful improvements remain:

- Restart capability: implement a restart mechanism so long simulations can be resumed from checkpoints.
- Sanity checks / validation: add an optional post-processing check that exports intermediate profiles and flags discontinuities, negative values, or other unphysical results before continuing batch runs.
- Physics model revisiting: some physics assumptions in the current implementation are being re-evaluated. For example, the implantation depth is currently treated as a constant — an approximation known to be inaccurate. We are studying how this assumption affects retention results and plan to introduce energy dependence in the models (e.g., mapping particle energy spectra to implantation depth or adding per-pulse energy parameters) to improve physical fidelity.


Contact & contribution

If you want to adapt the input-to-backend adapter for another hydrogen transport code, follow the structure used by the `hisp` adapter: consume `bins/materials/pulses` dataclasses and implement a small module that converts them into the target solver's model specification.

---
_Updated to clarify responsibilities between PFC-T-T (input handling) and the hisp/FESTIM backend, and to list immediate improvements._