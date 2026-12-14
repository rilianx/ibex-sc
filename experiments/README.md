# Experiments of the paper: data and the scripts that produce the tables

This folder recomputes every table and the figure of the paper (`../paper`) from the
processed results of the runs, without building anything.

## Data

    mkdir work && tar xzf datos_trabajo.tgz -C work && tar xzf datos_l100.tgz -C work

`work/S100` holds the runs used by the paper (limit of 100 iterations per LP in every
engine); `work/S` the earlier runs, from which `work/S100` takes the rungs that did not
change (recorded banks, R0 and R1 inside the search); `work/M` the number of rows of the
merged relaxations. Run every script with `S=work/S100`.

## From results to the paper

| Paper | Command |
|---|---|
| Table 1: rungs per pass, optimization and systems up to 30 rows | `S=work/S100 python3 bescf_tab_c.py` |
| Table 1: systems over 30 rows (`compo`) | `S=work/S100 python3 bcmp_tab_c.py` |
| Table 1: dispersion rows (geometric mean, bootstrap interval, interquartile range) | `S=work/S100 python3 bank_dispersion.py` |
| Section 5.2: median pass times, pivots per LP, contraction | `S=work/S100 python3 bescf_extra_c.py` |
| Effect of the order of the bounds in R0 | `S=work/S100 python3 r0c_tab.py` |
| Table 2: rungs inside the search (common runs per column, row *n*, R4/R3, bootstrap intervals) | `S=work/S100 python3 esc_fam_comun.py` |
| Table 2, earlier per-pair version | `S=work/S100 python3 esc_fam_c.py` |
| Threshold of the hybrid, offline and inside the search | `python3 umbral.py`, `python3 hyb_tab.py` with `S` pointing to a copy of `work/S100` where `escf` is a link to `escf_c` |
| Figure 2 (`fig_*.dat`) | `S=work/S100 OUT=../paper python3 fig_peso_emu.py` |

`bescf_tab.py`, `bcmp_tab.py` and `esc_fam.py` are helpers read by the scripts above.
Comments inside the scripts are in Spanish. Each script prints its numbers for every class
of instances, not only those quoted in the paper.

## Running the experiments again

The runs were made with the research code of SC and the contractor, built on a fork of
Ibex 2.8.9 that also holds the other configurations of the comparison (SoPlex through the
LP interface of Ibex, tuned SoPlex, its simplex engine called directly, and adapters to
SoPlex 8.1, HiGHS and Gurobi). That code, the raw outputs of every run, the banks of
recorded passes and the scripts that launched the runs are archived at Zenodo:
<https://doi.org/10.5281/zenodo.24284785> (`REPRODUCE.md` there gives the steps). The
contractor described in the paper is also available standalone in this repository
(`../ibex_CtcSC.*`); it gives the same search trees as the research code (see `../README.md`).
