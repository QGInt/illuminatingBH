# illuminatingBH

Supplementary material for the paper

> **Ergoregion Mergers in a New Light: Five-Dimensional Myers–Perry Binaries**
>
> [arXiv:2612.11449 [gr-qc]](https://arxiv.org/abs/2612.11449)
> 
> Authors:  Enrique Mier-Alonso, María J. Rodríguez, Samuel Rosende Herrero
>
> IFT–UAM/CSIC · Universidad Autónoma de Madrid
> 
> Quantum Gravity and Interactions Initiative, Utah State University

## Contents

| File | Description |
| --- | --- |
| `MP5_Supplementary_material_revisado.nb` | Mathematica notebook with exact symbolic checks supporting two results of the paper (see below). |

### What the notebook verifies

All calculations use exact arithmetic. To reproduce them, evaluate the input cells in order in a fresh Mathematica kernel.

1. **Off-axis merger-angle bound (Appendix A).** Maximizing $\Theta_{\rm off}$ amounts to maximizing a rational function $M(\lambda,\mu)$ over the admissible domain. The notebook takes the resultant of the numerator of the boundary derivative with the regularity boundary $S_-=0$ and extracts a unique 32-degree factor $W(\lambda)$. `CountRoots` then shows that neither $W(\lambda)$ nor $W(-\lambda)$ has a root in $[1, 567/500]$, and `Reduce` confirms that $dM/d\lambda>0$ on both boundaries at $\lambda=11/10$. Consequently, $M$ increases along both boundaries, which leads to the sharp bound $\Theta_{\rm sup} \approx 67.591^\circ$.
   Expected outputs: `{1, 32, 6, 59049}`, `{0, 0}`, `{False, False}`.
   
2. **Exclusion of pure azimuthal null Killing geodesics (Appendix C.2).** The proof requires the inequality $\partial_\lambda(H/G)>0$ throughout the off-axis cavity. This reduces to the positivity of a polynomial $P$. On an enlarged domain, $P$ is expanded in a product basis consisting of Bernstein polynomials of degrees $(9,3,3)$ and ordinary powers of $\lambda-1$ and $d-1$. All 4499 nonzero coefficients are shown to be strictly positive.
   Expected output: `{4499, 928, 2/9, True}`.

   All calculations use exact arithmetic. To reproduce them, evaluate the input cells in order in a fresh Mathematica kernel.

The remaining analytical arguments are in the manuscript.

## About the paper

We study ergoregion mergers in aligned binaries of extremal five-dimensional Myers–Perry black holes, within the regular multicentered vacuum family of Tomizawa, Sakamoto and Suzuki. We write the ergosurface condition as a level set, $K(\xi,\zeta)=d$. Here $K$ does not depend on the separation $d$ of the two centers, so $d$ plays the role of the level.

Main results:

- **Merger criterion.** A single combination of the dipole parameters determines how the ergoregions merge, $\delta=(1-2j_1)^{-1/2}-(1+2j_2)^{-1/2}$.
  - $\delta^2\le1$: the ergoregions merge directly on the symmetry axis at $d_{\rm ax}=1+\alpha\beta$, with $\alpha=\sqrt{1-2j_1}$ and $\beta=\sqrt{1+2j_2}$.
  - $\delta^2>1$: the ergoregions first merge along a unique off-axis critical circle at $d_{\rm off}>d_{\rm ax}$. A bounded non-ergoregion cavity exists for $d_{\rm ax}<d<d_{\rm off}$ and closes at $d_{\rm ax}$.

- **Merger angles.** For $\delta^2<1$, the axial merger angle is $\Theta_{\rm ax}=2\arctan\sqrt{(1-\delta^2)/2}$, attaining its maximum of approximately $70.53^\circ$ at $j_1=-j_2$. The off-axis merger angle satisfies the sharp bound $\Theta_{\rm off}<\Theta_{\rm sup}\approx67.591^\circ$, approached as $j_1=j_2\to\pm1/2$.

- **Ergosurface topology.** $S^3\sqcup S^3\to L(2,1)$ for a direct merger, and $S^3\sqcup S^3\to L(2,1)\sqcup(S^2\times S^1)\to L(2,1)$ when a cavity forms.

- **Geodesics inside the cavity.** Every regular bounded cavity admits a static timelike geodesic at a unique position on its internal symmetry axis. It also contains a unique axial null geodesic, spatially closed along the compact $\psi$-fiber and unstable under axial perturbations. Pure azimuthal null Killing geodesics ($\Omega_\psi=0$) are excluded, whereas two distinct local analytic families of mixed off-axis null Killing geodesics ($\Omega_\psi\Omega_\phi\neq0$) exist. A Kaluza–Klein reduction shows that the axial null orbit corresponds to a charged particle in unstable static equilibrium.


## Requirements

Wolfram Mathematica (or the free Wolfram Engine/Player) is needed to open and evaluate the notebook.

## Citation

If you use this supplementary material, please cite:

E. Mier-Alonso, M. J. Rodríguez and S. Rosende Herrero, *Ergoregion Mergers in a New Light: Five-Dimensional Myers–Perry Binaries* (2026), [arXiv:2612.11449 [gr-qc]](https://arxiv.org/abs/2612.11449).

```bibtex
@misc{mieralonso2026ergoregionmergersnewlight,
    title         = {{Ergoregion Mergers in a New Light: Five-Dimensional Myers-Perry Binaries}},
    author        = {Enrique Mier-Alonso and María J. Rodríguez and Samuel Rosende Herrero},
    year          = {2026},
    eprint        = {2612.11449},
    archivePrefix = {arXiv},
    primaryClass  = {gr-qc},
    url           = {https://arxiv.org/abs/2612.11449}
}
```

## Contact

- Enrique Mier-Alonso — enrique.mier@estudiante.uam.es
- María J. Rodríguez — majo.rodriguez.b@gmail.com
- Samuel Rosende Herrero — samuel.rosende@uam.es
