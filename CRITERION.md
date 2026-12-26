# Exact tests in terms of the prescribed Kirkwood data

Use the notation of [KIRKWOOD](KIRKWOOD.md). Gibbs means the existence of a nonnegative measurable GNZ insertion weight. This note covers both the attractive endpoint and general moment data. The criteria involve limits. They are not claimed to terminate after finitely many checks.

## 1. The stable case

Suppose \(G(Y)\le C^n\) almost everywhere for every list of length \(n\). For a bounded cube \(D\) and \(E\in D^n\) define
\[
 j_D(E)=\sum_{k=0}^\infty
            \frac{(-1)^k}{k!}\int_{D^k}\rho^{n+k}G(E,Y)\,dY .
 \tag{1}
\]
These are absolutely convergent with factorially small tails at fixed \(n,D\). Existence holds exactly when they are nonnegative almost everywhere, including \(n=0\), for every cube \(D_m=[-m,m)^d,\ m\ge1\). Indeed the inclusion-exclusion formula is necessary by the factorial density bound. In the other direction the densities against \(dE=dy_1\cdots dy_n/n!\), summed over \(n\), have mass one by the binomial formula. The same cancellation on restriction to smaller cubes gives consistency. Integrating the unwanted points back out gives the prescribed factorial densities. This constructs a unique stationary simple process.

Let \(Q=[0,1)^d\). With the above existence condition, define solely from \(\rho,g\)
\[
 e(c)=\sup_{m\ge1}\sum_{n\ge0}\frac1{n!}
     \int_Q dx\int_{D_m^n}
         [\,\rho^{-1}j_{D_m}(x,E)-c j_{D_m}(E)\,]_+\,d y_1\cdots dy_n.
 \tag{2}
\]
Then
\[
       \boxed{\text{GNZ holds}\quad\Longleftrightarrow\quad
                         \lim_{c\to\infty} e(c)=0 .}                \tag{3}
\]
In particular this checks both finite-window zeros of the denominator and loss of absolute continuity at infinity. For fixed \(m,c\), the \(n\)-tail also has factorial control from \(0\le j_D(E)\le(\rho C)^n\).

Here is the proof. On the product of \(Q\) and configuration space let \(\mu\) be the probability obtained by summing over distinguished points in \(Q\), removing the point and dividing by \(\rho\). Let \(\nu=dx|_Q\otimes\mathbb P\). At level \(m\) the quantity in the supremum equals the positive mass of the restricted signed measure \(\mu-c\nu\), by the two Janossy densities. As \(m\) increases the restricted sigma fields generate the entire sigma field. Their union approximates every event in \(\mu+\nu\) measure by the monotone class theorem. Thus \(e(c)=\sup_B(\mu(B)-c\nu(B))\). If \(\mu=w\nu+\mu_s\) is the Lebesgue decomposition,
\[
                         e(c)=\mu_s(1)+\int(w-c)_+\,d\nu .
\]
Its limit is exactly the singular mass. If this vanishes, \(\rho w\) gives the GNZ kernel on \(Q\), extended by translations of unit cubes. Conversely GNZ implies absolute continuity. The conditional laws follow by KIRKWOOD §4.

## 2. Location of the only possible exceptional density for stable data

If \(g=1\) almost everywhere, all intensities give Poisson laws. Otherwise stability implies the following dichotomy. Either no positive density is realized, or the set of realized densities is exactly \((0,\rho_*]\), with
\[
               \rho_* \le \frac{2\log C+1}
                                {\int_{\mathbb R^d}(g\log g-g+1)}.
\]
Indeed the integral is positive, and if any density is realized it is finite by the estimate in KIRKWOOD §1. Independent thinning gives downward closure. At a finite supremum use a countable sequence of realized densities increasing to it. The series (1) is continuous in the density at almost every argument, by the same factorial bounds on bounded density ranges. Nonnegativity passes to the supremum after excluding the union of the null sets for this sequence. This gives existence there. KIRKWOOD §1 proves GNZ everywhere below that point. Thus (3) need only be applied at the single endpoint, and KIRKWOOD §§2–3 already give a positive answer there in the repulsive case.

## 3. Without stability or moment determinacy

Here is a version using only finite arrays of count probabilities, applicable whenever the proposed factorial densities are locally integrable in every order. This is the usual assumption that all bounded-window factorial moments are finite. If a law is already specified, only the test (4) below is needed. Otherwise one can construct the numbers in the test by finite linear constraints on the correlation integrals.

Partition \(D_m\) into half-open dyadic cubes of side \(2^{-m}\), writing \(\mathcal P_m\) for these cells and \(q_m(n)\) for the probability of the vector \(n\) of their counts. If \(B\in\mathcal P_m\) lies in \(Q\), write \(\mathbf e_B\) for its unit vector. Put
\[
 e_m(c)=\sum_{\substack{B\in\mathcal P_m\\ B\subset Q}}\sum_n
       \left[\frac{n_B+1}{\rho}q_m(n+\mathbf e_B)
                         -c\,|B| q_m(n)\right]_+ .
 \tag{4}
\]
For any realization GNZ holds exactly when \(\lim_{c\to\infty}\sup_m e_m(c)=0\). Indeed the two terms before subtraction are the masses of the atom with distinguished location in \(B\) and remaining counts \(n\) for \(\mu\) and for \(c\nu\). The increasing partitions generate the product sigma field. The same proof as for (3) applies.

