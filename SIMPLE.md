# A non-Gibbsian Kirkwood law with smooth attraction outside one hard core

The construction gives a negative example for PC-013632 with these properties.

* The target \(g\) vanishes on \([-1,1]\). For \(r>1\) it is smooth, nonincreasing, bounded between 1 and 16, and equal to 1 for \(r\ge7/4\). There are no other forbidden pair distances.
* The maximum intensity admitting the full Kirkwood hierarchy is exactly \(1/128\). At that intensity the process exists uniquely, and has no measurable GNZ insertion weight. A conditional expectation of a bounded continuous local observable also has an essential discontinuity on the support of the exterior law.
* Every smaller positive intensity has a GNZ kernel by [KIRKWOOD](KIRKWOOD.md) §1.

The interaction \(-\log g\) is stable, regular and lower regular. The local insertion bound here requires an admissible background. Frommer v5 (2.16) with unrestricted backgrounds fails because one can place arbitrarily many mutually forbidden points in one attractive shell. In any allowed insertion only the two nearest neighbors can contribute, each lowering the energy by at most \(\log16\). The negative part has a bounded decreasing integrable majorant on the positive half-line. The example concerns the hierarchy of **all** factorial densities \(\lambda^n\prod_{i<j}g(x_i-x_j)\). It makes no assertion that \(1/128\) is extremal under just two moment conditions.

## 1. Designing the two-gap convolution

Write \(A=1/8\) and \(\rho=A^2/2=1/128\). For \(a<b\), let \(L_{a,b}\) be a smooth increasing step, zero to the left of \(a\), one to the right of \(b\), strictly increasing in between, with \(L_{a,b}(a+b-s)=1-L_{a,b}(s)\). One choice is the normalized integral of \(\exp[-1/((s-a)(b-s))]\) on \((a,b)\), extended by constants. Set
\[
 w(s)= A-\frac A2 L_{15/32,17/32}(s)
             -\left(\frac A2-\rho\right)L_{5/8,3/4}(s),\quad
 \psi(t)=1_{\{1<t<2\}} w(t-1),\quad
 u(t)=\psi(t)+\rho\,1_{\{t\ge2\}},\quad
 g(r)=u(|r|)/\rho .
\]
All convolutions are on the positive half-line. Put \(h(s)=(\psi*\psi)(2+s)\). Then
\[
 \begin{array}{ll}
 0\le h(s)\le\rho & (s\ge0),\\
 h(s)=\rho & (17/32\le s\le5/8),\\
 h(s)<\rho & (0\le s<17/32),\\
 h(s)\le3\rho/4 & (s\ge15/16).
 \end{array}                                                       \tag{1}
\]
Indeed for \(0\le s\le15/16\), the two factors \(w(v)-A\) and \(w(s-v)-A\) cannot both be nonzero for \(0<v<s\). Therefore
\[
 h(s)=A^2s+2A\int_0^s[w(v)-A]\,dv,\qquad
 h'(s)=A[2w(s)-A].
\]
It increases strictly to \(s=17/32\), where symmetry of the first step gives \(h(17/32)=A^2/2\). It stays constant through \(5/8\) and then is nonincreasing through \(15/16\).

For \(s\ge15/16\), integrate over the larger argument \(v\) of the two factors and double by symmetry. This argument must be at least \(15/32\) and at most one. On the intervals \([15/32,17/32]\), \([17/32,3/4]\), and \([3/4,1]\), bound the integrand by \(A^2,A^2/2,A\rho\), respectively. The total is at most
\[
       2\left(\frac{A^2}{16}+\frac{7A^2}{64}
                       +\frac{A\rho}{4}\right)=\frac34\rho.
\]

## 2. Positivity and normalization of the gap density

Solve \(f=u-u*f\) by \(f=\sum_{n\ge1}(-1)^{n-1}u^{*n}\). The sum is locally finite by the hard core. Below two, \(f=\psi\). For \(2<t<3\) we have \(f(t)=\rho-h(t-2)\ge0\). In particular for
\[
        J=(2+17/32,2+5/8)
       \quad\text{we have}\quad f|_J=0,\qquad(f*f)|_J=\rho .         \tag{2}
\]
Put \(m=\int\psi<A\) and \(S(t)=1-\int_0^t f(v)\,dv\) for \(t\ge0\), with \(S=1\) below zero. For \(t\ge2\),
\[
              f(t)=\rho S(t-2)-(\psi*f)(t).                         \tag{3}
\]
For \(3<t<4\), the contribution from \(f\) below two in this convolution is \(h(t-2)\le3\rho/4\). All the remaining arguments of \(f\) lie in \([2,3]\) and cost at most \(m\rho\) after integration. As \(S(t-2)\ge1-m\),
\[
             0<\rho(1/4-2m)\le f(t)\le\rho S(t-2).
\]
Thus \(S(t)\ge1-m-2\rho>1/2\) through four.

Induct over further unit intervals. Suppose through \(k\ge4\) that \(0\le f(t)\le\rho S(t-2)\) for \(t\ge2\) and \(S(t)\ge S(t-2)/2>0\). For \(k<t\le k+1\) and \(1<y<2\), \(2<t-y\le k\), so the convolution in (3) lies between zero and \(m\rho S(t-4)\). Hence
\[
 0<\rho(1-2m)S(t-2)\le f(t)\le\rho S(t-2).
\]
Also \(S(t-2)-S(t)\le2\rho S(t-4)\le4\rho S(t-2)\), proving the induction. Pointwise inequalities for densities may ignore endpoints.

