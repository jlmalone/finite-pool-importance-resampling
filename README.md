# Finite-Pool Importance Resampling

This repository develops an exact finite-sample ordering theorem for
sampling-importance resampling (SIR).

**Start here:** [HANDOFF.md](HANDOFF.md) records the complete research state,
defensible claim, validation limits, venue strategy, likely referee objections,
and exact next-session sequence.

Let \(Q\) be a proposal distribution, let \(w>0\) be an integrable importance
weight, and define

\[
\Pi(dx)=\frac{w(x)}{Qw}Q(dx).
\]

Draw \(n\) independent candidates from \(Q\), then select one candidate with
probability proportional to its weight. If \(Q_n\) is the unconditional law of
the selected candidate, the manuscript proves

\[
G_1\le_{\mathrm{lr}}G_2\le_{\mathrm{lr}}\cdots
\le_{\mathrm{lr}}G_\Pi,
\]

where \(G_n\) is the selected-weight distribution. Equivalently, the selection
kernel is totally positive of order two in pool size and importance weight.
Consequently,

\[
\lVert Q_{n+1}-\Pi\rVert_{\mathrm{TV}}
<
\lVert Q_n-\Pi\rVert_{\mathrm{TV}}
\]

for every \(n\) whenever the weight is nonconstant. The convergence holds
under only strict positivity and a finite first moment.

## Why the result matters

SIR and self-normalized importance sampling are usually justified by
consistency, asymptotic expansions, or upper bounds. The result here is an
exact comparison of every consecutive finite pool size. It also gives:

- monotone contraction of the worst-case bounded SNIS bias;
- a signed monotone-bias theorem when the integrand's conditional mean is
  monotone in the importance weight;
- a TP2 extension to likelihood-ratio-ordered random pool sizes;
- an exact leave-one-out identity explaining the finite-pool mechanism.

## Repository map

- [finite_pool_importance_resampling.tex](finite_pool_importance_resampling.tex):
  manuscript source and complete proofs.
- [HANDOFF.md](HANDOFF.md): durable session closeout and publication path.
- [novelty_review.md](novelty_review.md): closest-result comparison, search
  record, and deliberately narrow novelty claim.
- [verification/proof_audit.md](verification/proof_audit.md): proof
  obligations, edge cases, and independent checks still required.
- [verification/two_point_exact.md](verification/two_point_exact.md): exact
  calculation showing why arbitrary-integrand bias monotonicity is impossible.
- [submission/arxiv_metadata.md](submission/arxiv_metadata.md): proposed
  preprint metadata.
- [ROADMAP.md](ROADMAP.md): bounded work needed before submission.

## Status

The theorem package has received a static line-by-line proof audit and a
targeted open-web novelty search. The mathematical claims do not depend on
simulation. Independent expert proof review and full database searches remain
required before submission. Novelty or publication is not certified.

The current recommended journal target, after those gates, is *Monte Carlo
Methods and Applications*. See [HANDOFF.md](HANDOFF.md) for the fit analysis
and fallback venues.

The repository intentionally does not track a PDF until the source has passed
an unconstrained LaTeX build and rendered-page inspection. The future build
gate is:

    latexmk -pdf -interaction=nonstopmode -halt-on-error finite_pool_importance_resampling.tex

## Scope boundaries

- The ordering is for the scalar importance-weight statistic. It does not
  impose an unrelated order on the full state space.
- Total variation concerns the unconditional marginal of one selected
  candidate, not the conditional random empirical measure or the joint law of
  repeated resamples.
- Individual SNIS biases need not be monotone for arbitrary integrands.
- No universal numerical contraction factor is claimed without additional
  overlap or tail assumptions.

## License

The manuscript and documentation are available under the Creative Commons
Attribution 4.0 International license. See [LICENSE](LICENSE).
