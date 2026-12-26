# PC-13632: Gibbsianness of the Kirkwood Closure Point Process Beyond Small Density

Complete solution to **PC-13632** (*Gibbsianness of the Kirkwood closure point process beyond small density*, posed by Kuna, Lebowitz, and Speer, `arXiv:math-ph/0612075`, §7 item 2, and studied by Frommer, `arXiv:2506.08242`).

## Summary of Main Results

Working in the Georgii–Nguyen–Zessin (GNZ) formulation of Gibbsianness specified in PC-13632 (existence of a nonnegative measurable insertion weight $\kappa(x,\eta)$ satisfying $\mathbb{E}\sum_{x\in\eta} F(x,\eta\setminus\{x\}) = \int \mathbb{E}[\kappa(x,\eta) F(x,\eta)]\,dx$, equivalently conditional Boltzmann laws with positive conditional empty-interior probability almost surely):

1. **Positive theorem at all interior densities and at the entire repulsive endpoint (`KIRKWOOD.md`, Part I of `paper.pdf`)**:
   - **Strict interior densities under stability alone**: If $G(X) \le C^n$ a.e. for all $n$ and a stationary Kirkwood process exists at intensity $\rho_0 > 0$, then after independent thinning to any strictly smaller intensity $0 < \rho < \rho_0$, the process satisfies the GNZ Gibbs equations at all orders with an insertion weight having all finite positive moments (no regularity, local stability, or lower regularity assumption needed; square integrability of $g-1$ is derived directly from stability and the count variance).
   - **Full repulsive regime including the endpoint**: If $0 \le g \le 1$, every stationary Kirkwood process satisfies the GNZ Gibbs equations — including at the exact maximum realizable intensity $\rho_*$ — with explicit convergent positive cluster-series many-particle weights and conditional Boltzmann laws (proved via a rightmost-root exponential pressure identity and uniform Palm entropy integrability).
2. **Non-Gibbsian smooth attractive counterexample at the endpoint (`SIMPLE.md`, Part II of `paper.pdf`)**:
   - Constructs a 1D even target pair correlation $g$ vanishing on $[-1, 1]$ and smooth, nonincreasing, bounded between $1$ and $16$, equal to $1$ for $r \ge 7/4$ (stable, regular, lower regular, with local stability on admissible backgrounds).
   - Proves that the exact maximum realizable intensity is $\rho_* = 1/128$, that the process exists uniquely as a stationary renewal process with gap density vanishing on $J = (2 + 17/32, 2 + 5/8)$ while $(f * f)|_J = \rho_*$, and that at $\rho_* = 1/128$: (a) no measurable GNZ insertion weight exists (reduced Palm singular mass $3/4096 > 0$); and (b) the conditional expectation of a bounded continuous local observable has an essential discontinuity at an explicit exterior configuration in the support. At every $0 < \rho < 1/128$, a GNZ kernel exists by Part I.
3. **Conditional Poisson densities and exact general criteria (`CONDITIONAL.md` and `CRITERION.md`, Parts III–IV of `paper.pdf`)**:
   - Proves that under stability and $L^1$-translation continuity of $g$, conditional laws in every bounded region admit Poisson densities (possibly zero at the empty interior), and quantifies the reduced Palm singular mass $S$ as the small-volume limit of forced single occupancy $P(N_A = 1, p_A = 0)/(\rho|A|)$.
   - Establishes exact necessary and sufficient GNZ criteria solely in terms of the prescribed Kirkwood data $(\rho, g)$, isolates the unique possible exceptional density $\rho_* \le (2\log C + 1)/\int (g\log g - g + 1)$, and extends the criterion to unrestricted factorial moment data without stability or moment determinacy.

## Repository Contents

- `paper.pdf` / `paper/main.pdf` (`paper/main.tex`): Complete unified manuscript (Parts I–IV).
- `KIRKWOOD.md`: Positive GNZ theorems for all strict interior densities and the entire repulsive regime including the endpoint.
- `SIMPLE.md`: Smooth finite-range attractive non-Gibbsian counterexample at $\rho_* = 1/128$ with essential conditional discontinuity.
- `CONDITIONAL.md`: Conditional Poisson densities at every density and the empty-region/forced-occupancy test.
- `CRITERION.md`: Exact general GNZ criteria in terms of prescribed Kirkwood data and moment-indeterminacy analysis.
- `AI_TRAJECTORY.md` and `trace/session_trace.jsonl`: Sanitized AI derivation and independent verification trajectory.
- `CITATION.cff` and `SHA256SUMS`: Citation metadata and SHA-256 integrity manifest.

## Verification

```bash
shasum -a 256 -c SHA256SUMS
```
