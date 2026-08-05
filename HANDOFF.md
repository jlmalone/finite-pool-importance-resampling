# Research handoff

Updated: 5 August 2026.

This file is the durable starting point for the next session. The public
repository is:

<https://github.com/jlmalone/finite-pool-importance-resampling>

The local canonical checkout is:

/Users/joseph.malone/IdeaProjects/finite-pool-importance-resampling

The canonical branch is master.

## Current result

Let \(Q\) be a proposal distribution, let \(w:\mathsf X\to(0,\infty)\) be
measurable with \(\mu=E_Q[w]<\infty\), and define

\[
\Pi(dx)=\frac{w(x)}{\mu}Q(dx).
\]

Given \(n\) iid candidates from \(Q\), select one with probability proportional
to its weight. Let \(Q_n\) be the unconditional selected-candidate law and
\(G_n\) its selected-weight law.

The manuscript proves:

1. The exact selected-weight density relative to the proposal-weight law is

   \[
   K(n,s)=nsE[(s+S_{n-1})^{-1}].
   \]

2. \(K\) is totally positive of order two in pool size and importance weight.

3. The selected-weight laws obey

   \[
   G_1\le_{\mathrm{lr}}G_2\le_{\mathrm{lr}}\cdots
   \le_{\mathrm{lr}}G_\Pi.
   \]

4. If the weight is nonconstant, then

   \[
   \lVert Q_{n+1}-\Pi\rVert_{\mathrm{TV}}
   <
   \lVert Q_n-\Pi\rVert_{\mathrm{TV}}
   \]

   for every \(n\).

5. \(Q_n\to\Pi\) in total variation under only positivity and a finite first
   moment.

6. The expected self-normalized importance-sampling estimator has a monotone
   signed bias whenever the conditional mean of its integrand is monotone in
   the importance weight.

7. The worst-case bias over \(0\le f\le1\) is exactly the total-variation
   distance and therefore contracts strictly.

8. The ordering extends to independent random pool sizes ordered in monotone
   likelihood ratio.

9. An exact leave-one-out identity gives an elementary finite-population
   explanation for ordinary stochastic monotonicity.

The manuscript source is
[finite_pool_importance_resampling.tex](finite_pool_importance_resampling.tex).

## What has been validated

- The proof was reconstructed from the exact marginal density.
- The TP2 step was checked through the Laplace-transform tilt and covariance
  derivative.
- The strict total-variation argument was checked using the lower-weight Hahn
  set and a strictly increasing consecutive likelihood ratio.
- The first-moment-only convergence argument was checked by a near-zero
  Laplace expansion, an exponential envelope, a vanishing tail, and Scheffé's
  lemma.
- Constant, two-point, discrete, continuous, mixed, unbounded, and
  near-zero-weight edge cases were considered.
- The two-point calculation shows why directional bias monotonicity cannot
  hold for arbitrary integrands.
- LaTeX environment counts, labels, cross-references, citation keys, and
  whitespace were checked statically.

These checks are internal static validation. They are not independent peer
review and do not certify the theorem or novelty.

## What remains unverified

These gates are mandatory before calling the manuscript submission-ready:

1. **Independent proof review.** A probability or stochastic-orders
   specialist should audit the TP2 covariance step, strict total-variation
   step, and random-pool composition theorem.
2. **Complete precursor review.** Read Skare, Bølviken, and Holden (2003)
   completely, including proofs and appendices.
3. **Database novelty search.** Search MathSciNet, zbMATH, Scopus, and Web of
   Science using both SIR terminology and the explicit kernel.
4. **Citation graph search.** Search backward and forward from Skare et al.,
   Pitman and Tran, Cremer et al., Domke and Sheldon, and the recent
   Deligiannidis et al. paper.
5. **Build and visual inspection.** Compile the TeX, inspect every rendered
   page, and repair overfull boxes, equation breaks, references, and metadata.
6. **Submission metadata.** Add the required author, affiliation, contact,
   declarations, and any venue-specific statements at submission time.

Do not turn silence from one search engine into a novelty certificate.

## Defensible novelty claim

Use this claim until independent review justifies anything stronger:

> The finite-pool SIR selected-weight kernel is TP2 in pool size and
> importance weight. Consequently, consecutive selected-weight laws are
> monotone-likelihood-ratio ordered, and the full one-draw selected marginal
> contracts strictly in total variation at every pool size under positivity,
> nondegeneracy, and a finite first moment.

Do not claim that SIR, the selected marginal, normalized importance sampling,
size-biased sampling, or generic improvement with pool size is new. IWAE and
IWVI papers already discuss the same selected marginal and sample-size
improvement through variational or KL formulations.

The detailed search record and residual risks are in
[novelty_review.md](novelty_review.md).

