# illuminatingBH

Supplementary material for the paper

> **From Ergoregion Mergers to Illuminating Cavities in Five-Dimensional Myers–Perry Binaries**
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

1. **Off-axis merger-angle bound (Appendix A).** Maximizing $\Theta_{\rm off}$ amounts to maximizing a rational function $M(\lambda,\mu)$ over the admissible domain. The notebook takes the resultant of the boundary derivative with the regularity boundary $S_-=0$ and extracts a unique degree-32 factor $W(\lambda)$. `CountRoots` then shows that neither $W(\lambda)$ nor $W(-\lambda)$ has a root in $[1, 567/500]$, and `Reduce` confirms that $dM/d\lambda>0$ along both boundaries. So $M$ increases along both boundaries, which leads to the sharp bound $\Theta_* \approx 67.591^\circ$.
   Expected outputs: `{1, 32, 6, 59049}`, `{0, 0}`, `{False, False}`.
2. **No pure azimuthal null Killing orbits (Appendix C.2).** Ruling out orbits along $\partial_\phi$ alone requires $\partial_\lambda(H/G)>0$ inside the cavity. This reduces to the positivity of a polynomial $P$. On an enlarged domain, $P$ is expanded in a Bernstein basis of degrees (9, 3, 3), and all 4499 nonzero coefficients turn out to be strictly positive.
   Expected output: `{4499, 928, 2/9, True}`.

The remaining analytical arguments are in the manuscript.

## About the paper

We study ergoregion mergers in aligned binaries of extremal five-dimensional Myers–Perry black holes, within the regular multicentered vacuum family of Tomizawa, Sakamoto and Suzuki. We write the ergosurface condition as a level set, $K(\xi,\zeta)=d$. Here $K$ does not depend on the separation $d$ of the two centers, so $d$ plays the role of the level.

Main results:

- **Merger criterion.** One combination of the dipole parameters decides how the ergoregions merge,
  $\delta = (1-2j_1)^{-1/2} - (1+2j_2)^{-1/2}$.
  - $\delta^2 \le 1$: the ergoregions merge directly on the symmetry axis at $d_{\rm ax} = 1+\alpha\beta$, with $\alpha=\sqrt{1-2j_1}$ and $\beta=\sqrt{1+2j_2}$.
  - $\delta^2 > 1$: the ergoregions first merge along a single off-axis critical circle at $d_{\rm off} > d_{\rm ax}$. This encloses a bounded non-ergoregion cavity, which closes at $d_{\rm ax}$.
- **Merger angles.** On the axis, $\Theta_{\rm ax} = 2\arctan\sqrt{(1-\delta^2)/2}$, with a maximum of $\simeq 70.53^\circ$ at $j_1=-j_2$. Off the axis, the angle has the sharp bound $\Theta_{\rm off} < \Theta_* \approx 67.591^\circ$.
- **Ergosurface topology.** $S^3 \sqcup S^3 \to L(2,1)$ for a direct merger, and $S^3 \sqcup S^3 \to L(2,1) \sqcup (S^2\times S^1) \to L(2,1)$ when a cavity forms.
- **Geodesics inside the cavity.** Every cavity contains a unique static timelike geodesic on the axis. It also contains a unique, unstable, spatially closed null geodesic along the compact $\psi$-fiber. There are no null orbits along $\partial_\phi$ alone, but orbits that combine $\partial_\psi$ and $\partial_\phi$ do exist. A Kaluza–Klein reduction shows that the closed null geodesic corresponds to a charged particle in unstable static equilibrium.

## Requirements

Wolfram Mathematica (or the free Wolfram Engine/Player) is needed to open and evaluate the notebook.

## Citation

If you use this material, please cite the paper (reference to be added once it is available on arXiv).

## Contact

- Enrique Mier-Alonso — enrique.mier@estudiante.uam.es
- María J. Rodríguez — majo.rodriguez.b@gmail.com
- Samuel Rosende Herrero — samuel.rosende@uam.es
