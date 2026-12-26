# PC-013632. Gibbs equations at all interior densities and at the repulsive endpoint

Let \(g\ge0\) be even and measurable on \(\mathbb R^d\). The Kirkwood process of intensity \(\rho>0\) has ordered factorial moment densities
\[
 r_n(X)=\rho^n G(X),\qquad
 G(X)=\prod_{1\le i<j\le n}g(x_i-x_j).
\]
For a list or configuration \(Y\), write \(G_Y(x)=\prod_{y\in Y}g(x-y)\) and \(G_Y(X)=\prod_{x\in X}G_Y(x)\). Empty products are one.

We use the GNZ meaning of Gibbs in the question. The insertion weight \(\kappa(x,\eta)\ge0\) must satisfy, for every nonnegative measurable \(F\),
\[
 \mathbb E\sum_{x\in\eta} F(x,\eta\setminus\{x\})
     =\int \mathbb E[\kappa(x,\eta)F(x,\eta)]\,dx .                 \tag{1}
\]
Section 4 gives the corresponding conditional Boltzmann laws and the all-orders GNZ formula. No continuity in exceptional exterior configurations is required.

**Theorem.**

1. Suppose \(G(X)\le C^n\) almost everywhere for every \(n\). If a Kirkwood process exists at intensity \(\rho_0\), it satisfies the Gibbs equations at every \(0<\rho<\rho_0\) after independent thinning to intensity \(\rho\). Its insertion weight has moments of every finite positive order. For stable pair potentials no regularity, local stability or lower regularity assumption is needed.
2. If \(0\le g\le1\), every stationary Kirkwood process satisfies the Gibbs equations, including at the endpoint of existence. The insertion weight and the many-particle weights are given by convergent positive cluster corrections. No prior integral bound on \(1-g\) is needed.

Both statements are about the specified product correlations. The bound \(G(X)\le C^n\) follows for \(g=e^{-\beta u}\) from stability \(\sum_{i<j}u(x_i-x_j)\ge-Bn\). Throughout, a factorial density bound \(r_n\le\xi^n\) gives
\[
 \mathbb E\prod_{x\in\eta}(1+v(x))
       \le \exp\left(\xi\int v\right)\qquad (v\ge0).
 \tag{2}
\]
This follows by expanding the product. Such bounds also determine the law by the convergent factorial expansion of its generating functional. They apply to the reduced Palm law at a specified point \(x\), whose \(n\)-point density is \(r_{n+1}(x,Y)/\rho\) for almost every \(x\). We use the standard definition of that law as the disintegration on the left of (1) relative to \(\rho\,dx\).

## 1. Interior intensities by a signed change of marking weights

Let \(\zeta\) have the law at \(\rho_0\). We first derive a tail estimate directly from stability and existence. Put \(H(v)=v\log v-v+1\), with \(0\log0=0\). For a cube \(A\) write \(N=|\zeta\cap A|\). Almost surely \(G(\zeta\cap A)>0\) because the second factorial density vanishes on forbidden pairs. The upper stability bound on this random set follows by using the factorial densities to exclude exceptional lists at each order. With \(g_{xy}=g(x-y)\), we obtain
\[
 \begin{aligned}
 \frac{\rho_0^2}{2}\int_{A^2}g_{xy}\log g_{xy}\,dx\,dy
    &=\mathbb E\log G(\zeta\cap A)\le \rho_0 |A|\log C,\\
 \rho_0^2\int_{A^2}(g_{xy}-1)\,dx\,dy
    &=\operatorname{Var}N-\rho_0|A|\ge-\rho_0|A|.
 \end{aligned}
\]
The first integral is absolutely convergent because \(g\le C^2\) by the two-point bound. Subtract the second relation from twice the first, divide by volume and increase the cube. Fatou's lemma with the overlap factor \(|A\cap(A+y)|/|A|\) gives
\[
           \rho_0\int_{\mathbb R^d} H(g(y))\,dy\le 2\log C+1 .
\]
Since \(H(v)\ge (v-1)^2/(2C^2)\) on \([0,C^2]\), we conclude \(\int(g-1)^2<\infty\).

