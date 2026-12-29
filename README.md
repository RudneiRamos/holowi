# holowi: code and data for "Holographic warm inflation: an explicit model and its confrontation with the CMB"

R. O. Ramos, Universidade do Estado do Rio de Janeiro (UERJ), rudnei@uerj.br

This package has the code (**holowi** 0.3.0, MIT licence) and the data needed to reproduce every figure and table of
the paper:

- paper: R. O. Ramos, *Holographic warm inflation: an explicit model and its confrontation with the CMB*,
  [arXiv:2612.33964](https://arxiv.org/abs/2612.33964) [hep-th] (revised version)
- this package: version 2.0.0. Version 1.0.0, doi:10.5281/zenodo.25428139, belongs to the first version of the paper;
  the Zenodo page of either version lists all of them.

**If you use this code or data, in whole or in part, please cite the paper, arXiv:2612.33964, together with this
package** (BibTeX entries in "How to cite" below).

The model is an explicit realization of the Sundrum–Xu proposal (arXiv:2612.08191). The holographic sector is the GHPT
truncation of type IIB supergravity, with Δ_O = 3 and r_J = √6, and gravity is RS2 with k = F. The inflaton is an
R-axion with a Kaloper–Sorbo monodromy potential, V = (m²φ_c²/p)[(1 + φ²/φ_c²)^{p/2} − 1].

The dissipation coefficient is Υ ≃ πλ|φ̇|, with λ = |S_O|²/F³. With the UV brane at the finite position 1/k it is multiplied
by f_b(ν), ν = |φ̇|/(kF), and the same response of the bath gives the kinetic function P(X) = (X/2)[1 + λF h(ν)] of the
inflaton.

## What changed since version 1.0.0

- **Kinetic function of the inflaton.** The real part of the holographic response, P(X), is included in the background and
  perturbation equations, through Z_s and Z_t (paper secs. 3.5 and 3.6, app. A.2 and B).
- **Finite position of the UV brane.** The friction has the factor f_b(ν) (paper sec. 3.4). Both effects are switched on by
  default; `brane = 0` in the engine namelist gives back the equations of version 1.0.0.
- **Condition (C8)**, μ_0 < k at the pivot, is added to the consistency conditions.
- **New benchmarks B1–B3**, with sub-Planckian field excursion, new scans for p = 2, 1, 2/3 and 3, all with N_* from the CMB
  condition, and a scan in k/F.
- **Sign of φ̇.** The dissipation coefficient is Υ ≃ πλ|φ̇|. The new input `start_side` chooses the side of the potential from
  which the inflaton starts, and the potential does not need to be even (see "Sign conventions" below).
- **Value of N_c.** The new input `nc_over_rs2` multiplies the RS2 value N_c = 2√2 π M_Pl/k (default 1). It is used in paper sec. 4.5 to
  study the benchmarks with a lower N_c, as with a brane-localized Einstein–Hilbert term.
- **Integrator.** Steps of the background integration that give non-finite numbers are now rejected. The new scan script
  searches for the mass that reproduces the observed amplitude inside a bracketed interval, and it checks directly that
  the points labelled "hairy" have no solution because of the hairy phase.
- **New tests**: vacuum formulas against the bulk solution with the brane at 1/k, stability with the full frequency-dependent
  response, brane operators, wavenumber dependence of the noise, the lower bound on Z_t, and the consistency
  conditions at the 5% level.

## Contents

| folder | content |
|---|---|
| `code/holo/` | holographic input (Python): charged black brane, linearized GHPT scalar, spectral density a_3, quasinormal modes (paper app. A.1) |
| `code/python/holowi/` | `bath.py` (equation of state, steady state, interpolants), `sr.py` (slow-roll solver), `engine.py` (base Python engine), `brane_response.py` (h, f_b, Z_s, Z_t and the Python reference engine of the full equations), `driver.py` (runs the Fortran engine and evaluates the consistency conditions) |
| `code/engine/` | Fortran 2008 engine for the background and perturbations (`build.sh` or `make -f holowi.mk`) |
| `code/stage0/` | symbolic (sympy) checks of the steady-state relations, the GHPT → SX map and the perturbation equations |
| `code/tests/` | validation: holographic input; brane response; holowi vs WI2easy; Fortran vs Python; response term; robustness; stability; sign conventions; lower N_c and 5% criterion |
| `code/scripts/` | production scripts: tables of the holographic input, benchmarks, scans, cold reference, paper figures and tables |
| `results/` | the data behind the paper (see the table below) |
| `validation/` | outputs of the validation runs, and the WI2easy model file and run logs used as reference |
| `paper_figures/` | the figure panels of the paper (`fig1a.pdf` … `fig5c.pdf`, `fig4.pdf`) |

## Requirements

- Python ≥ 3.9 with numpy, scipy, matplotlib, sympy and mpmath (`pip install -r requirements.txt`)
- a Fortran 2008 compiler (gfortran) for the engine, needed only to recompute the results (not for figures and tables)

Tested with Python 3.12.3, numpy 2.5.5, scipy 1.18.1, matplotlib 3.11.2, sympy 1.14.0, mpmath 1.3.0 and gfortran 13.3.0 on
Ubuntu 24.04.

## Quick start: figures and tables from the stored data

```
python code/scripts/paper_panel_figs.py . figures      # every figure panel of the paper, in ./figures
python code/scripts/paper_tables.py                     # tables 1, 2 and 3, and the numbers quoted in the text
```

`reproduce.sh` runs the same two steps (`bash reproduce.sh figures`).

## Full reproduction

Every step writes into `results/` or `validation/`, in the files listed below. Run the steps in order from this
folder: each reads the outputs of the steps before it. `NPROC` sets the number of worker processes (default 2).

| step | command | output | paper |
|---|---|---|---|
| 1 symbolic checks | `bash reproduce.sh stage0` | `results/*_check.txt` | secs. 2–3, app. B |
| 2 holographic input | `bash reproduce.sh stage1` | `results/stage1/` | app. A.1, table 3, fig. 5 |
| 3 engine | `bash reproduce.sh engine` | `code/engine/holowi_engine`, `results/stage1/holo_table_hermite.dat` | app. C |
| 4 benchmarks | `bash reproduce.sh benchmarks` | `results/benchmarks/` | secs. 4.2 and 4.4, tables 1–2, figs. 1, 2, 4 |
| 5 scans | `bash reproduce.sh scans` | `results/scan/` | sec. 4.3, fig. 3 |
| 6 cold reference | `bash reproduce.sh cold` | `results/cold/cold.json` | sec. 4.4, table 2, fig. 4 |
| 7 validation | `bash reproduce.sh validation` | `validation/*.json`, `*.txt` | app. A.2, B and C, sec. 4.5 |
| 8 figures and tables | `bash reproduce.sh figures` | `figures/`, printed tables | all |

`bash reproduce.sh all` runs steps 1–8 in order. Steps 4, 5 and 7 need the engine (step 3).

The scans take about 5.5 hours of processor time in total (18 minutes with `NPROC=26` on an AMD Ryzen 9 3950X), the validation
about 15 minutes. The other steps take from seconds to a few minutes.

### Where each figure and table comes from

| paper | data | script |
|---|---|---|
| table 1; fig. 1 (T/H, Q, q); fig. 2 (energy densities) | `results/benchmarks/benchmarks.json`, `trace_B{1,2,3}.dat` | `benchmarks.py` → `paper_tables.py`, `paper_panel_figs.py` |
| table 2; fig. 4 (n_s, r of the examples) | `results/benchmarks/benchmarks.json`, `results/cold/cold.json` | `benchmarks.py`, `cold_ms.py` → `paper_tables.py`, `paper_panel_figs.py` |
| fig. 3a–c (scans), fig. 3d (n_s, r) | `results/scan/scan.jsonl` | `scan.py` → `paper_panel_figs.py` |
| dependence on k/F (sec. 4.3) | `results/scan/scan_k.jsonl` | `scan_k.py` → `paper_tables.py` |
| table 3, fig. 5 (holographic input) | `results/stage1/steady_line.dat`, `qnm.dat` | `stage1_tables.py`, `stage1_qnm.py` → `paper_tables.py`, `paper_panel_figs.py` |
| tensor modes and viscosity of the bath (sec. 4.4) | `results/scan/scan.jsonl`, `results/benchmarks/benchmarks.json` | `paper_tables.py` (function `tensor_modes`) |
| app. B.5 (response term on/off) | `validation/response_test.json` | `code/tests/response_test.py` |
| app. A.1 checks | `results/stage1/stage1_validation.txt` | `code/tests/stage1_validation.py` |
| app. A.2: formulas vs bulk solution; brane operators | `validation/brane_bulk_check.txt`; `robustness.*` | `code/tests/brane_bulk_check.py`; `robustness.py` |
| app. B: energy conservation; stability; noise | `results/perturbation_check.txt`; `validation/stability.txt`; `robustness.*` | `code/stage0/perturbation_check.py`; `code/tests/stability.py`; `robustness.py` |
| 5% criterion and lower N_c (sec. 4.5) | `validation/nc_test.*` | `code/tests/nc_test.py` |
| sign of φ̇ and entropy production (secs. 3.4, 3.5) | `validation/sign_test.txt` | `code/tests/sign_test.py` |
| app. C validation | `validation/standard_wi_vs_wi2easy.*`, `fortran_validation.*`, `cmb_condition_vs_wi2easy.*` | `code/tests/validate_standard_wi.py`, `validate_fortran.py`, `validate_cmb_condition.py` |

## Data formats

All quantities are in reduced Planck units, M_Pl = 1, unless a name says GeV.

- `results/stage1/a3_table.dat`: columns q, μ/T, x = Δμ/T, a_3 (spectral density of O; D = |S_O|² T² a_3 f_b).
- `results/stage1/steady_line.dat`: along the steady state Δμ/T = π√2/q: q, μ/T, x, a_3, d ln a_3/d ln x,
  T_eff/T, a_3/(πx²), a_3/(2Γ(3/4)⁴x). Table 3 of the paper quotes a_3/[π(x + μ/T)²] (printed by `paper_tables.py`).
- `results/stage1/qnm.dat`: q, lowest quasinormal frequencies ω/(πT) of the two branches (Re, Im), and γ_QNM/T (last column).
- `results/stage1/holo_table_hermite.dat`: the same spectral function as bicubic Hermite data for the Fortran engine.
- `results/benchmarks/trace_B*.dat`: background trajectory. Columns: N_end − N, φ, φ̇, ρ_r, n, T, q, H, Q, Q_p, T_eff, ε_H, x.
  φ and φ̇ have their signs; n, q and x = Δμ/T are magnitudes (see "Sign conventions").
- `results/benchmarks/benchmarks.json`, `results/scan/*.jsonl`: one JSON object per run. Main fields: `F`, `lam`
  (λ = |S_O|²/F³), `lamF`, `p`, `phic`, `Nstar`, `m`, `ns`, `running`, `r`, `Q_star`, `Qp_star`, `T_star`, `H_star`, `q_star`,
  `Teff_star`, `nu_star` (μ_0/k at the pivot), `Zs_star` and `Zt_star` (the latter with the numerical bound Z_t ≥ 0.3 Z_s;
  `paper_tables.py` prints the value without it), `dphi_star_end` (field excursion), `status`, the conditions `C1` … `C5b`, `C8`
  (true/false) and their largest values along the trajectory `max_C*` (≤ 1 passes), `all_gates` (all conditions satisfied), and the
  post-inflation quantities `post_dN`, `q_reh`, `rho_r_reh`. In `benchmarks.json`, `glabel` is `sm` for g = 106.75 or `cft`
  for g = 45N_c²/4.
- `status` in the scans: `ok`; `hairy` (the hairy phase is reached before the end of inflation); `post_bath_left_table` (hairy
  phase after the end of inflation, before w = 0.33).

## Engine options

The namelist of the Fortran engine (see `code/engine/example.nml`) has these options for the response of the bath:
`brane` (1 full response, 0 the equations of version 1.0.0), `k_over_F` (k/F, default 1), `nc_over_rs2` (N_c divided by its RS2 value
2√2 π M_Pl/k, default 1; see below), `ztfl` (lower bound of Z_t/Z_s, 0.3),
`c1`, `c2` (brane operators, h + c_1ν² and f_b(1 + c_2ν²), default 0), `noise_k` (1: dependence of the noise correlator on
k/a), `start_side` (see the next section), `noise_scale` and `resp_scale` (diagnostics: scale of the dissipative noise and of the response term B). From Python they
are passed in the argument `extra` of `driver.run_point` and `driver.run_point_cmb`.

**N_c different from the RS2 value.** With a brane-localized Einstein–Hilbert term, M_Pl² = 1/(2κ_5 k) + M_b², N_c at fixed k and M_Pl is
smaller, with (N_c/N_c^RS2)² = 1 − M_b²/M_Pl². For example, `extra=dict(nc_over_rs2=0.2)` corresponds to M_b² = 0.96 M_Pl². The option
changes only N_c, i.e. the energy density, the charge density and the susceptibility of the bath at given T and q; no other effect of the
brane term is included. The field `Nc` of the output is the value of N_c used. For a small `nc_over_rs2` the bath reaches the hairy phase
soon after inflation or before its end, and `run_point_cmb` returns `post_bath_left_table` or a failure of the normalization.

`python code/tests/nc_test.py validation/nc_test.json NPROC` gives the numbers of paper sec. 4.5. "Within 5%" there means that the limits
of (C1), (C2), (C4) and (C5) are halved (`max_C1`, `max_C2`, `max_C4`, `max_C5` and `max_C5b` ≤ 0.5); (C3) and (C8) do not change.

## Sign conventions, and how to use another potential

The equations do not change under φ → −φ, μ_0 → −μ_0, μ → −μ, n → −n. For φ̇ < 0 the bath acquires the opposite charge and the
charge-violation rate D changes sign together with φ̇, so that Υ = D/(Fφ̇) ≃ πλ|φ̇| f_b(ν) is always positive, with ν = |φ̇|/(kF).
The energy goes from the inflaton to the bath and the entropy grows, whatever the sign of φ̇ (paper secs. 3.4 and 3.5).

- **What the code does.** The engine solves the equations for χ = −s φ, where s is the input `start_side`. χ starts at a
  negative value and grows, so that χ̇, μ_0, μ, n and q are positive inside the code. Only |φ̇| enters Υ, ν and T_eff.
- **`start_side = -1`** (default, used in the paper): the inflaton starts at φ < 0 and φ̇ > 0.
  **`start_side = 1`**: it starts at φ > 0 and φ̇ < 0. For an even potential, as those of the paper, both give the same results.
- **Output.** `phi_star` and the columns φ and φ̇ of the trace have their physical signs. The columns n, q and x, and `q_star`, are
  magnitudes: for φ̇ < 0 the charge density, μ and Δμ are negative. `phi_guess` and `phi_i` are |φ|.
- **Another potential.** Change only the functions `Vphys`, `dVphys` and `d2Vphys` in `code/engine/hw_phys.f90` (V and its first
  two derivatives with respect to the physical field φ) and build the engine again. V does not need to be even, but its minimum
  must be at φ = 0, with V(0) = 0 (shift the field if necessary), and V must decrease towards φ = 0 on the side chosen by
  `start_side`; if it does not, the engine stops with `no_initial_state` and a note. `code/tests/sign_test.py` has an example.
- **Limit.** φ̇ and the detuning μ_0 − μ must not change sign during the evolution, so the engine does not follow oscillations of the
  inflaton around the minimum. If one of them would change sign, the engine stops: after inflation with
  `post_status=velocity_reversal`, before with a note. This is not reached in the runs of the paper, which stop at w = 0.33 with the
  inflaton still overdamped.
- **Python.** The reference engine in `code/python/holowi/` has only the convention φ < 0, φ̇ > 0. For the other side give it the
  potential V(−φ).

`python code/tests/sign_test.py validation/sign_test.txt` checks all this: both sides, an even potential and one that is not even,
and an independent integration of the background with signed φ̇, n and μ.

## Notes

- "gates" in the code are the consistency conditions (C1)–(C8) of paper sec. 3.7. Some comments refer to the author's working
  notes ("notes Sec. X"); the equations are those of the paper: bath and steady state in sec. 3.3, dissipation coefficient in
  sec. 3.4, background in sec. 3.5, perturbations in sec. 3.6 and app. B, CMB condition in sec. 4.4.
- WI2easy (arXiv:2504.17760) is not included. It was used only as an external reference: `validation/wi2easy/` holds
  the model file (`model_quadratic_Tc.f90`), example inputs and the run logs that the validation scripts read.
- The Fortran engine is run from a private temporary copy (`driver.engine_path`), so the package also works from
  folders that do not allow execution.

## Licence

Code: MIT (`LICENSE`). Data and figures (`results/`, `validation/`, `paper_figures/`): CC BY 4.0.

## How to cite

If you use holowi, a modified version of it, or the data in this package, please cite both the paper and this package:

```
R. O. Ramos, "Holographic warm inflation: an explicit model and its confrontation with the CMB", arXiv:2612.33964 [hep-th].
R. O. Ramos, "holowi: a Fortran code to study holographic warm inflation", version 2.0.0, Zenodo (2026).
```

The DOI of version 2.0.0: 10.5281/zenodo.25772393
BibTeX:

```
@article{ramos2026hwi,
    author        = "Ramos, Rudnei O.",
    title         = "{Holographic warm inflation: an explicit model and its confrontation with the CMB}",
    eprint        = "2612.33964",
    archivePrefix = "arXiv",
    primaryClass  = "hep-th",
    month         = "12",
    year          = "2026"
}

@misc{ramos2026holowi,
    author    = "Ramos, Rudnei O.",
    title     = "{holowi: a Fortran code to study holographic warm inflation}",
    publisher = "Zenodo",
    version   = "2.0.0",
    note      = "add the DOI shown on the Zenodo page of version 2.0.0",
    year      = "2026"
}
```