Thus \(f\) is nonnegative with integral at most one. Its Laplace transform is \(\widehat u/(1+\widehat u)\), where
\(\widehat u(s)=\widehat\psi(s)+\rho e^{-2s}/s\). Sending \(s\downarrow0\) gives total mass one and mean \(\lim_{s\downarrow0}(1-\widehat f(s))/s=1/\rho\). Local iteration gives the renewal density \(\sum_{j\ge1} f^{*j}=u\).

## 3. Exact Kirkwood law and the obstruction to deletion

Take the stationary renewal process with gap density \(f\). More explicitly, start with a point at zero and independent gaps in both directions, giving \(\xi=\{S_j:j\in\mathbb Z\}\) with \(S_0=0\). Write \(\theta_t\xi=\xi-t\). Average its translate \(\theta_t\xi\) against \(\rho\,dt\) for \(0<t<S_1\), then take expectation. This is a probability law by the mean gap. Translating by \(b>0\) changes this integral by the difference of integrals over \([S_1,S_1+b]\) and \([0,b]\), equal in expectation by reindexing at \(S_1\). Thus the law is stationary. Writing \(\eta\) for its sample, reindexing at each \(S_j\) gives
\[
       \mathbb E\sum_{x\in\eta}F(x,\theta_x\eta)
                      =\rho\int_{\mathbb R}\mathbb E F(s,\xi)\,ds.  \tag{4}
\]
Indeed, after reindexing the integration ranges of \(s=S_j-t\) become \([-S_{1-j},-S_{-j}]\), which partition the line.

For \(x_1<\cdots<x_n\) distinguish the first point by (4) and sum the densities over the possible numbers of successive gaps between selected points. Independence gives the ordered factorial density
\[
      \rho\prod_{i<n}u(x_{i+1}-x_i)
            =\rho^n\prod_{i<j}g(x_i-x_j).
\]
When every adjacent gap exceeds one, all nonadjacent factors are one. Otherwise both sides vanish. Symmetry covers all orders. The bounded local counts ensure uniqueness by finite inclusion-exclusion.

By (2) almost surely no consecutive pair in \(\eta\) has distance in \(J\). In the single-point GNZ equation use the test of \(x\in[0,1]\) and the remaining configuration having a consecutive gap in \(J\). Its integral against any insertion weight vanishes. The expectation of the sum over points after deletion equals \(\rho\int_J f*f=\rho^2|J|>0\) by (4). No such weight exists.

At any intensity \(\lambda\) realizing the hierarchy, compare ordered pairs of separation \(s\in J\) to such pairs containing an intervening point. They contain at most one by the hard core. Their respective intensities per starting position and separation are
\[
          \lambda^2,\qquad
          \lambda^3\int_0^s g(t)g(s-t)\,dt=\lambda^3/\rho ,
\]
using (2). Thus \(\lambda\le\rho\). Independent thinning preserves the hierarchy at every smaller intensity.

## 4. Essential discontinuity on the support of exterior configurations

Let \(D=(0,1/10)\). Denote the nearest exterior points on the left and right by \(l,r\) and set \(s=r-l\). The exterior event \(s\in J\) forces a point in \(D\) almost surely, since an empty gap of that length has probability zero. This event has positive probability by (4), taking the middle point in \(D\) and its consecutive gaps summing into \(J\). Thus finite empty-configuration energy also fails on an exterior event of positive probability.

For the stronger continuity obstruction take
\[
 l_0=-9/10,\qquad s_0=2+17/32,\qquad r_0=l_0+s_0.
\]
Let the limiting exterior consist of those two points with further successive gaps five in both directions. Every vague neighborhood of this exterior contains two sets of positive exterior probability, with nearest points arbitrarily close to \(l_0,r_0\).

* Take \(l>l_0\) and \(s<s_0\) close enough that \(s>2\). Since \(f(s)>0\), there is positive probability of these nearest points with an empty gap. The hard core forces \(D\) empty because every point in it is less than one from \(l\).
* Take \(l<l_0\) and \(s\in J\). There is a nonempty interval \(l+1<x<1/10\) with both \(x-l\) and \(r-x\) strictly between one and two. The two gap densities are positive there, so these exterior positions have positive probability. They force occupation of \(D\).

More precisely each neighborhood permits sufficiently small open intervals around any finite number of the prescribed further gaps. These intervals have positive gap probability by §2. Formula (4) with \(l\) distinguished then gives positive probability in both cases by integrating over open ranges of \(l,s\) and, in the second case, \(x\). The remaining points can be kept outside the compact set of the neighborhood by specifying sufficiently many of the further gaps. This proves that the limiting exterior belongs to the support.

Choose a continuous \(0\le k\le1\) equal to one on \(\overline D\) with support in \((-1/4,1/4)\). For both sets above the exterior misses that support. The conditional mean of the bounded continuous local observable \(\exp(-\int k\,d\eta)\) is respectively one and \(e^{-1}\). Hence no version of this conditional expectation is continuous at the stated exterior. The obstruction to GNZ in §3 holds even without imposing continuity. An arbitrary nonhereditary prescription allowing obligatory insertions and dispensing with GNZ is a different conditional-law convention.
