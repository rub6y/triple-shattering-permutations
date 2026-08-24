# Mathematical structure of the problem

This document records the mathematical knowledge derived while attacking the M-point,
6-coordinate maximization of J. It is self-contained; `core.py` implements the exact
fitness, `balanced_search.py` the winning optimizer.

---

## 1. Problem statement

We have **M points**, each with a value in each of **6 coordinates**. Only the *relative
order* of points within each coordinate matters, so the data is equivalently **6 linear
orders (permutations) π₁,…,π₆ of the M points**.

For an ordered triple of distinct points (x₁,x₂,x₃), each coordinate induces one of the
**6 orderings of S₃**. The triple is **GOOD** iff, across the 6 coordinates, **all 6
orderings of S₃ are realized** (a bijection {coordinates} → S₃).

**Objective:** maximize
    J = (# good ordered triples) / M³ .
Equivalently maximize the number `g` of good *unordered* triples (good is invariant under
permuting x₁,x₂,x₃, so ordered = 6 × unordered); J = 6·g / M³. For M=26, C(26,3)=2600.

---

## 2. Exact-fitness identities (used in `core.py`)

- **3-point symmetry (exact 6× speedup).** GOOD is invariant under all 6 permutations of
  the three points (permuting them relabels every coordinate's ordering by one fixed
  bijection on the 6 orderings, preserving both "all 6 distinct" and the prefix cutoff).
  Hence J = 6·C_good/M³ with C_good = # good unordered triples i<j<k.
- **O(M²) incrementality.** Moving one point changes only triples containing it, so its
  good-triple contribution recomputes in O(M²); moving two points uses the touching-set
  count c1(a)+c1(b)−c2(a,b). This makes local search cheap and exact (integer counts).

---

## 3. Connection to the literature

This is the **density version of 3-scrambling / 3-mixing (suitable) sets of
permutations** (Dushnik–Spencer 1950; Spencer 1971; Füredi; Radhakrishnan 2003). A family
is 3-scrambling if every triple appears in all 6 orders in *some* permutation. Here the
family size is fixed at the minimum r = 6 = |S₃|, and we maximize the **fraction** of
triples fully scrambled. Since a fully-scrambling family of size 6 cannot exist for large
M (minimum size grows like log log M), the max fraction J* is a nontrivial extremal
constant with no known closed form.

Random baseline: 3 independent orders make a fixed triple good with probability
6!/6⁶ = 720/46656 ≈ 0.01543.

---

## 4. The balance structure (the key to everything)

### 4.1 Necessary condition
Among the 6 orderings of S₃, exactly 3 have a<b and 3 have b<a. Therefore:

> **A triple is good ⟹ each of its 3 pairs is split exactly 3–3 across the 6 coordinates.**

A pair that is *not* 3–3 lies in **zero** good triples. So maximizing good triples pushes
the configuration onto the **balanced manifold**: the set of configurations in which
**every pair of points is split exactly 3–3**. This is an *equality* (rigidity)
constraint — which is why the optima are isolated, sharp peaks and why generic optimizers
(PSO/GA in ℝ^{6M}, reinsertion, 2/3-opt) leave the manifold and stall at the generic
~0.48 basins.

S1 (the hand-crafted baseline, g=1446, J=0.493628) is a **perfect balanced design**: all
2600 of its triples are balanced.

### 4.2 A sufficient construction (and why it's weak)
If the 6 coordinates are **3 permutations plus their 3 reverses** (π₁,π₂,π₃,π₁ᴿ,π₂ᴿ,π₃ᴿ),
then every pair is automatically 3–3 (a perm and its reverse split each pair oppositely).
So the **reverse family** ⊂ balanced manifold. But it is a *poor* subfamily:

> **In the reverse family, good ⟺ π₁,π₂,π₃ assign the triple 3 distinct medians** (each of
> a,b,c is the median under exactly one of π₁,π₂,π₃), because reversing preserves the
> median. Verified: J = 6·(#distinct-median triples)/M³ exactly.

Optimizing the 3 permutations for distinct-median triples caps at **J ≈ 0.248** — far
below S1. So S1 achieves all-pairs-3–3 via a **non-reverse** structure that is
dramatically better. The reverse family is not where the optimum lives.

### 4.3 The median characterization (theorem)
Reversing an ordering preserves a triple's **median**, and the 6 orderings pair into 3
reverse-classes indexed by *which point is the median*. So:

> **A triple is good ⟹ each of its 3 points is the median in exactly 2 of the 6
> coordinates ("median-balanced").** Hence g ≤ (# median-balanced triples) for every
> configuration.

**Theorem (verified across the entire balanced manifold).** For *every* all-pairs-3–3
configuration — from the optimum (g=1446) down to poor ones (g=527, reached by long
neutral walks) — **good == median_balanced exactly** (slack 0). So on the balanced
manifold the two conditions coincide, and the problem reduces to

> **maximize the number of median-balanced triples, subject to all-pairs-3–3.**

(The identity is specific to balanced configs: over *general* configs, median-balanced can
reach ≥1508 while good stays 0–517, because the extra "reverse within each median-class"
requirement fails when pairs are unbalanced.)

---

## 5. The balance-preserving move (operational key)

The move that keeps the search on the manifold:

> Pick a pair (a,b) that is **adjacent** (consecutive in rank) in some coordinate d where
> a<b, and adjacent in some coordinate e where b<a; **swap a,b in both d and e**.

Adjacency ⇒ the swap flips *only* the (a,b) order in d and e (no other pair changes), so
|{coords: a<b}| stays 3 for **every** pair — balance is invariant — while the sign-pattern
of (a,b) across coordinates changes, altering which triples are good. Larger balance-
preserving moves: k-point blocks (k points consecutive in two coordinates, reassigned so
their C(k,2) pairs stay 3–3). Simulated annealing / tabu over these moves, **started from
S1**, climbs g: 1446 → **1448** (J = 0.494310).

---

## 6. Geometry of the balanced manifold

- **Connected & explorable.** Neutral random walks (accepting every balance-preserving
  move) reach sign-distance ≈ 0.5 from S1 (about half of all pair·coordinate signs
  flipped).
- **Good optima are distributed, not collapsed.** Quick descents from *far* points still
  reach g ≈ 1336–1412 — nowhere near the random level (~40) — indicating the manifold
  hosts *many* good local optima spread out, not a single peak at S1. (Whether a thorough
  search of a far region can match/exceed 1448 is under active investigation; the naive
  "descent gets worse with distance" is expected purely from the exponential growth of the
  space and is *not* evidence of a unique optimum.)

### 6.1 Rigorous local-maxima survey (n=26)

`scripts/survey_local_optima.py` makes the above quantitative. Definition used: a
configuration is a local maximum iff `hill_climb_hyperplane` (§5's move) cannot improve
it. 41 diverse on-hyperplane starts (20 cold `hyperplane_seed` random, 20 S1 perturbed by
5-80 double-swaps, 1 exact S1), each descended via `basin_hop_hyperplane` (n_restarts=15),
then canonicalized modulo the true symmetry group G=S6×Z2 (`fw/symmetry.py`) **and** row
relabeling (J is invariant under both). Distance between two optima is the discrete
1-Wasserstein/Kantorovich-Rubinstein metric (min-cost row assignment, minimized again over
G) — the same metric measure.tex SS2 uses for the solved k=2 stability theorem.

Results (`results/local_optima_survey_n26.json`):
- **41/41 starts converged to 41 pairwise-distinct local optima** — every single descent,
  including from S1 itself perturbed by only 5 double-swaps, landed on a genuinely
  different configuration (nonzero Wasserstein distance, confirmed not a canonicalization
  artifact). This is the rigorous form of "isolated local maxima": at this move set and
  starting-point diversity, distinctness rate is 100%, not an occasional collision.
  Zero collisions in the 41-start batch.
- **J spread is wide and continuous-looking**, not clustered near one value: 6 optima tie
  exactly at J=0.493628 (S1's own value) despite being pairwise nonzero-distance
  (0.043-0.18 in the normalized metric — genuinely different point clouds, not
  relabelings), then a long tail down to J=0.286755. No gap/plateau structure was evident
  in this sample.
- **Basins are narrow.** Perturbing a top-10 optimum by 3 double-swaps and redescending
  returns to the *same* optimum only 17-50% of the time; at 8 swaps that drops to 0-17%;
  at 20 swaps it is 0/12 every time, for every optimum tested. So a local optimum's basin
  is escaped by a handful of hyperplane-preserving moves almost always — consistent with
  "isolated" in the strong sense (small basin of attraction), not just "distinct".

Caveat: this used `basin_hop_hyperplane`'s cheap default local search (n_restarts=15), not
the specialized SA/tabu combo that found the actual g=1448 record, so the survey's own
best (g=1446=S1) is not itself the record — the point is the *distinctness and basin-size*
statistics, which are search-method-robust findings about the landscape, not a records
attempt.

**Cross-scale confirmation at n=78** (`--n 78`, smaller batch: 17 starts, n_restarts=8,
top-6 basin probe — n=78's basin-hop is ~40x slower per start, the flagged
`_candidate_moves` bottleneck, so this trades sample size for a first look at a second
scale): **17/17 distinct optima again** (100% distinctness, same as n=26 — not a small-n
artifact). Unlike n=26, the top 8 optima don't exact-tie: they form a tight cluster in
[0.49502, 0.49516] (all pairwise-distinct, distance 0.015-0.043), then a gap to 0.464393,
then a second cluster at 0.29-0.33 (the cold-start-sourced optima) — a visible two-cluster
structure (near-warm-seed vs. cold-random) not obvious from n=26 alone. Basin narrowness
reproduces exactly: return-fraction 0.33-0.83 at 3 swaps, 0-0.33 at 8 swaps, **0/6 at every
optimum at 20 swaps** — identical qualitative pattern to n=26. Conclusion: the isolated-
local-maxima structure is not an n=26 artifact; it holds at n=78 with the same basin-size
scale (in move-count terms, not just proportionally). Raw data:
`results/local_optima_survey_n78.json`.

---

## 7. Bounds

- **Heuristic ceiling J\* ≤ ½** (reverse-pair / reversal-budget argument): pairing the 6
  orders into 3 reverse-pairs, realizing an order and its reverse in one triple needs two
  coordinates acting as reversals on it; the global reversal budget caps this. Flag-algebra
  certifiable; true value plausibly in [0.494, 0.5).
- **Local 4-point bound is trivial.** Each triple lies in (M−3) four-point subsets, giving
  g ≤ C(M,3)/4 · g₄ where g₄ = max good triples in a 4-subset. But a 4-point balanced
  sub-config can have all 4 triples good (g₄=4), so the bound is 2600 (useless). A tight
  bound needs higher-degree flag algebras (SDP), which requires a solver not present here.
- **Median bound is loose** for max good (max median_balanced over *all* configs ≥ 1508,
  but those are non-balanced hence non-good).

---

## 8. Constructions and larger M

- **Recurrence (self-similar).** child = q·parent + offset, offsets a q×6 table whose
  columns are permutations. For q=3 the generator whose 6 columns are the 6 elements of S₃
  (S1's generator) is **optimal among all 6⁶ = 46656 q=3 generators** (exhaustively
  checked): it gives J = 0.49396 (M=78) → 0.49399 (M=234), a monotone increasing sequence.
- **The base carries the density.** Built from a single origin point the pure generator's
  fixed point is only ≈ 0.25; S1's 0.4936 comes almost entirely from its specific 26-point
  base design.
- **q ≥ 4 beats q=3.** Optimizing 4/5/6-child generators on the S1 base gives J ≈ 0.4942
  (q=6: 0.494219) — above the q=3 limit, consistent with J* ≈ 0.4942–0.5. Records saved
  for M=104 and M=936.
- **Blow-up.** Lexicographically blowing up a better small seed beats S1's family forever;
  the finite-M penalty means a 26-subset of a 0.4942-density blow-up only reaches S1's
  0.4936 (the one-child-per-parent subset reproduces S1 exactly).

---

## 9. Results

| configuration | g | J |
|---|---|---|
| S1 baseline (M=26) | 1446 | 0.493628 |
| **best found (M=26)** | **1448** | **0.494310** |
| q=3 recurrence limit | — | 0.49399 |
| q=6 generator (M≥156) | — | 0.494219 |
| upper bound (heuristic) | — | ≤ 0.5 |

`records.jsonl` holds every distinct configuration with J > baseline (config + native
`perms` + seed), all verifiable via `optimize.py --verify`.

---

## 10. Open problems

1. **Is g = 1448 the M=26 maximum?** Eight independent search methods (SA, tabu,
   exhaustive single-pair local max, 3-point/k-block, diverse & reverse-family starts,
   path-relinking) all converge to 1448 from S1, but a *rigorous* proof needs a flag-
   algebra SDP.
2. **From-scratch optimization.** Can a method reach baseline (g=1446) from a *random*
   balanced design (using only the balance/median knowledge, not seeded from S1)? Current
   from-scratch methods reach only ~900–1410 — a genuine gap and the clearest remaining
   room for methodological improvement. A **memetic PSO on the constrained manifold** (all
   particles balanced, good-count-greedy local search + swarm information sharing) is the
   candidate.
3. **Are there good optima far from S1 that match or beat 1448?** §6.1's survey confirms
   the manifold is thick with pairwise-distinct, narrow-basin local optima (41/41 distinct
   from 41 diverse starts at n=26), but with `basin_hop_hyperplane`'s cheap default search
   the best found still topped out at S1's own value (0.493628) — no far optimum beat 1448
   yet. Whether one exists (findable with a stronger local search per optimum, or only
   visible at larger n) is still open; a thorough per-region search with the SA/tabu combo
   that found 1448, or extending the survey to n=78, is the next test.
4. **Exact value of J\*** (asymptotic) — between the construction limit ≈ 0.4942 and ½.
