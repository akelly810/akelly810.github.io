---
layout: page
title: Research
published: false
---

[Projects](#projects) · [Software](#software)

## Projects

### Prominence fine structure <span class="pub-badge">Ongoing</span>

Solar prominences are made of cool, dense threads suspended in the much hotter corona. My [FWO](https://www.fwo.be/en/) PhD fellowship project asks how this fine structure emerges: I start from MHD spectral theory, using the thermal continuum to predict where and on what scales condensations should form, and test those predictions with GPU-accelerated 3D simulations in AGILE.

A first step was the 1D coronal loop case: linking the thermal eigenmodes from Legolas to condensation formation in linear (Legolas-IVP) and nonlinear (MPI-AMRVAC) simulations.

**Papers:** [Kelly, Keppens & De Jonghe (2026), A&A](https://doi.org/10.1051/0004-6361/202659934) · [Keppens et al. (2025), ApJ](https://doi.org/10.3847/1538-4357/adea43)


<!-- TODO: figure or movie, e.g. ![Caption](assets/research/prominence.png) -->

*Funded by an FWO PhD Fellowship (2026–).*

### 3D magnetic reconnection on GPUs <span class="pub-badge">Ongoing</span>

[TODO: one or two sentences on the science question, e.g. which reconnection setup you are studying and what you want to learn from it.] The simulations run with AGILE on the Flemish Tier-1 supercomputer, under a VSC Tier-1 Compute grant (30,336 GPU hours).


## Software

### Legolas

[Legolas](https://legolas.science) is an open-source finite-element code for linear MHD spectroscopy: it computes the eigenvalues and eigenmodes of magnetised plasma equilibria.

<!-- TODO: figure, e.g. an example spectrum -->

### AGILE

[AGILE](https://amrvac.github.io/AGILE/) is a GPU-accelerated adaptive-mesh-refinement code for astrophysical fluid dynamics, built on [MPI-AMRVAC](http://amrvac.org) and offloaded to GPUs with OpenACC. It has been run on up to 2048 GPUs.

<!-- TODO: figure, e.g. a scaling plot or a simulation snapshot -->

**Papers:** [Porth et al. (2026), AGILE 1.0](https://arxiv.org/abs/2607.19277) · [Teunissen et al. (2027), foap4](https://doi.org/10.1016/j.cpc.2026.110546)