Retain each point independently with probability \(p=\rho/\rho_0\), giving \(\eta\) with the required factorial densities. For an insertion location \(x\), define
\[
 L_x=\lim_{m\to\infty}
       \prod_{y\in\eta\cap D_m} g(x-y)
       \prod_{y\in(\zeta\setminus\eta)\cap D_m}
             \frac{1-pg(x-y)}{1-p},\qquad D_m=x+[-m,m)^d.
 \tag{3}
\]
A factor for an unretained point can be negative. Given \(\zeta\), each factor has mean one over its mark. The partial products are therefore a martingale for the filtration containing \(\zeta\) and all marks in \(D_m\). The second moment of one factor given \(\zeta\) is \(1+p(g(x-y)-1)^2/(1-p)\). More generally, its conditional \(2j\)-th moment is at most \(1+C_{p,j}(g(x-y)-1)^2\) for each positive integer \(j\), with \(C\) fixed. Indeed the term linear in \(g-1\) cancels and the remaining polynomial coefficients are bounded on \(0\le g\le C^2\). Conditional independence and (2) give uniform bounds on all even moments. The products thus converge almost surely and in each finite \(L^q\), \(q\ge1\).

For any point \(y\), the average of its factor times its retention indicator is \(p g(x-y)\). Test any partial product on a factorial sum supported in a bounded region inside \(D_m\). Averaging over the marks gives the same result for all such \(m\), and the \(L^2\) convergence allows passage to the limit since local counts have exponential moments. Hence the signed measure \(\mathbb E[L_x1_{\{\eta\in\cdot\}}]\) has mass one and ordered factorial densities
\[
              p^n \rho_0^n G(Y)G_Y(x)=r_{n+1}(x,Y)/\rho.
\]
It has finite local exponential moments in total variation by Cauchy–Schwarz. Its generating functional therefore identifies it with the reduced Palm probability. In particular
\[
                 \kappa(x,\eta)=\rho\,\mathbb E[L_x\mid\eta]         \tag{4}
\]
has a nonnegative version and solves (1). Joint measurability follows by taking a regular conditional law of the marked process given \(\eta\). Stationarity permits a translation-covariant version by taking the conditional formula at the origin in the translated configuration. Jensen's inequality gives all claimed moments. Neither (3) nor the argument requires \(p g\le1\).

## 2. A pressure estimate at the repulsive endpoint

Assume \(0\le g\le1\), and take an existing Kirkwood process at \(\rho\). Put \(f=1-g\). The variance of its count in a cube \(A\) gives
\[
         \rho\int f(y)\frac{|A\cap(A+y)|}{|A|}\,dy\le1 .
\]
Increasing the cube proves \(F_0=\int f\le1/\rho\). The case \(F_0=0\) is Poisson, so assume \(F_0>0\).

For \(n\ge1\) let
\[
 c_n(Y)=(-1)^{n-1}\!
      \sum_{H\ {\rm connected\ on}\ [n]}
             \prod_{ij\in E(H)}[-f(y_i-y_j)],\qquad c_1=1.
\]
These functions are nonnegative. Indeed, order the complete graph edges and group connected graphs by their increasing greedy spanning tree \(T\). The graphs in a group consist of \(T\) and any subset of the non-tree edges larger than every edge on their tree path. Their signed sum after the prefactor is \(\prod_{ij\in T} f_{ij}\) times the product of \(1-f_{ij}\) on those optional edges. The resulting tree bound also makes the integrals
\[
 b_n=\frac1{n!}\int c_n(0,y_2,\ldots,y_n)\,dy_2\cdots dy_n,\qquad
 p(t)=\sum_{n\ge1} b_n t^n
\]
finite term by term, since a tree integrates to \(F_0^{n-1}\).

For a bounded set \(D\) and measurable \(0\le w\le1\) write
\[
 \begin{split}
 Z_D(t,w)&=\mathbb E\prod_{y\in\eta\cap D}
                         (1-t w(y)/\rho),\\
 -\log Z_D(t,w)
    &=\sum_{n\ge1}\frac{t^n}{n!}
                  \int_{D^n}c_n(Y)\prod_i w(y_i)\,dY .              \tag{5}
 \end{split}
\]
The identity near zero follows by expanding \(G(Y)=\prod(1-f_{ij})\) and grouping connected components. The generating function is entire, and \(Z_D(t,w)>0\) for \(0\le t<\rho\). The nonnegative Taylor series in (5) therefore converges to the log on this interval. Indeed if its finite radius ended earlier, analyticity at that positive endpoint would contradict nonnegativity. Each endpoint Taylor coefficient is the increasing limit of the differentiated series divided by its factorial, so summing the Taylor series a little farther and interchanging positive sums would extend the original radius.

For \(w=1\), Jensen gives \(-\log Z_D(t,1)\le-\rho |D|\log(1-t/\rho)\). Divide (5) by \(|D|\) and exhaust space by cubes. Each coefficient tends to \(b_n\) by translation invariance and the tree bound. Fatou gives \(p(t)<\infty\) for \(0<t<\rho\).