For clarity, the following approximation uses no unknown law in its input. At stage \(j\) let \(M_j\) be the prescribed ordinary moment of order \(j+1\) of the total in \(D_j\), obtained from orders up to \(j+1\) by the expansion of ordinary powers in falling factorials. Set \(N_j=\lceil 4j(1+M_j)\rceil\). Use a probability array for \(\mathcal P_j\) counts of total at most \(N_j\). Its implied coarser arrays are obtained by restriction and summing counts. Impose the following finite linear constraints.

* For every \(m\le j\) and every multi-index \(\alpha\) on \(\mathcal P_m\) of total \(1\le k\le j\), require the expectation of \(\prod_B(n_B)_{\alpha_B}\) to agree within \(1/j\) with the integral of \(r_k\) over the corresponding product of cells. Here \((n)_i=n(n-1)\cdots(n-i+1)\) and \(r_k\) denotes the prescribed factorial density of order \(k\).
* Require agreement within \(1/j\) for probabilities of every count atom on each \(\mathcal P_m\), \(m\le j\), and its translate by any grid vector in \(2^{-j}\mathbb Z^d\) with the translated window inside \(D_j\). It suffices to use atoms with total at most \(N_j\).

Any stationary realization supplies feasible arrays at every stage. Replace counts of total above \(N_j\) by the empty vector. The loss in each positive-order moment is at most \(M_j/N_j\), since its degree is at most \(j\). Each probability changes by at most that same bound when \(N_j\ge1\).

Conversely, take feasible arrays along any sequence of stages increasing to infinity. On each fixed coarser partition their marginals are tight by the first moments. Extract a diagonal subsequence. The limits are consistent, and every fixed factorial moment passes to the limit by the bound on the next higher total moment in that fixed window. Translation by any fixed dyadic vector preserves the limiting distributions by the second family of constraints. The consistent counts define a locally finite point process. Indeed in a fixed box its finitely many points can be followed down nested subcells with multiplicity. No mass can end ambiguously on a dyadic wall because the expected counts of shrinking neighborhoods of each wall tend to zero by the first moment. No two points can coincide because the expected number of ordered pairs in the same small cell tends to zero by local integrability of \(r_2\) and the vanishing Lebesgue measure of the diagonal. The dyadic rectangles give all factorial densities by uniqueness of measures. Stationarity under dyadic translations extends to all translations by continuity of translation in the vague topology. These arguments prove the equivalence with feasibility, and every realization arises as a limit of feasible arrays by truncating that law itself.

For unique stationary data every sequence of feasible arrays therefore converges on each fixed count atom to the same \(q_m(n)\). Thus (4) and the limit test depend only on the given factorial densities. Even without uniqueness one can test existence of a Gibbs realization as follows. Require some integer sequence \(c_k\ge1\) such that the finite programs remain feasible at every stage \(j\) upon adding
\[
                      e_m(c_k)\le 1/k+1/j
                         \quad(1\le k,m\le j).                     \tag{5}
\]
These inequalities are linear with auxiliary variables majorizing each positive part. A Gibbs law gives such \(c_k\) by (4), choosing the original defect at most \(1/k\). Truncating to the empty vector only drops positive Campbell mass on the removed tail. On any coarser partition the defect can increase by at most \(c_k\) times the removed probability, from the subtracted term. In this augmented program replace \(N_j\) by
\[
          \left\lceil4j(1+M_j)(1+\max_{k\le j}c_k)\right\rceil .
\]
The probability bound then makes the increase at most \(1/j\). Conversely a diagonal limit of the augmented arrays satisfies \(e_m(c_k)\le1/k\) for every \(m,k\), by Fatou on each sum of positive parts. This yields a Gibbs realization.

A corresponding test for existence of a law failing GNZ is to require a fixed rational \(\epsilon>0\) and for each integer \(k\ge1\) a level \(m_k\) and finite set of atoms in (4) whose **signed** sum at \(c=k\) is at least \(\epsilon\) in the limit. More explicitly impose the finite signed sums at least \(\epsilon-1/j\) for \(k\le j\) with \(m_k\le j\), using \(N_j=\lceil4j(1+M_j)(1+j+\rho^{-1})\rceil\). A nonzero singular mass gives such finite witnesses, by taking \(\epsilon\) strictly below it. Truncation loses at most \(M_j/(\rho N_j)\) in distinguished-point probability and \(jM_j/N_j\) in the subtracted probability term. These losses sum to less than \(1/j\). The converse follows by passing the finite signed sums to the limit. Thus possible ambiguity of the input law can be distinguished from nonexistence of a GNZ kernel for a particular law.

The distinction matters outside the growth assumptions. For example, let the random intensity of a homogeneous Poisson process be \(\rho e^{Z-1/2}\), where \(Z\) has density equal to the standard normal density times \(1+\epsilon\sin(2\pi Z)\), with \(|\epsilon|<1\). Gaussian integration gives \(\mathbb E e^{nZ}=e^{n^2/2}\) at every nonnegative integer \(n\), independently of \(\epsilon\). These stationary Cox processes all have the product hierarchy with constant \(g=e\), but different intensity distributions, recoverable from empirical densities in increasing boxes. Thus uniqueness for completely unrestricted \(g\) does not follow from the formal hierarchy alone.
