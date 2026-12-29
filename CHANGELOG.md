# Changelog — Mamut2026

All notable changes to the Mamut2026 collection are recorded here. The family
follows the MAMUT-routing benchmark-as-contract rules: an instance's numerical
content never changes silently, and a BKS is replaced only by a strictly better
validated solution.

## [Unreleased]

### Changed

- **6 static MonoCost improvements by Yihao WANG (6 CVRP)** (2026-12-29). Refined existing assignments from `9df8f842f084` using capacity-constrained route exchanges and local search. The original credits are preserved in each record. All candidates passed the Python reference backend of mamut-routing-lib 0.13.0 and a separate exact rational replay.

- **One more BKS from the AIR-HGS study** (pull request #6, 2026-12-18):
  `mamut-madrid-n586-k18-par`, `fastest`, 81 850.762 → 81 846.311 s
  (−0.005 %, 18 routes). The solution comes from a one-seed check of the
  study on a laptop (2026-12-09, `2.4 n` seconds per run), which set LKH-3
  beside the study's two solvers on six instances of this family; it was
  found by the study's hybrid genetic search without route decomposition, and
  replaces a solution of the same study (pull request #5). For this
  submission every solution file of the study on a published instance was
  priced again under edition `r1` with mamut-routing-lib 0.13.0
  (`binary64-exact-v1`): 4 179 solutions over 257 instance–metric pairs, all
  feasible, the 30 instances above n = 1000 included (their matrices were
  rebuilt from the road graphs and checked against their pins). One is
  strictly better at the collection's three-decimal precision. On 30 other
  instances the study holds a different solution with the stored cost at
  three decimals, whose exact binary64 sum is lower by 10⁻¹⁴ to 10⁻¹¹; these
  are not submitted. The before/after row is
  `campaigns/2026-12-air-hgs-study/improvements.csv`.

- **BKS contribution from the AIR-HGS study** (pull request #5, 2026-11-23):
  169 `MonoCost` BKS replaced by strictly better validated solutions, 48
  `euclidean`, 61 `shortest` and 60 `fastest`, on 70 bases from n = 138 to
  n = 4000. They are by-products of a solver study, not of a BKS campaign.
  AIR-HGS is a hybrid genetic search with asynchronous route decomposition.
  167 solutions come from the first stage of its evaluation (2026-10-20 → 28,
  on the same 100-core lab VM): the 80 bases with n ≥ 200, 3 seeds and
  `2.4 n` seconds per run, with five solver configurations on `shortest` and
  `fastest` and four on `euclidean`, 3 360 runs. The other 2 come from an
  earlier study of `0.2 n`-second runs on a laptop. 145 of the new BKS were
  found with the route decomposition on, 22 by the same code without it and
  2 by PyVRP 0.14.1 ILS. Median change −0.12 % (−0.09 % `euclidean`, −0.14 %
  `shortest`, −0.12 % `fastest`), largest −0.70 % (`mamut-budapest-n614-k22-hyb`,
  `shortest`); 29 solutions use fewer routes and none uses more. They replace
  137 campaign-2 solutions, 28 campaign-3 solutions (14 `shortest`, 13
  `fastest`, 1 `euclidean`) and 4 first-pass solutions. On 29 further
  instances the best run of the study ties the stored BKS at the exact decimal
  cost, and the incumbent stays; the other 161 BKS are byte-identical. Stored
  with mamut-routing-lib 0.12.0 (`check_solution`, exact decimal costs,
  `save_bks_if_improved`) and re-validated by an independent plain-Python
  recomputation from the raw matrices. The before/after table is
  `campaigns/2026-11-air-hgs-study/improvements.csv`. README figures
  recomputed and unchanged: `shortest`/`euclidean` median ratio 1.360 and
  range 1.094–2.071, median 35 routes per metric, route counts 7–509, largest
  single-route share 28 %. The route geometries of the 121 changed `shortest`
  and `fastest` BKS are not rebuilt here: their arc count becomes 139 403
  (was 139 432), and the README's geometry figures describe the previous
  solutions until the next publication rebuilds them.

- **External BKS contribution** (pull request #2 by Touko Ursin, merged
  2026-10-19): three `MonoCost` BKS replaced by strictly better validated
  solutions. `mamut-luxembourg-n206-k65-poi`, by exact-route SCIP incumbent
  polishing: `fastest` 99 796.098 → 99 731.528 s (−0.065 %) and `shortest`
  2 235 320.058 → 2 232 750.057 m (−0.115 %), both 66 → 65 routes, the base's
  `k`. `mamut-casablanca-n572-k191-poi`, by capacity-three route pricing and a
  restricted SCIP primal search: `euclidean` 8 766 914.212 → 8 766 877.059 m
  (−0.0004 %, 191 routes). Validated with mamut-routing-lib 0.12.0
  (`check_solution`, exact decimal costs, `save_bks_if_improved`); the other
  327 BKS are untouched. Regenerated README figures: 139 432 route-geometry
  arcs (was 139 434), straight-line fallbacks unchanged at 0.363 %;
  `shortest`/`euclidean` ratios and route medians unchanged. Also corrected the
  route-count range to 7–509, stale since campaign 3 (`bogota-n4000`, 510 → 509
  routes).

- **BKS campaign 3** (2026-09-23 → 30, on the same 100-core lab VM): the 26 bases
  with n ≥ 700 (78 instances) were solved with very long budgets,
  `clamp(21.6 n, 2 h, 24 h)` seconds per run, by three independent
  state-of-the-art CVRP solvers on the `euclidean` slice — AILS-II, FILO2 and
  HGS-CVRP, 5 seeds each, built from source on the VM — and by PyVRP 0.13.4 at
  4 seeds on all three metrics, then polished by one PyVRP run per instance at
  1.5× that budget warm-started from the best solution found by any solver;
  780 validated runs, 7 034 core-hours. **All 78 BKS were replaced**: median
  −0.34 % on `euclidean` (up to −1.47 %), −0.07 % on `shortest`, −0.08 % on
  `fastest`. AILS-II was the strongest external solver (best on 24 of 26
  euclidean instances, median gap 0.001 % to the final best); 8 of the 78 new
  BKS are raw external-solver solutions the polish could not improve (6 AILS-II,
  1 FILO2, 1 HGS-CVRP), the other 70 are polish runs. Every BKS was re-validated
  by the independent plain-Python cost recomputation; the 252 out-of-scope
  instances are untouched. Ledger, per-solver comparison and solver builds
  under `campaigns/2026-09-bks-campaign-3/`. Regenerated README figure: the
  `shortest`/`euclidean` median cost ratio is 1.360 (was 1.358).

- **BKS campaign 2** (2026-09-21 → 23, on a 100-core lab VM): every instance was
  solved with PyVRP 0.13.4 ILS for 10 seeds at `clamp(2.4 n, 300 s, 7200 s)`
  seconds (doubled above n = 1000, after a 30-instance calibration pilot showed
  that tier alone still gaining > 0.1 % beyond the budget), then polished by one
  warm-started run at twice that budget. 285 of the 330 first-pass BKS (120 s,
  seed 42) were strictly improved, by a median 0.24 % and at most 4.06 %; 45
  were tied at the exact decimal cost and keep their first-pass solution, none
  lost. (The campaign first stored 31 of those ties as replacements: with every
  arc cost a 3-decimal value, a reordered, reversed or different route set of
  equal exact cost could sum one float ulp lower. mamut-routing-lib 0.12.0 compares
  exact decimal costs and keeps the incumbent on a tie; the 31 first-pass files
  are restored verbatim and listed in `restored-ties.csv`.) Every BKS was
  re-validated by an independent plain-Python cost
  recomputation from the raw matrices, checked against its name's `k` lower
  bound, and compared to the first-pass cost. The full run ledger (3 687 runs)
  and the first-pass costs live under `campaigns/2026-09-bks-campaign-2/`. New
  BKS metadata records `pyvrp_version`, `campaign`, `phase`, `host` and, for
  polished solutions, the sha256 of the warm-start routes. Regenerated README
  figures: `shortest`/`euclidean` range is 1.094–2.071 (median unchanged at
  1.358), the largest single-route share is now 28 % (was 24 %); route
  geometries rebuilt for the 220 changed-or-kept `shortest`/`fastest` BKS:
  139 439 arcs, 0.369 % straight-line fallbacks (was 0.294 %).

- The collection moved out of the MAMUT-routing tree into this satellite
  repository, `MAMUT-routing-Mamut2026`, mounted back at `benchmarks/Mamut2026/`
  as a git submodule, the layout Poryos2026 already uses. Every instance,
  sidecar, BKS and pinned sha256 is byte-identical to the in-tree copy it
  replaces (MAMUT-routing commit `6d3cbd8`); only the paths in this README, the
  LICENSE wording and this entry changed.

### Added

- The collection itself: 110 CVRP base instances generated from OpenStreetMap
  city road networks — 330 instances in all — each materialized under the three
  arc-cost metrics (`euclidean`, `shortest`, `fastest`) over identical customers,
  demands and vehicle capacity. A main tier of 100 sweeps `n` from 100 to 1000
  over 100 distinct cities; a POI tier of 10 runs from 1200 to 4000 customers,
  every one wholly amenity-sourced, with its distance matrices shipped as sha256
  pins rather than bytes (439 MB rebuilt locally by `materialize`).
- A designed rather than gridded instance set: one instance per city, with
  configurations chosen by a max-min criterion over measured instance
  descriptors under coverage quotas on every design axis, including the cities'
  own road-network distortion. See
  `docs/mamut2026-design.md`, in the `MAMUT-routing-generation` workbench kept
  alongside this repository.
- A **size ladder** in place of a size grid: 100 distinct values of `n` rising
  geometrically from 100 to 1000, one per instance, so instance size is a
  covariate that can be regressed against rather than an eight-level factor.
- **Curated POI categories.** Customers labelled `poi` are drawn from 35 amenity
  categories that are premises a vehicle serves, not from all 49 the platform
  knows. Street furniture is excluded: measured on these extracts, `bench`,
  `waste_basket` and `recycling` alone are 69.9 % of Lyon's amenities and 41.5 %
  of Quimper's, and `amenity=parking` usually marks an individual parking space
  rather than a car park.
- **Capacity-driven size assignment.** Each rung of the ladder is matched to a
  city whose measured curated-amenity capacity can supply it, with a factor-of-4
  headroom. A rung no city can supply is reported rather than downgraded — the
  generator's own fallback silently tops a short POI request up with sampled road
  points and relabels it `hybrid`, which reaches `n` and passes every other check.
  The headroom is 4 rather than the 1.25 that merely keeps the draw
  non-degenerate: matching is best-fit, so a tight bar lands every rung on a city
  that *just* clears it and makes instance size a proxy for city size. Measured
  on this pool, correlation between `log n` and `log`&nbsp;city&nbsp;capacity is
  −0.40 at ×1.25 and −0.07 at ×4.
- CVRPLIB `.vrp` exports up to `n = 200` (was 100). With one distinct `n` per
  instance, the old cutoff would have left a single instance in the family
  readable by a CVRPLIB-only solver.
- The geo sidecar's all-pairs road cache stays capped at `n = 100`, deliberately.
  Street-level route rendering does not come from it: the publisher builds route
  geometry from each BKS, resolving only the `n + K` arcs a solution actually
  traverses against the raw OSM extract. That is `n` work where the all-pairs
  cache is `n²` — measured across the 1 020 geometries cached for `Poryos2026`,
  a median of 82 arcs and 33 KB per solution with zero straight-line fallbacks.
  Every instance in this collection therefore renders on real streets once it has
  a solution, regardless of size.
- Per-instance metric-divergence figures (detour ratio, direction asymmetry,
  and Kendall rank correlation between each pair of metrics), published in the
  campaign's diversity report.

### Changed

- **Every instance now requires at least six vehicles.** The v2 draft of this
  collection was regenerated because a third of it was not a set of vehicle
  routing problems. Measured against the new floor, **34 of its 110 bases needed
  fewer than six routes**; 22 needed three or fewer, 19 had best known solutions
  using exactly two, and five of those had a second route holding a single
  customer — solutions of shape `[99, 1]`, `[125, 1]`, `[147, 1]`. Three things
  combined to produce them.

  *An XL-scale route-size band drawn at main-tier sizes.* The generator offers
  seven average-route-size bands. Bands 1–6 (3 to 50 customers per route) are
  CVRPLIB's XML100 vocabulary; band 7 (50–200) comes from the XL set, which
  introduced it alongside `n ≥ 1000` because delivery operators really do run
  routes that long. This collection drew it at any size. A 50–200 customer route
  target is an ordinary instance at n = 4000 and a two-route degenerate at
  n = 272. Split by band, the v2 set is unambiguous: of the 42 bases in bands 1–5
  none were degenerate; of the 58 in bands 6–7, 22 were.

  *A capacity clamp that manufactured the second route.* The capacity formula
  ended by clamping to `total demand − 1`, meant as a guarantee of "at least two
  routes". When the route-size target is large it is instead the binding
  constraint, and what it guarantees is a TSP with a second route carrying the
  overflow. The clamp is not in the CVRPLIB generator this code ports.

  *A selector that was paid to sit on the edge of the axis.* Realized route size
  is a selection feature and selection maximises spread. On a linear scale the
  step from 50 to 200 customers per route is worth eleven times the step from 3
  to 16, so the longest band took 39 of 100 places against a quota floor of 7.

  The fix is in the design, not in a filter. A route-size band is admissible at a
  rung only if its whole range fits in `[3, n/6]`, and the band is now *assigned*
  per rung alongside `n` and the sourcing method rather than drawn and repaired
  afterwards. Band 7 is consequently unreachable below n = 1200, which
  independently reproduces XL's own convention. Ratio-valued selection features
  are z-scored in logs, and the published set's route-size bands come out even —
  16/17/17/17/16/17 across bands 1–6 — with `corr(log n, band) = −0.00`.

- **`k` in an instance name is now the exact bin-packing minimum.** Names read
  `mamut-lyon-n1000-k24-poi`, following CVRPLIB's `X-n101-k25`. As there, it is a
  **lower bound** on a solution's route count and not a fleet cap: `num_vehicles`
  stays unset and a solution may use more routes. The previous value,
  `ceil(sum(q) / Q)`, is only the continuous relaxation and understates the fleet
  when the demands do not divide the capacity — `mamut-metz-n135-poi` published
  33 where the true minimum is at least 37. Computed exactly for 104 of 110
  bases by matching lower and upper bounds with no search; the remainder record
  `kmin_proven: false` and publish the proven bound, which is never an overclaim.
  `Poryos2026` names are unaffected.

- **A POI request now yields `n` POI customers even when the depot sits on an
  amenity.** The selector returned `n` vertices and the caller then discarded any
  equal to the depot vertex, leaving `n − 1` to be topped up parametrically — so
  an instance asking for 1000 amenity customers could be published as `hybrid`
  while its diagnostics reported "100 % amenities" (999/1000, rounded). The
  excluded vertex is now seeded into the selector instead of filtered afterwards,
  so the walk simply moves on to the next amenity. This changes generated output
  for any POI instance whose depot collided with an amenity, `Poryos2026`
  included: published bytes are untouched, but regenerating an affected instance
  from its descriptor will not reproduce them.

### Notes

- `Mamut2026` was previously the name of the family now published as
  `Poryos2026`; that rename happened in mamut-routing-lib 0.8.0 and the retired
  name was carried as a read-time alias in the publisher. The alias has been
  removed and pre-rename publication state migrated on disk
  (`scripts/migrate_legacy_mamut2026_state.py`, now in the
  `MAMUT-routing-generation` workbench), so the name is free and this
  collection is unrelated to the retired one. No artifact is shared between them.
- Best-known solutions are produced by a separate solving campaign. The first
  pass covered all 330 instances (PyVRP/HGS, `MonoCost`, 120 s each, seed 42);
  every solution is feasible and validated. They are reference solutions, not
  optimality certificates, and are expected to improve under longer runs.

  Every solution uses at least as many routes as its instance name claims, which
  is the check that the published `k` is a sound lower bound. Route counts run 7
  to 510 with a median of 35, and **no solution puts more than 24 % of its
  customers in one route** — against the previous draft, where 19 bases had a
  single route holding over half of them and one held 99.3 %.

  Median cost ratio `shortest`/`euclidean` is 1.358 (range 1.094–2.072): road
  distance costs about 36 % more than the Euclidean idealisation of the same
  customers, while the fleet is unchanged at a median of 35 routes under all
  three metrics.
- The OSM extracts behind the collection were audited before generation
  (`mamut-tools osm refresh-pois --check`). A third of them held only
  node-mapped amenities, missing the roughly one third of a real city's
  amenities that are drawn as building outlines, and a few held almost none at
  all. Extracts are repaired where a size rung actually depends on them; the
  design document records which and why.