To control the endpoint, let \(D_-\) be the open negative half-space for the first coordinate. We claim
\[
 p(t)=t\exp Q(t),\qquad
 Q(t)=\sum_{n\ge1}\frac{t^n}{n!}
          \int_{D_-^n} c_n(Y)\,[1-G_Y(0)]\,dY
          \ \ge\ \frac{F_0}{2}p(t).
 \tag{6}
\]
For the identity, place the vertex with largest first coordinate at zero in each connected cluster. Ties have measure zero. By symmetry and translation the coefficient \(b_{n+1}\) equals \(1/n!\) times the integral of \(c_{n+1}(0,Y)\) over \(D_-^n\). Removing that distinguished vertex leaves a partition into connected components. Each component \(U\) must have a nonempty set of edges to zero. The sum of their weights is \(G_U(0)-1\), whose sign cancels the extra sign in the definition of \(c_{n+1}\) for that component. Summing the partitions gives the exponential formula in (6) as an identity of nonnegative series. For the inequality choose in turn the rightmost point \(y\) of each \(Y\) in \(Q\). Use \(1-G_Y(0)\ge f(y)\). Integrating its remaining points relative to \(y\) now gives exactly the rightmost-root representation of \(b_n\), multiplied by \(\int_{D_-} f(y)\,dy=F_0/2\).

Thus \(p(t)e^{-F_0p(t)/2}\ge t\). For \(t\in[\rho/2,\rho)\) this bounds \(p(t)\) from above by a finite constant. In particular
\[
                       p(\rho)=\sum b_n\rho^n<\infty.               \tag{7}
\]
For any \(D,w\) as above the right side of (5) at \(\rho\) is at most \(|D|p(\rho)\). It follows by taking limits that (5) holds there, and \(Z_D(\rho,w)>0\).

## 3. The insertion weight at the endpoint

For finite \(D\), inclusion-exclusion and (5) give the Janossy density of the entire configuration \(E\) in \(D\) relative to \(dE=dy_1\cdots dy_n/n!\), summed over \(n\ge0\),
\[
             j_D(E)=\rho^{|E|} G(E)\, Z_D(\rho,G_E).
\]
A configuration of zero density has only zero-density extensions, up to null sets. Dividing \(j_D(E\cup\{x\})\) by \(j_D(E)\) therefore gives the finite-window insertion weight
\[
 \begin{split}
 \kappa_D(x,\eta)&=\rho\,G_{\eta\cap D}(x)\exp Q_D(x,\eta),\\
 Q_D(x,\eta)&=\sum_{n\ge1}\frac{\rho^n}{n!}
        \int_{D^n} c_n(Y)[1-G_Y(x)]\, G_Y(\eta\cap D)\,dY .
 \end{split}                                                        \tag{8}
\]
Here \(G_Y(\eta\cap D)=\prod_{z\in\eta\cap D}G_Y(z)\). For almost every \(x\in D\), \(\kappa_D/\rho\) is the density of the restriction of the reduced Palm law to \(D\), relative to the original restriction. This follows directly by distinguishing one point in the Janossy sum.

Define \(Q_\infty\) by replacing \(D\) with all of space in (8). Products of numbers in \([0,1]\) have well-defined limits. We prove that
\[
             \kappa(x,\eta)=\rho G_\eta(x)\exp Q_\infty(x,\eta)       \tag{9}
\]
is finite almost surely and satisfies (1). The key step is uniform integrability, since finite-window density identities alone can lose mass in a limit.

The reduced Palm law at \(x\) is the independent thinning with retention probability \(g(x-z)\) at \(z\). Indeed the factorial densities agree and both obey the same exponential bound. With \(V_D(Y)=\int_D[1-G_Y(z)]\,dz\), (5) and its first term give
\[
 \begin{split}
 \mathbb E\,G_Y(\eta\cap D)&\le e^{-\rho V_D(Y)},\\
 \mathbb E^{!x}G_Y(\eta\cap D)&\le
                  e^{\rho F_0-\rho V_D(Y)}.
 \end{split}                                                       \tag{10}
\]
The second bound uses \(w(z)=g(x-z)[1-G_Y(z)]\). Both bounds hold also for the full space by exhaustion.

Let \(x\) be uniform in \(D\). Under either the original or the corresponding reduced Palm law, (10) implies
\[
 \frac1{|D|}\int_D \mathbb E^{(\cdot)} Q_{D,>m}(x,\eta)\,dx
       \le \frac{e^{\rho F_0}}{e\rho}
                      \sum_{n>m} b_n\rho^n .                        \tag{11}
\]
Here the subscript keeps just cluster orders above \(m\). Indeed the \(x\)-integral introduces \(V_D(Y)\) and \(v e^{-\rho v}\le1/(e\rho)\). The remaining integral of \(c_n/n!\) on \(D^n\) is at most \(|D|b_n\). The same bound for \(\mathbb E Q_{\infty,>m}(0,\eta)\) follows by integrating the common translation of \(Y\) first. In particular \(Q_\infty\) is finite almost surely. Taking \(m=0\) under the Palm law in (11) proves that the averaged expectation under the original law of
\((\kappa_D/\rho)\log^+(\kappa_D/\rho)\)
is bounded uniformly in \(D\), since the logarithm is at most \(Q_D\) on the positive-density set.

