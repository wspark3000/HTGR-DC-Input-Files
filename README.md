# HTGR-DC-Input-Files

This repository includes input files to reproduce the results in a paper, "Frequency-Dependent Dynamic Analysis of a Prismatic HTGR Power System for Data Center Applications". The preprint version of this paper can be found in here: https://engrxiv.org/preprint/view/8817

**ThermoPower_HTGR** is a modified version of [ThermoPower](https://github.com/casella/ThermoPower) by Politecnico di Milano. The study used OpenModelica v1.26.7. Load [ThermoPower_HTGR/package.mo](ThermoPower_HTGR/package.mo) before opening the study models. The added components and verification examples are in [customModel](ThermoPower_HTGR/customModel).

**OpenModelica**: OpenModelica input files.

**Pythons**: Python scripts to run OpenModelica simulations, reconstruct data center load signals, and generate figures. The required reference data center measurements can be found in here: https://data.nlr.gov/submissions/312.

**Results**: Pre-simulated OpenModelica results and DC loads.

**Cases**: _BasicProfile_: reference tuning case, _freq_amp_: sine sweep case, _BaseLoad_: facility-aggregated case, _FastLoad_: workload-resolved case, _Figure.mo_: these are only for graphical representation, _SignalPostProcess_.ipynb: this is for DC load analysis and reconstruction.

## Licenses and attribution

| Files | Terms |
| --- | --- |
| Original Modelica models in `OpenModelica/` and notebook code in `Pythons/` | [MIT License](LICENSE) |
| `ThermoPower_HTGR/`, including `customModel/` | [Modelica License 2](ThermoPower_HTGR/LICENSE). The HTGR-DC-Input-Files contributors added study-specific models and examples and renamed the package. Original copyright © 2002–2014 Politecnico di Milano. |
| Simulation results (`.mat` files under `Results/`) | [CC BY 4.0](Results/LICENSE). Credit the HTGR-DC-Input-Files contributors (2026), link to the [repository](https://github.com/wspark3000/HTGR-DC-Input-Files) and [license](https://creativecommons.org/licenses/by/4.0/), and indicate any changes. |
| `Results/DCdemand/` | Contains [NLR data](https://doi.org/10.7799/3025227) and reconstructed load profiles. See the [NLR notice](Results/DCdemand/NOTICE) for the source data terms. |

When using the NLR data, include the full notice with copies and credit DOE/NLR/ALLIANCE in resulting publications. The [dataset authors](https://data.nlr.gov/submissions/312) also request citation of [Vercellino et al. (2026)](https://doi.org/10.1016/j.adapen.2026.100320).

If you use these models or results in your research, please cite the [study preprint](https://engrxiv.org/preprint/view/8817).