## Likely referee attacks

### “This is an immediate consequence of standard total positivity.”

The general TP2 machinery is standard. The manuscript must make clear that the
proposed contribution is the exact SIR kernel calculation and its statistical
consequences. The database search must still rule out an already-recorded
specialization.

### “Likelihood-ratio order of the weight is not an order on the state.”

Correct. The paper claims likelihood-ratio order only for the scalar weight.
The full-state conclusion is total-variation contraction, derived from the
single-crossing density ratio.

### “The strict TV step follows only nonstrictly.”

The proof uses more than the standard LR-to-stochastic-order implication. The
positive Hahn set is a nontrivial lower-weight set, and the consecutive density
ratio is strictly increasing across that set and its complement.

### “The first-moment assumption is too weak for expectation convergence.”

The proof does not exchange expectations of \(n/(s+S_{n-1})\) using uniform
integrability. It uses the Laplace representation, local exponential
domination, and a separately vanishing tail.

### “The SNIS result claims too much.”

Directional monotonicity requires the conditional mean
\(E[f(X)\mid w(X)=s]\) to be monotone in \(s\). Without that condition, only
the worst-case bounded bias is claimed to contract.

### “Multiple resamples are dependent.”

The theorem concerns the unconditional marginal of one selected candidate.
It does not claim independence or joint-law monotonicity for several resamples
from a shared pool.

## Recommended publication route

### 1. Preprint

After proof, novelty, and render gates pass:

- primary arXiv category: stat.CO;
- proposed cross-list: math.PR;
- use the cautious novelty wording above;
- upload only the manuscript source and required submission assets.

The draft metadata is in
[submission/arxiv_metadata.md](submission/arxiv_metadata.md).

### 2. First journal target

**Monte Carlo Methods and Applications** is the best current fit. Its official
scope expressly covers original research on the theory and applications of
Monte Carlo methods. The journal states that its 2026 volume is open access
under CC BY 4.0 through Subscribe to Open, with no publication costs for
authors.

Official journal page:
<https://www.degruyterbrill.com/journal/key/mcma/html?lang=en>

Before submission:

- adapt the manuscript to the journal instructions;
- confirm current reference and source-file requirements;
- foreground the Monte Carlo interpretation and exact finite-sample nature;
- retain the complete proof rather than relying on computation;
- ask an independent specialist whether the contribution clears the journal's
  significance bar.

### 3. Alternatives

**Statistics & Probability Letters** is a strong fallback if the paper is
compressed to its central TP2 and strict-TV results. Its official scope fits
concise new theoretical results, but it limits articles to six journal pages,
including references and figures.

Official journal page:
<https://www.sciencedirect.com/journal/statistics-and-probability-letters>

**Electronic Communications in Probability** is a possible probability-facing
route if the finished paper is short and the exposition emphasizes the
size-biased and stochastic-order structure. It is a less direct fit for the
SNIS application than the Monte Carlo journal.

## Exact next-session sequence

Do these steps in order:

1. Read this handoff, the manuscript, the proof audit, and the novelty review.
2. Obtain one independent proof audit before extending the theorem.
3. Complete the Skare paper review and the four-database novelty search.
4. Update novelty_review.md with exact theorem and page matches, including
   negative findings without overstating them.
5. Run the LaTeX gate:

       latexmk -pdf -interaction=nonstopmode -halt-on-error finite_pool_importance_resampling.tex

6. Inspect the generated PDF page by page and record the page count.
7. Decide whether the current length fits the first journal target. If not,
   move auxiliary material to an appendix rather than weakening proofs.
8. Add submission-specific metadata and formatting.
9. Post the preprint only after proof and novelty gates pass.
10. Submit to the selected journal and record the exact submission state.

## Optional strengthening after the core is secure

Only pursue these after the mandatory gates:

- quantitative contraction bounds under bounded or moment-controlled weights;
- equality and strictness characterization for random pool-size families;
- divergence consequences beyond total variation;
- a closed-form analytic example for exposition;
- comparison with without-replacement, residual, stratified, and systematic
  resampling;
- a counterexample showing that a stronger tempting order fails.

The most valuable strengthening is a sharp quantitative bound with transparent
weight-overlap assumptions. The least valuable is adding simulations that only
illustrate a theorem already proved exactly.

## Definition of done

The project is ready for submission only when:

- the manuscript compiles reproducibly;
- the PDF has passed visual inspection;
- an independent expert has found no proof gap;
- the complete closest papers have been checked;
- database and citation-graph searches have been recorded;
- the novelty claim remains defensible after those searches;
- submission metadata and journal formatting are complete;
- the public repository truthfully distinguishes proven mathematics from
  independent validation and publication status.

Until then, the repository is a polished public research package and a
submission candidate, not a certified novel publication.