To pass to the limit take \(D=[-L,L]^d\) and \(x=L U\) with \(U\) independent uniform on \([-1,1]^d\). By stationarity translate the root to zero, so the shifted domains \(D-x\) exhaust space almost surely. For every fixed \(n\), the integral in (8) converges by bounded convergence against the integrable weight \(c_n(Y)[1-G_Y(0)]\). Integrating the common translation of \(Y\) bounds its integral by \(n! b_n nF_0\), using \(1-G_Y(z)\le\sum_i f(y_i-z)\). The tails tend to zero in first mean uniformly by (7) and (11). Thus \(Q_{D-x}(0,\eta)\to Q_\infty(0,\eta)\) in first mean. The prefactor \(G_{\eta\cap(D-x)}(0)\) converges almost surely. The entropy estimate above upgrades convergence of the weights to \(L^1\) under the joint law of \(U,\eta\).

For any bounded local test of the translated configuration, its support lies inside \(D-x\) eventually for almost every \(U\). The finite-window Palm density identity applies there. On the other \(U\)'s both expectations are bounded in modulus by the test supremum after dividing the weight by \(\rho\). Taking the limit yields the Palm identity at the origin in translated coordinates. A monotone class argument and stationarity prove (1).

## 4. All orders and conditional Boltzmann laws

For a finite list \(X=(x_1,\ldots,x_n)\) iterate (1) to obtain the ordered factorial GNZ identity
\[
 \mathbb E\sum_{X\in\eta^n_{\ne}} F(X,\eta\setminus X)
       =\int d x_1\cdots d x_n\,
                  \mathbb E[F(X,\eta)\kappa_n(X,\eta)],
 \qquad
 \kappa_n=\prod_{i=1}^n
     \kappa(x_i,\eta\cup\{x_1,\ldots,x_{i-1}\}).                     \tag{12}
\]
A zero factor kills the product. The identity implies symmetry almost everywhere by uniqueness of densities. In the repulsive case the product explicitly telescopes to
\[
 \rho^n G(X)G_\eta(X)
 \exp\!\left(
   \sum_{k\ge1}\frac{\rho^k}{k!}\int
       c_k(Y)\,[1-G_Y(X)]\,G_Y(\eta)\,dY\right).
 \tag{13}
\]
The correction is bounded by the sum of the \(n\) single-point corrections, so it is finite for almost every list and configuration. This gives an explicit Hamiltonian with insertion energy \(-\log\kappa_n\) and \(+\infty\) for forbidden insertions.

For any bounded region \(A\) disintegrate by the exterior \(\xi\). In (12) take \(X\) inside \(A\) and require that the configuration after removing \(X\) be empty in \(A\). Testing also against arbitrary functions of the exterior gives the conditional law
\[
   \mathbb P(dX\mid\xi)=\frac{\kappa_{|X|}(X,\xi)}
      {1+\sum_{n\ge1}\int_{A^n}\kappa_n(Y,\xi)\,dY/n!}
                   \frac{dx_1\cdots dx_{|X|}}{|X|!},
         \qquad \kappa_0=1.                                        \tag{14}
\]
Indeed each conditional Janossy measure equals its displayed unnormalized measure times the conditional probability of the empty configuration. If this probability vanished on an exterior set of positive measure, (12) restricted to that set would force all finite counts there to have probability zero, contradicting local finiteness. The normalizer is therefore finite almost surely. Formula (14) uses measurable many-body energies and holds at almost every exterior, as in the GNZ formulation.

## Scope and source checks

In Kuna, Lebowitz and Speer, arXiv:math-ph/0612075v2, the product formula is (3.1) and the question is §7 item 2. In Frommer, arXiv:2506.08242v5, the product correlations are (2.4) and the small-activity GNZ result is Theorem 4.1, equation (4.5). His theorem supplies a specific Hamiltonian and an additional Kirkwood–Salsburg equation. Our claims use (1), (12) and (14). They do not require the same integral equation.

The above arguments do not decide the endpoint for every stable interaction with an attractive part. They do not impose quasilocality at exceptional boundaries or address moment-indeterminate data without a uniqueness assumption.
