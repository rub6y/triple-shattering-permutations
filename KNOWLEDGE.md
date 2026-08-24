# Triple shattering permutation problem — knowledge base

Compact entry point for this project. For full derivations/proofs see
`measure.tex` (source) / `measure.pdf` (compiled). For the detailed,
chronological experiment history see `PermutationProblem/EXPERIMENTS_LOG.md`
and `PermutationProblem/theory_approach/THEORY_NOTES.md`.

## 1. The problem

For $\sigma_1,\ldots,\sigma_6 \in S_n$, let $T_n(\sigma_1,\ldots,\sigma_6)$ count
the 3-element subsets $\{x,y,z\}\subseteq[n]$ such that the 6 induced orderings
of $(x,y,z)$ (one per $\sigma_k$) are **pairwise distinct** — i.e. all 6
elements of $S_3$ are realized ("shattered"). Define
$$\mathfrak{S}(n) = \binom{n}{3}^{-1} \max_{\sigma_1,\ldots,\sigma_6} T_n(\sigma_1,\ldots,\sigma_6).$$

**Conjecture:** $\lim_{n\to\infty} \mathfrak{S}(n) = \tfrac12$.

- Upper bound $\le 1/2$: known.
- Lower bound going in: $482/975 \approx 0.4941$ (prior computer search + blow-up).
- **Current lower-bound witness found in this project: $J = 0.497493$** at
  resolution $M=1080$ (see §3).

Goal of the project: prove the lower bound is exactly $1/2$ too, i.e. close
the gap. Two fronts are being worked: a measure-theoretic reformulation +
theory (proof side), and computer search for better finite witnesses /
structural conjectures to feed the proof (empirical side).

## 2. Theory: the measure-theoretic reformulation (`measure.tex`)

Author: Bartłomiej Bychawski. Key results, in order:

1. **Reformulation (§1).** Let $\mathcal{A}$ = Borel probability measures on
   $[0,1]^6$ with all 6 one-dimensional marginals equal to Lebesgue measure
   $\lambda^1$ (a transportation polytope of 6 copies of $\lambda^1$).
   $\mathcal{A}$ is weak\*-compact (Riesz–Markov + Banach–Alaoglu). Define
   $\mathcal{J}\colon\mathcal{A}\to\mathbb{R}$, a symmetric cubic functional
   (trilinear form $\mathcal{J}(\mu,\mu,\mu)$) that integrates the indicator of
   "triple is shattered" against $\mu^{\otimes 3}$. **Theorem:**
   $\lim_{n\to\infty}\mathfrak{S}(n) = \sup_{\mu\in\mathcal{A}} \mathcal{J}(\mu)$.
   $\mathcal{J}$ is weak\*-continuous, so the sup is attained (compactness).
   This turns a discrete combinatorial limit into a continuous optimization
   problem over a compact space — amenable to calculus of variations,
   optimal-transport duality, and numerical search.

2. **Necessary condition for maximizers (§1).** If $\mu$ maximizes
   $\mathcal{J}$, then for all $\nu\in\mathcal{A}$: $\mathcal{J}(\mu,\mu,\nu)\le\mathcal{J}(\mu,\mu,\mu)$
   — $\mu$ also maximizes the *linear* functional $\nu\mapsto\int g_\mu\,d\nu$,
   which is exactly a multi-marginal optimal-transport problem. This gives a
   multi-marginal Kantorovich duality condition: potentials $u_1,\ldots,u_6$
   with $g_\mu(\mathbf z)\le\sum u_k(z_k)$ everywhere, equality $\mu$-a.e.
   $g_\mu$ (up to a constant) is exactly the Frank–Wolfe gradient used in the
   computer search (§5 below) — theory and code compute the same object.

3. **Pair-shattering warm-up (§2, solved case, $k=2$).** The analogous
   2-permutation problem has $\mathfrak{S}_2(n)=1$ for all $n\ge2$. Its unique
   measure-theoretic maximizer is the uniform measure on the anti-diagonal
   $\{x_1+x_2=1\}\subset[0,1]^2$ — the cube's central hyperplane. Uniqueness
   is proved directly (dichotomy argument: any two "incompatible" blocks waste
   mass). This yields a **stability theorem**: near-maximal $(\sigma_1,\sigma_2)$
   are close (in a discrete 1-Wasserstein / Kantorovich–Rubinstein metric) to
   $(\mathrm{id}, n{+}1{-}\mathrm{id})$. No effective/quantitative bound on
   the stability constant $\delta(\varepsilon)$ is known even in this easy case.

