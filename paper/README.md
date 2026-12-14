# The paper

I. Araya, E. Pérez, V. Reyes,
*A self-certifying simplex for polytope-hull contraction in interval branch and bound*.

- `main.pdf`: current version ([direct link](https://github.com/rilianx/ibex-sc/raw/main/paper/main.pdf)).
- `main.tex`, `refs.bib`: source, in the Springer Nature template for the *Journal of Global
  Optimization* (`sn-jnl.cls` and `sn-mathphys-num.bst`, version 3.1 of December 2024, included).
- `fig_*.dat`: data of Figure 2 (time per pass of SC over the bare simplex against the
  size of the relaxation), written by `../experiments/fig_peso_emu.py`.
- `kindle.sh`: builds `main-kindle.pdf`, a version for a 10.8 x 14.4 cm screen.

The scripts that produce every table, with the processed results, are in `../experiments`.
The research code and the raw results are archived at Zenodo
(<https://doi.org/10.5281/zenodo.24284785>), with the version of the paper before its revision.

Build (TeX Live with `pgfplots` and `algorithmicx`):

```
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
