# Automatic RI basis (AUTO_RI) of periodic RI-RS GW in CP2K: benchmark of the normalisation fix

Inputs, outputs and basis sets of all calculations for the CP2K pull request on AUTO_RI. The RI functions made by AUTO_RI are orthonormal in the RI metric of their atom. The current CP2K master (commit 2c9162ad10) rescales each of them afterwards to a coefficient vector of length one. Two later steps depend on this scaling: the regularised inverse of the RI metric of the crystal (`REGULARIZATION_RI`) and the removal of the net charge of the fitted densities at q = 0. The pull request leaves out the rescaling.

## Test set

The set was fixed before the runs: 15 crystals of a GW basis-set study with GTH pseudopotentials and large uncontracted reference basis sets. 14 of them were run; Ca(OH)₂ was not run because of its large cell and is not counted as passed. All calculations are G₀W₀@PBE with the default `REGULARIZATION_RI` and `RI_AO_RATIO 3`, on one to three nodes with the same layout for all runs of a crystal.

A crystal counts as affected when the indirect gap changes by more than 10 meV: **7 of 14 crystals, by up to 144 meV**.

The second check is an independent repair of the same problem: the rescaling is kept, but directions of the RI basis with an eigenvalue below 10⁻⁶ of the largest one are left out.

## All test cases

Gaps in eV (indirect / direct).

| crystal | k mesh | RI functions | current CP2K master | pull request | change of the indirect gap (meV) | second check | second check minus pull request (meV) | run time (s), current / pull request |
|---|---|---|---|---|---|---|---|---|
| BaO | `13x13x13` | 929 | 3.481 / 3.481 | 3.497 / 3.497 | +16 | 3.501 / 3.501 | +4 | 10520 / 12108 |
| BeTe | `12x12x12` | 903 | 2.611 / 4.563 | 2.612 / 4.559 | +1 | 2.613 / 4.559 | +1 | 2517 / 2906 |
| BP | `15x15x15` | 443 | 2.083 / 4.355 | 2.087 / 4.360 | +4 | 2.087 / 4.358 | +0 | 2288 / 2290 |
| CaF₂ | `13x13x13` | 538 | 10.698 / 10.978 | 10.795 / 11.071 | +97 | 10.796 / 11.072 | +1 | 962 / 952 |
| CaSe | `12x12x12` | 978 | 3.643 / 4.438 | 3.625 / 4.409 | -18 | 3.624 / 4.409 | -1 | 5931 / 6464 |
| CsBr | `11x11x11` | 852 | 6.631 / 6.631 | 6.518 / 6.525 | -113 | 6.517 / 6.523 | -1 | 2939 / 3172 |
| KCl | `12x12x12` | 952 | 8.190 / 8.190 | 8.153 / 8.153 | -37 | 8.153 / 8.153 | +0 | 3536 / 3840 |
| Kr | `12x12x12` | 364 | 11.045 / 11.045 | 11.046 / 11.046 | +1 | 11.045 / 11.045 | -1 | 3398 / 3393 |
| LiBr | `13x13x13` | 959 | 6.967 / 6.971 | 6.966 / 6.970 | -1 | 6.966 / 6.970 | +0 | 4384 / 4933 |
| MgSe | `13x13x13` | 1140 | 2.923 / 3.671 | 2.919 / 3.634 | -4 | 2.918 / 3.633 | -1 | 12514 / 14917 |
| NaBr | `12x12x12` | 1116 | 6.541 / 6.541 | 6.530 / 6.530 | -11 | 6.529 / 6.529 | -1 | 7850 / 9235 |
| NaH | `14x14x14` | 625 | 5.968 / 6.816 | 5.972 / 6.819 | +4 | 5.970 / 6.818 | -2 | 3475 / 3822 |
| RbBr | `10x10x10` | 900 | 6.825 / 6.825 | 6.681 / 6.681 | -144 | 6.680 / 6.680 | -1 | 2267 / 2498 |
| SrSe | `11x11x11` | 917 | 3.610 / 4.136 | 3.605 / 4.108 | -5 | 3.604 / 4.107 | -1 | 3493 / 4160 |

## Folders

`runs_otus` and `runs_noctua` hold the runs of the two clusters; both columns of a row come from the same cluster.

- `benchmark/<crystal>/current_master`, `pull_request`, `second_check`: the table above; `common` holds the input and the basis set.
- `caf2`, `rbbr`, `csbr`: scans of `REGULARIZATION_RI`, `RI_AO_RATIO`, the eigenvalue threshold (`thr`) and the energy window of the automatic RI basis (`win`, in eV); `metric_normalized` marks the runs without the rescaling, `second_check` or `thr1e-6` the runs with the rescaling and the threshold 10⁻⁶, `lmax7` a larger angular momentum of the pool, `rs12` a denser RI-RS grid, `noise` another limit below which eigenvalues of the pool metric count as rounding noise; `master_24x8` and similar names give MPI ranks x threads. `ri3_newest_master2` and `ri3_newest_pr1` repeat CaF₂ with the CP2K master of 23 December 2026 (commit a959cb8435) without and with the pull request: 10.698 and 10.795 eV, the same as in the table.
- `hbn_2d`, `hbn_2d_rest`: hBN monolayer with `RI_AO_RATIO` 3, 5 and 7 and three values of `REGULARIZATION_RI`.
- `regtest_rpa`: RPA correlation energy of the H₂ crystal of the CP2K regtests.
- `numeric_dlp`: analytic and numerical RI-RS fit for silicon (Hartree-Fock).

In folder names `master` is the current CP2K master, `fix2` the pull request and `fix1` the second check. Cluster paths and user names are replaced by placeholders; restart files are left out.