4. **Open conjecture for $k=6$ (§3, "closing remarks"):** the **codimension-1
   concentration conjecture** — every maximizer $\mu$ of $\mathcal{J}$ is
   supported on the central hyperplane $H=\{\sum_k x_k=3\}\subset[0,1]^6$.
   Strongly supported empirically (every near-optimal witness found lands
   exactly on the discretized $H$; PCA of unconstrained search shows the
   smallest covariance eigenvalue's eigenvector converges to the all-ones
   direction as $J$ approaches known bounds) but **unproven**. The $k=2$
   uniqueness proof does not generalize: for $k=2$ any two order-incompatible
   blocks are provably wasteful (binary dichotomy); for $k=6$ the relevant
   combinatorial object ($\mathcal{S}\subset (S_3)^6$) has no such simple
   dichotomy, and the naive symmetrization/reflection argument fails outright
   because the reflection through $H$ does not preserve $[0,1]^6$. The
   correct framework (multi-marginal OT duality, item 2 above) is real and is
   what the Frank-Wolfe/LP-oracle code already computes, but does not by
   itself force concentration on $H$ — extreme points of $\ge3$-marginal
   transportation polytopes aren't generally confined to a fixed low-dim set
   (unlike $N=2$, where they're automatically graphs of bijections). **Status:
   open**, flagged as the main proof gap.
   - Two other open questions in `measure.tex`: quantitative stability
     ($\delta \gg \varepsilon^c$?) even for the solved $k=2$ case; and the
     asymptotic rate of $\mathfrak{S}(n) - \tfrac12$.

5. **Discretization for computer search (§4-5).** Restrict $\mathcal{A}$ to
   measures supported on an $n$-resolution grid ($\mathcal{A}_n$); $\mathcal{J}_n\le\mathcal{J}$
   becomes a cubic polynomial optimization over a marginal-constrained
   ($6n$ linear equality constraints) nonnegative-orthant polytope. Solved via
   **Frank–Wolfe / conditional gradient**: gradient → LP oracle (assignment
   LP over a restricted candidate pool, since the full $n^6$ grid is
   intractable) → line search → iterate.

## 3. Best empirical results (lower-bound witnesses)

| J | resolution | method | notes |
|---|---|---|---|
| **0.497493** | M=1080 | depth-2 recursive blow-up seeded from an n=120 witness (`a_summary.txt`) | **current best**, `records.jsonl` opt=`a_summary-n120v2-recursion_depth2` |
| 0.497437 | n=120 | external witness, `a_summary.txt` | source of the above |
| 0.495195 | M=78 | depth-1 digit-recursion seed + hyperplane-preserving basin-hop | in-repo best; proven first-order stationary (LP-oracle test, §THEORY_NOTES) |
| 0.494310 | n=26 | "constraint-preserving" search, no closed form found | old in-repo record before recursion+basin_hop combo |
| 0.493628 | n=26 | `good_permutation.txt` (482/975), human/earlier-search baseline | seed for most later constructions |
| 0.257 | n=70 (d=3) | growing-gadget sphere construction, still rising | most promising *unproven-ceiling* theory construction; not yet plateaued |
| 0.2498 | n=60–100 (d=2) | growing-gadget circular construction, optimized | proven ceiling, falsified as competitive |
| ~0.22–0.2255 | — | torus reflection-pair family | proven dead end (exact reduction to 2-parameter problem) |
| 0.008–0.017 | any n | independent/pseudorandom permutations | negative control; theoretical floor $6!/6^6\approx0.0154$ |

Full numeric log: `records.jsonl` (196 entries). Raw witness data:
`a_summary.txt` (n=15..120 series, current best lineage),
`good_permutation.txt` (n=26 baseline, older lineage).

## 4. Methods tried — what worked, what didn't

- **Frank-Wolfe / LP-oracle** (`PermutationProblem/fw/`): exact first-order
  stationarity test. Confirmed the M=78 record has *zero* ascent direction
  in a 56k-point candidate pool — search was genuinely exhausted at that
  resolution; further gains there need non-local moves or larger $n$, not
  more search.
- **Block-swap / basin-hopping local search**: doesn't beat a cold/baseline
  seed on its own, but **warm-started from a recursion seed it produced the
  current in-repo record** (M=78, +0.0009 over the old n=26 record) — this
  combo (recursion seed → basin-hop refinement) is the one strategy proven
  to reliably improve on a baseline, and is also the mechanism behind the
  current best M=1080 result (recursion from the a_summary n=120 witness).
- **Recursive/blow-up construction alone** (`rec_AI.py`, base-3 digit
  expansion, provably stays exactly on $H$): converges but **plateaus below
  the pre-existing record** ($J_\infty\approx0.493998$) — a fixed self-similar
  gadget cannot climb toward $1/2$ by construction (generic IFS fact, see
  THEORY_NOTES §00). Only useful as a *warm-start seed*, not standalone.
- **Simulated annealing from cold/random hyperplane seeds** ("Track 1"):
  **regressed** — J got worse from n=26 to n=60 (0.494→0.323). Root causes:
  fixed step budget vs. growing search cost, and cold-starting near $J\approx0$
  instead of warm-starting from a good witness.
- **Particle swarm / population-based search**: beats exhaustive basin-hop
  under a small time budget at small n (n=26), but **loses** to it at n=78
  once measurement bugs (JIT warm-up, untimed baseline) were fixed. Crossover
  point between n=26 and n=78 not located.
- **Algebraic/reflection-pair families** (affine map + exact reversal per
  coordinate pair): proven dead end — collapses via symmetry to a 2-parameter
  equidistribution problem, caps ≈0.22–0.2485 regardless of tuning.
- **Symmetry / orbit-averaging**: true symmetry group of $\mathcal{J}$ is
  $S_6\times\mathbb{Z}_2$ (axis permutations + simultaneous all-axis
  reflection), order 1440 — *not* the full hyperoctahedral group (partial-axis
  reflection is not a symmetry). Orbit-averaging a good witness **hurts
  badly** ($J$ drops from 0.49 to 0.06–0.37) because $\mathcal{J}$ is cubic
  and non-concave — not a useful search heuristic, only a correctness check.
- **Growing-gadget convex-position construction** (order types / rotating
  directions on $S^{d-1}$, exploiting $|S_3|=6$): the one *theory-motivated*
  construction with a real, not-yet-plateaued upward trend ($d=2$: 0.2498
  ceiling, falsified; $d=3$: 0.257 and still rising). Needs a proper
  automated $d$-sweep (warm-starting $d{+}1$ from $d$) to know if it climbs
  to $1/2$ or plateaus below — not yet built.
- **Independence/decorrelation**: actively harmful, confirms all gains come
  from forcing correlation/concentration near $H$.
- **ML-guided search (`measurelib`, goal 2)**: a feature-based J-predictor
  (PCA eigenvalues + hyperplane residual + "ones-alignment") hits 5-fold CV
  $R^2=0.997$ predicting $J$ from structure alone -- an independent
  confirmation that distance from $H$ almost fully determines $J$. A
  move-scorer predicting a candidate move's $\Delta J$ needed the exact
  Frank-Wolfe gradient as a feature (local move descriptors alone scored
  $R^2<0$); used to bias (not replace) Metropolis proposals in
  `measurelib.search.anneal_guided`. With only a single-coordinate move,
  guided search beat plain search 16/16 seeds from a **random start** but
  collapsed identically to plain search when defending a **near-optimal**
  witness (that move isn't balance-preserving). Adding
  `two_coordinate_transfer` (MATH.md SS5's balance-preserving move,
  implemented for the measure setting) fixed peak-defense (final $J$ held
  at ~0.486-0.489 vs plain's ~0.04-0.05, residual exactly 0 throughout) but
  did not speed up cold-start climbing (balance-preserving candidates are
  rare until structure has already developed). Full write-up:
  `PermutationProblem/EXPERIMENTS_LOG.md` SS"Goal 2: ML-guided search".
- **Local-optima landscape survey + basin-value predictor** (2026-08-11):
  rigorized "isolated local maxima" (`scripts/survey_local_optima.py`,
  MATH.md SS6.1) — 100% pairwise-distinctness at both n=26 (41/41) and n=78
  (17/17) diverse starts, narrow basins (0/12 and 0/6 perturb-redescends
  return to the same optimum at 20 double-swaps). Retargeted the
  J-predictor onto this data (`scripts/train_basin_predictor.py`): label
  changed from "own J" to "basin value" (J of the local optimum a descent
  from a seed reaches), plus 4 new features (`ml_features.extract_v2`,
  notably a cheap O(n_samples) Monte-Carlo J estimate) aimed at the
  near-hyperplane regime where the old residual-dominated features
  saturate. Old features catastrophically fail cross-scale (leave-scale-out
  R²=-10.3 at n=80); the new ones fix it (R²=0.68-0.93 at every held-out
  scale tested, n=20..936). Full write-up: `PermutationProblem/EXPERIMENTS_LOG.md`
  §"Part B: rigorizing 'isolated local maxima' and retargeting the
  J-predictor".

## 5. Open threads / possible ways forward

Proof side:
- Prove (or disprove) the **codim-1 concentration conjecture**. The blocked
  approach is multi-marginal OT duality (needs extra structure specific to
  the shattering cost, e.g. showing optimal potentials force monotonicity
  summing to a constant). Restricting the variational problem to measures
  already supported on $H$ (still a valid, lower-dimensional instance of the
  same cubic-functional-over-marginal-polytope problem) is an open,
  untried angle.
- Quantitative stability bound for the (solved) $k=2$ case, as a template for
  $k=6$ once/if uniqueness is proven there.

Construction side:
- Build an automated $d$-sweep for the growing-gadget convex-position family
  ($d=2,3,4,\ldots$, warm-starting each from the previous $d$) to determine
  if $\sup_d J(\rho_d,\Theta_d)\to 1/2$ — the most promising open empirical
  question; currently only $d=2,3$ tested by hand.
- Vectorize `fw/hyperplane_search.py`'s `_candidate_moves` (currently pure
  Python, rebuilt every step — the actual bottleneck, not step count) to
  unblock depth-2+ recursion warm-starts beyond M=78/234.
- Test non-local (multi-coordinate, simultaneous) moves on current records —
  the LP-oracle stationarity check only rules out single-point/first-order
  local improvement.
- Isolate whether the recursion-seed's structure specifically helps, or
  whether basin-hop with a larger budget alone would match it (never
  ablated) — matters for correctly attributing gains before writing anything
  into `measure.tex`.
- Continue mining/pushing the `a_summary.txt` lineage (currently the best
  seed family, n up to 120) the way `good_permutation.txt` was mined.
- ML-guided search (SS4): test at records.jsonl's actual scale (M up to
  936) and head-to-head against `fw/`'s pipeline under an equal step
  budget -- everything so far is n<=50. Warm-start `anneal_guided` from a
  partial recursion seed (rather than pure random) to see if it closes the
  from-scratch gap (item 2 above) now that a balance-preserving move
  exists. The balance-move scorer's $R^2=0.67$ (vs 0.91-0.99 for the
  single-coordinate one) is unexplained -- genuine noise ceiling at that
  move's much smaller $\Delta J$ scale, or a fixable feature gap.

