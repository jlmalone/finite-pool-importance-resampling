# Static proof audit

## Assumptions

- \(Q\) is a probability measure on an arbitrary measurable space.
- \(w\) is measurable and \(0<w<\infty\) almost surely.
- \(\mu=E_Q[w]\) is finite.
- No variance, boundedness, density, or reciprocal-moment assumption is used.

Strict positivity ensures every finite-pool normalization is defined. The
nonconstant-weight assumption is invoked only for strict inequalities.

## Exact marginal density

Exchangeability reduces the selected marginal to candidate one:

\[
Q_n(A)=nE\left[1_A(X_1)\frac{W_1}{W_1+S_{n-1}}\right].
\]

Conditioning on \(X_1\) gives

\[
\frac{dQ_n}{dQ}(x)=n w(x)a_{n-1}(w(x)).
\]

This also verifies normalization of the proposed density.

## Likelihood-ratio step

The only differentiability is in the Laplace variable \(s>0\); exponential
damping makes the differentiated integrals finite. Under

\[
\nu_{n,s}(dt)\propto e^{-st}\phi(t)^{n-1}dt,
\]

the derivative is

\[
\frac{d}{ds}\frac{a_n(s)}{a_{n-1}(s)}
=-\operatorname{Cov}_{\nu_{n,s}}(T,\phi(T)).
\]

For independent \(T,T'\),

\[
2\operatorname{Cov}(T,\phi(T))
=E[(T-T')(\phi(T)-\phi(T'))]\le0,
\]

because the Laplace transform \(\phi\) is decreasing. Strictness as a function
of \(s\) follows because \(w>0\) makes \(\phi\) strictly decreasing and
\(\nu_{n,s}\) is nondegenerate.

## Strict total variation

The density ratio

\[
\ell_n(w)=\frac{dQ_n}{d\Pi}=n\mu a_{n-1}(w)
\]

is strictly decreasing in \(w\). Its positive Hahn set is therefore a lower
weight set. If \(W\) is nonconstant, this set and its complement have positive
mass because \(E_\Pi[\ell_n]=1\). The consecutive likelihood ratio is strictly
increasing across those regions, making the comparison strict on the Hahn set.

## First-moment-only convergence

For fixed \(s>0\),

\[
n a_{n-1}(s)=\int_0^\infty
e^{-su/n}\phi(u/n)^{n-1}\,du.
\]

The finite first moment gives \(\phi(t)=1-\mu t+o(t)\) near zero. On
\(u\le n\delta\), this supplies an integrable exponential envelope. On the
remaining region,

\[
n\int_\delta^\infty e^{-st}\phi(t)^{n-1}dt
\le \frac{n}{s}\phi(\delta)^{n-2},
\]

which tends to zero. Thus \(n a_{n-1}(s)\to1/\mu\). Scheffé's lemma then gives
total-variation convergence.

## Edge cases checked

- \(n=1\): \(Q_1=Q\) and \(a_0(s)=1/s\).
- Constant weights: every selected law equals the proposal and target;
  strictness is correctly excluded.
- Two-point weights: all order comparisons reduce to scalar inequalities.
- Discrete, continuous, and mixed laws: densities are relative to \(F\), so
  no Lebesgue density is assumed.
- Unbounded weights: the proof uses only \(E[W]<\infty\).
- Weights arbitrarily close to zero: fixed \(s>0\) keeps \(a_k(s)\) finite.

## Independent checks still required

- Verify every change of measure and strictness statement line by line.
- Check infinite-sum TP2 composition for random pool sizes.
- Search for a named total-positivity transform subsuming the kernel.
- Confirm bibliographic descriptions against complete papers.
- Build and visually inspect the manuscript after constrained mode ends.
