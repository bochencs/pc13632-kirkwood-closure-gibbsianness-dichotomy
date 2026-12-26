# Conditional Poisson densities at every density and an empty-region test

Use the notation of [KIRKWOOD](KIRKWOOD.md). Assume the stationary Kirkwood law \(P\) of density \(\rho>0\) exists and \(G(X)\le C^n\) almost everywhere for lists of length \(n\). Suppose
\[
             \lim_{h\to0}\int_{\mathbb R^d}|g(y+h)-g(y)|\,dy=0.       \tag{1}
\]
In particular \(\int|g-1|<\infty\) suffices by continuity of translations in \(L^1\).

**Theorem.** At all such densities, including an attractive endpoint, the conditional law in any bounded Borel region \(A\) given its exterior has a density relative to unit intensity Poisson measure on \(A\). This permits a density of zero at the empty interior. The following are equivalent.

* There exists a nonnegative measurable GNZ insertion weight.
* The conditional probability \(p_A=P(N_A=0\mid\eta_{A^c})\) is strictly positive almost surely for every bounded Borel region.
* There is a sequence of cubes of positive volumes tending to zero for which \(p_A>0\) almost surely.

All almost-sure statements are for each fixed region. No dependence on a choice of conditional probabilities on exceptional exteriors is intended.

More quantitatively, let \(S\) be the mass of the singular part of the reduced Palm law at zero relative to \(P\). For every bounded Borel region of positive volume,
\[
  0\le S-\frac{P(N_A=1,\ p_A=0)}{\rho |A|}
            \le\frac{\rho}{|A|}\int_{A^2}g(x-y)\,dx\,dy
            \le \rho C^2 |A|.                                     \tag{2}
\]
Thus the leading frequency of forced single occupancy in small regions gives the entire singular mass. The limit need not be zero, as [SIMPLE](SIMPLE.md) shows. This theorem concerns conditional densities and GNZ separately. It does not assert the existence of an everywhere continuous specification.

## 1. Continuity of the reduced Palm laws

For fixed \(n\ge1\) let \(Q_X\) be the reduced \(n\)-point Palm law at the ordered list \(X\). This is a kernel obtained by disintegrating the sum over ordered lists of distinct particles with those particles removed. For almost every \(X\) relative to \(\lambda_n(dX)=\rho^n G(X)\,dX\), its factorial densities at a list \(Z\) of length \(j\) are
\[
                     \rho^j G(Z)\prod_{z\in Z}G_X(z).
\]
This follows directly by inserting the factorial sum over \(Z\) into the disintegration. Choose a common full-measure domain where the formula holds at every order. Each law on this domain is determined by the displayed densities, since \(G_X\le C^{2n}\) almost everywhere and \(G(Z)\le C^j\).

For two lists \(X,Y\) in that domain put \(m(z)=\min(G_X(z),G_Y(z))\). Independently thin the process under \(Q_X\) with retention probability \(m(z)/G_X(z)\), using zero for a zero denominator. Thin the other process under \(Q_Y\) with \(m(z)/G_Y(z)\). Their thinned laws have identical factorial densities, with \(G_X,G_Y\) replaced by \(m\). The same bounds give equality of these laws. Each original process differs from its thinned version with probability at most the expected number of removed particles. With total variation defined as the supremum over events, this proves
\[
 \begin{aligned}
 \|Q_X-Q_Y\|_{\rm TV}
       &\le \rho\int |G_X(z)-G_Y(z)|\,dz\\
       &\le \rho C^{2(n-1)}
               \sum_{i=1}^n\int |g(z-x_i)-g(z-y_i)|\,dz .
 \end{aligned}                                                      \tag{3}
\]
Consequently the laws vary continuously in total variation on the common domain. The argument uses the existence of the original law only at the specified density.

## 2. Conditional densities

Restrict \(\lambda_n\) to \(A^n\) and take points of its support in the common domain. This still gives full measure for the restriction. For any exterior event \(B\) of zero exterior probability,
\[
  \int_{A^n}\lambda_n(dX)\, Q_X(\eta_{A^c}\in B)
       =\mathbb E_P[(N_A)_n1_{\{\eta_{A^c}\in B\}}]=0 ,
\]
where \((N_A)_n\) is the falling factorial. The integrand is continuous on the common domain by (3), so it vanishes at every selected support point. This set of support points was chosen independently of \(B\). Thus the exterior marginal of \(Q_X\) is absolutely continuous with respect to \(P_{A^c}\) for almost every \(X\in A^n\) under \(\lambda_n\).

To recover the exact configuration of the interior, restrict this exterior marginal further to the subprobability
\[
               Q_X(N_A=0,\ \eta_{A^c}\in d\xi).
\]
By the ordered-list identity, the joint law for exactly \(n\) particles at the unordered interior positions \(X\) and exterior \(\xi\) equals
\[
       \frac{\rho^n}{n!}G(X)\,dX\ Q_X(N_A=0,\ \eta_{A^c}\in d\xi).
\]
It is absolutely continuous relative to \(dX\otimes P_{A^c}\) by Fubini. For the empty interior this holds immediately. Summing over \(n\) and disintegrating proves the conditional Poisson density claim. Its negative logarithm, with \(-\log0=+\infty\), gives a conditional energy in the convention permitting compulsory occupation.

## 3. Quantifying the GNZ obstruction

Take the translation-covariant one-point Palm kernel \(Q_x\), obtained by translating the reduced Palm law at zero. Its singular mass relative to \(P\) is the same \(S\) at every \(x\). The GNZ equation is equivalent to \(S=0\). Indeed the reduced Campbell measure is \(\rho\,dx\,Q_x\), so disintegration of GNZ gives necessity. Conversely translating a density of \(Q_0\) relative to \(P\) and multiplying by \(\rho\) gives the insertion weight.

For almost every \(x\in A\), restrict \(Q_x\) to configurations empty in \(A\). Such configurations are determined by the exterior alone. By §2 the restricted measure has an exterior density relative to \(P_{A^c}\), while the restriction of \(P\) has density \(p_A\). Therefore the singular mass of that restricted Palm measure relative to \(P\) is exactly
\[
                        Q_x(N_A=0,\ p_A=0).
\]
The singular mass omitted by restriction is between zero and \(Q_x(N_A>0)\), at most \(\rho\int_A g(x-y)\,dy\) by the first Palm moment. Integrate in \(x\) and use the reduced Campbell identity
\[
       \rho\int_A Q_x(N_A=0,\ p_A=0)\,dx=P(N_A=1,\ p_A=0).
\]
This proves (2). Its right side implies the third condition of the theorem suffices for GNZ. Necessity of the second follows from the iterated empty-interior identity in KIRKWOOD §4. The remaining implication is immediate.
