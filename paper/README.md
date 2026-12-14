# The paper

I. Araya, E. Pérez, V. Reyes,
*A self-certifying simplex for polytope-hull contraction in interval branch and bound*.

- `main.pdf`: current version ([direct link](https://github.com/rilianx/ibex-sc/raw/main/paper/main.pdf)).
- `main.tex`, `refs.bib`: source, in the Springer Nature template for the *Journal of Global
  Optimization* (`sn-jnl.cls` and `sn-mathphys-num.bst`, version 3.1 of December 2024, included).
- `fig_*.dat`: data of Figure 2 (time per pass of SC over the bare simplex against the
  size of the relaxation), written by `results/escalera_2026-11-06/fig_peso_emu.py` in
  the branch [`dfb-sc-paper`](https://github.com/rilianx/ibex-lib/tree/dfb-sc-paper) of
  `rilianx/ibex-lib` (`S=work/S100 OUT=<this folder> python3 fig_peso_emu.py`).
- `kindle.sh`: builds `main-kindle.pdf`, a version for a 10.8 x 14.4 cm screen.

The experiments, their raw results and the scripts that produce every table are in that
branch of `rilianx/ibex-lib`, archived at Zenodo (<https://doi.org/10.5281/zenodo.24284785>);
the Zenodo archive holds the version of the paper before its revision.

Build (TeX Live with `pgfplots` and `algorithmicx`):

```
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
