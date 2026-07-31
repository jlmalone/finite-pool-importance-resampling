# Novelty review

## Current assessment

The apparently new claim is narrow:

> For finite-pool sampling-importance resampling, the selected-weight kernel
> is TP2 in pool size and importance weight. Equivalently, consecutive
> selected-weight laws are ordered in monotone likelihood ratio. This implies
> strict total-variation contraction of the selected-candidate marginal to the
> target at every pool size under positivity, nondegeneracy, and a finite first
> moment.

No claim is made that SIR, the selected marginal, size-biased sampling,
self-normalized importance sampling, or generic improvement with pool size is
new.

## Closest results found

### Direct SIR error analysis

Øivind Skare, Erik Bølviken, and Lars Holden, “Improved
Sampling-Importance Resampling and Reduced Bias Importance Sampling,”
*Scandinavian Journal of Statistics* 30(4), 719–737 (2003),
<https://doi.org/10.1111/1467-9469.00360>.

This is the highest-risk precursor. It studies the finite-pool SIR marginal,
pointwise relative error, adjusted selection probabilities, and normalized
importance-sampling bias. The accessible descriptions do not expose a TP2,
likelihood-ratio, or consecutive total-variation theorem. The complete paper
must be reviewed manually before submission.

George Deligiannidis, Pierre E. Jacob, Alaa Khribch, and Guanyang Wang, “On
Importance Sampling and Independent Metropolis-Hastings with an Unbounded
Weight Function,” arXiv:2411.09514, version 3 (2026),
<https://arxiv.org/abs/2411.09514>.

This work gives modern bias asymptotics and an asymptotic total-variation
statement for the SIR-selected marginal. It explicitly notes the scarcity of
self-contained bias results. Its statements are rate and bound results, not an
exact finite-pool likelihood-ratio chain.

Kim-Hung Li, “Pool Size Selection for the Sampling/Importance Resampling
Algorithm,” *Statistica Sinica* 17, 895–907 (2007),
<https://www3.stat.sinica.edu.tw/statistica/j17n3/j17n34/j17n34.html>.

Li studies how the candidate-pool size must scale with the requested resample
size to control duplication. This differs from ordering the one-draw marginal
across consecutive pool sizes.

### Importance-weighted marginal distributions

Chris Cremer, Quaid Morris, and David Duvenaud, “Reinterpreting
Importance-Weighted Autoencoders,” arXiv:1704.02916 (2017),
<https://arxiv.org/abs/1704.02916>.

Justin Domke and Daniel Sheldon, “Importance Weighting and Variational
Inference,” *Advances in Neural Information Processing Systems* 31 (2018),
<https://proceedings.neurips.cc/paper/2018/hash/25db67c5657914454081c6a18e93d6dd-Abstract.html>.

These papers identify the same normalized-importance-sampling marginal and
connect it to importance-weighted variational inference and KL objectives.
They rule out a broad novelty claim about the marginal or generic refinement
with sample size. No TP2, monotone-likelihood-ratio, or consecutive
total-variation theorem was found in either paper.

Yuri Burda, Roger Grosse, and Ruslan Salakhutdinov, “Importance Weighted
Autoencoders,” arXiv:1509.00519 (2015),
<https://arxiv.org/abs/1509.00519>.

The importance-weighted evidence bound improves monotonically with the number
of samples. That is an augmented variational-objective result and must not be
presented as though it were the same as ordering the selected marginal.

### Size-biased order and stochastic-order foundations

Jim Pitman and Ngoc M. Tran, “Size-Biased Permutation of a Finite Sequence
with Independent and Identically Distributed Terms,” *Bernoulli* 21(4),
2484–2512 (2015), <https://doi.org/10.3150/14-BEJ652>.

The paper develops finite iid size-biased permutations, exponential-order
representations, and population limits. No ordering of the first pick by
candidate-pool size was found.

Samuel Karlin, *Total Positivity*, Stanford University Press (1968), and
Moshe Shaked and J. George Shanthikumar, *Stochastic Orders*, Springer (2007),
provide the standard TP2 and stochastic-order machinery. The composition and
order implications are standard; their application to the exact SIR kernel is
the proposed contribution.

## Search record

Search date: 31 July 2026.

Queries included combinations of:

- sampling importance resampling likelihood ratio;
- sampling importance resampling total variation pool size;
- normalized importance sampling distribution stochastic order;
- importance resampled marginal monotone;
- size-biased pick likelihood-ratio order sample size;
- TP2 size-biased sampling;
- the explicit density form \(n w E[1/(w+S)]\);
- the selected marginal in the IWAE and IWVI literature.

The search covered publisher pages, arXiv, journal metadata, accessible full
text, and citation descriptions. It did not cover every subscription database
or every non-English source.

## Residual novelty risks

1. Skare et al. may contain an equivalent finite-pool order under different
   notation in a proof or appendix not exposed by indexing.
2. A total-positivity specialist may recognize the kernel as an immediate
   instance of a named transform theorem.
3. A size-biased-permutation paper may state first-pick pool-size ordering as
   a lemma without using SIR terminology.
4. IWVI citation descendants may prove a stronger divergence monotonicity for
   the marginal, narrowing the statistical consequence even if TP2 remains new.
5. A referee may regard the TP2 calculation as too short unless the TV, SNIS,
   random-budget, and leave-one-out consequences are retained.

## Submission-safe wording

Use “we prove” for mathematical statements. Use “we have not found” and
“appears to be” for novelty. Do not use “the first” without completing the
remaining database and expert checks.