## 6. Project file map

- `KNOWLEDGE.md` — this file.
- `measure.tex` / `measure.pdf` — the theory paper (source of truth for all
  proofs/definitions). `measure_theoretic_reformulation_of_the_triple_shattering_permutations_problem.pdf`
  is an earlier/alternate compiled version.
- `records.jsonl` — canonical log of every witness found (n/M, J, provenance).
- `a_summary.txt`, `good_permutation.txt` — raw witness data (permutation
  tuples), the two seed lineages referenced throughout.
- `PermutationProblem/` — code + experiment history, its own git repo
  (remote `origin` already configured):
  - `EXPERIMENTS_LOG.md` — full chronological search/experiment write-ups
    (merged from 9 session notes).
  - `theory_approach/THEORY_NOTES.md` — theory-motivated construction
    write-ups (merged from 6 notes) + their `.py` scripts.
  - `fw/` — Frank-Wolfe/LP-oracle/objective/gradient/symmetry core library.
  - `measurelib/` — general-purpose measure/search library (goal 1's
    `anneal`, goal 2's `anneal_guided` + `ml_features.py`'s feature
    extractors); independent of `fw/` by design. `measurelib/tests/` has
    its own regression suite (cross-checked against `fw/`).
  - `scripts/` — experiment drivers (one script per search/analysis run),
    including `train_j_predictor.py`, `train_move_scorer.py`,
    `eval_guided_anneal.py` (goal 2).
  - `results/`, `plots/` — raw output data and figures, including trained
    models (`j_predictor.joblib`, `move_scorer.joblib`,
    `balance_move_scorer.joblib`).
  - `rec_AI.py`, `recurence.py` — the recursive/blow-up construction engine.
  - `tests/` — regression test for the shattering predicate.
