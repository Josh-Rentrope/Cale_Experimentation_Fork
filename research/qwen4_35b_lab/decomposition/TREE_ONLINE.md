# Does changing the ancestry after every fold improve long reasoning?

Qwen4-35B-A3B oQ3e-mtp, locally on the M5, 17 December 2026. The [earlier campaign](TREE_RESULTS.md) includes the reference model, initial one-pass cut and narrow L12 tests. The [first single-channel study](TREE_SINGLE.md) includes larger cuts and the zero-payment audit.

## Long reasoning first

The live ancestry model passed both turns of G1 at a 1.25% cut. The [coactivation variant](TREE_PARENT_AUDIT.md) inherited the same sequence of removals, reranked the original geometric candidates and fitted four coefficients jointly with off-route costs. It used full payments, before the later shrinkage diagnostic. **The larger parent writes did not improve G1.** Neither arm used the task to calculate who to remove or how to transfer a write.

[Two-turn grades](out/neuron_tree/live/work.json) · [Original and earlier comparisons](out/neuron_tree/scores.json) · [Equilibrium checks](out/neuron_tree/live/vertical.json) · [Dynamic submission](out/neuron_tree/cycle-65536-dynamic/seed73/G1_Creative_Animation/1797551060506182000/work/index.html) · [Coactivation submission](out/neuron_tree/cycle-65536-coact/seed73/G1_Creative_Animation/1797551934894962000/work/index.html)

|G1, seed 73|Official first → amendment|Browser first → amendment|Acceleration / trajectory / energy, first|Stable equilibrium points down|Generated tokens|
|---|---|---|---|---|---|
|Original|Pass → pass|Pass → pass|8 / 8 / 8|Yes|6,778 + 1,136|
|Earlier L12, same removal count|Pass → pass|Pass → pass|8 / 8 / 8|Yes|6,086 + 850|
|Dynamic ancestry|Pass → pass|Pass → pass|8 / 8 / 8|Yes|6,553 + 809|
|Coactivation and joint fit|Pass → time limit|Pass → missing shortcuts|8 / 8 / 8|No|7,768 + 0|

Each numerical column covers eight fixed cases at equal unit lengths and masses with damping disabled. Every completed revision also passed all eight cases. With the coactivation variant the last prefill on turn one crossed the ten-minute generation limit. The runner recorded a static pass on the existing program, and there was no generation on the amendment. Its unchanged page lacks the requested keyboard shortcuts. The other online runs used the same 8,192-token reply limit, 32,768-token context and batch size one. G1 is a single development seed. Frozen ancestry has no G1 grade.

I added an [offline browser test](tree_render_check.py) after reading the code. It sets both angles and velocities to zero in the page and measures the three canvas circles after the page's own drawing transform. On the coactivation page the pivot was at y = 311.22 pixels and the two masses at 132.23 and −10.95. Its second bob lies partly outside the canvas. The dynamic page drew the pivot and masses at 280.06, 390.61 and 501.16. The equations and energy assume gravity toward the floor. The coactivation implementation added a positive-up height directly to a positive-down screen coordinate. This explains how a program can pass the numerical and interaction tests while displaying the wrong physics. The added check leaves official grades and generated files untouched.

### Parameterized math and constrained optimization

All online masks and transfer files were fixed before G4. This is a previously opened benchmark. I checked the delivered integers using [polynomial reduction and exhaustive enumeration](tree_crosscheck.py), separately from the official grade. On seed 73 the recurrence index was 797,064,701,641 and the exact result was 316,757,083. The amendment at index 12 gives 499,728. Of seven feasible directed paths the cheapest cost 44 with fuel 21.

|G4, seed 73|Initial answers → amendment|Generated tokens|Saved program correct on new inputs|
|---|---|---:|---:|
|Original|Exact → exact|1,547 + 353|16 / 16|
|Earlier L12|Exact → exact|4,730 + 323|15 / 16|
|Frozen ancestry|Exact → exact|1,165 + 296|15 / 16|
|Dynamic ancestry|Exact → exact|1,539 + 437|15 / 16|
|Coactivation and joint fit|Exact → exact|940 + 474|15 / 16|

The [additional check](tree_g4_replay.py) runs each original solve.py unchanged in an offline sandbox with only a new problems.json from Topia's own G4 generator. It uses seed 73 as a repeat control and seeds 8100 through 8115 for the two initial answers. These are [program replays](out/neuron_tree/live/g4-programs.json), not additional model generations. All five programs solved the recurrence on every case. The original model followed the listed edge direction. The other four programs added reverse edges. For [seed 8109](out/neuron_tree/live/directions.json) they returned 77 by allowing the step from node 10 to node 9. The reference follows 9 to 10 only. Its cheapest route 0 → 3 → 7 → 9 → 13 costs 79. The prompt does not explicitly say whether the graph is directed. Both interpretations give 44 on seed 73. That ambiguity limits what can be attributed to the fold.

Frozen and dynamic ancestry generated different programs despite identical deletion order and replay hashes. Both solved the two requested instances on the original seed. The 512-position dictionary replay was too small to establish identical behavior on other inputs.

The new comparisons are at a small cut with the full original tensors still present. The [25% pilot](TREE_SINGLE.md) has matched sibling, deletion and energy controls on the short development problems. The long matched controls at 10% in [the initial campaign](TREE_RESULTS.md) used a different one-pass ranking. There is no completed 25% long-task comparison or evidence here that the hierarchy isolates a reasoning core.

## The matched comparison

Both arms remove 65,536 of 5,242,880 routed channels, or 1.25%. This matches the **count** of the L12 cut. The L12 model used a different solver and physical requantization, so it remains a historical reference. Each online step selects a single minimum across all 10,240 experts, with no layer or expert quota. The two arms use identical synthetic dictionary states, ridge, parent rank rule, sibling solve, precision, queue and evaluator. Both pay the parent and pass the residual to surviving siblings. In the frozen arm the parent writes accumulate for deployment and do not change future ancestry. In the dynamic arm both inherited writes and changed mean expert outputs affect the next decision.

The parent candidates are all earlier shared neurons and one conditional mean write per earlier routed expert. A macro-parent is the expert's output coordinate. It stays addressable even when members of its family disappear. Individual earlier routed channels are aggregated in that coordinate. The earlier [whole-tree study](../../clean/neurons/m1_llm/pw_whole_network_tree.py#L579) motivates skip parents and directional gating. The [historical four-parent split](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L136) motivates a positive split followed by a signed sibling solve. The present gated-product and conditional router adaptation follows [the routed implementation](tree_parent.py#L108). It uses signed RMS orientation and splits in the scaled coordinates. The original vision code ranked in scaled units and used the unscaled positive weights for shares. These implementations therefore share a structure, with different signal models.

### What is recomputed

1. [Immutable dictionary geometry](tree_live_basis.py) comes from the original weights on 16,384 permuted embedding rows in 128-position causal blocks, with the native PLE and 512 prior positions per expert. The order and coefficients never use language prompts, G1 outputs, grades or parent logits. Signal norms, gains, original route probabilities and the signed gate slopes are fixed. Live routing and attention are recomputed when running a model. The separate dictionary replay below measures drift from this linearization.
2. [Online selection](tree_live.py) uses current outgoing writes, including previous sibling transfers. Let \(s_j\) be the firing norm, \(d_j\) the current physical write, \(z_j\) the normalized routed feature, \(P\) the earlier activation histories and \(\beta\) the four signed transfer coefficients. The normalized target is \(t_j=z_j-P\beta/s_j\). Fit \(f\) to this target with the surviving siblings \(Z\) using ridge 0.15. Price the actual remaining squared contribution \(\|s_jd_j\|^2\|t_j-Zf\|^2\), including off-route parent output and excluding the regularization term. No parent payment means zero parent discount. This is a local unit-skip surrogate. The sum of those costs omits cross terms between steps and nonlinear propagation.
3. The chosen parent writes receive \(\beta_p d_j\) immediately. The sibling write increments are \(a_k d_j\), with \(a_k=f_k s_j/s_k\). The routed centroid changes by \((\sum_k a_k\bar h_k-\bar h_j)d_j\), using conditional means of unweighted firing on the actual routed positions. An inherited parent write to that expert is separately added to the same coordinate. The [data reader](tree_live_data.py) obtains individual original packed rows as needed. No precomputed expert removal order is used.
4. The parent accumulator stores the sum of rank-one write increments after signed orientation. An affected gate's score is its original score plus the dot product of its gain-adjusted reader with this accumulator. This lazy evaluation is equivalent to adding the individual dot products under the fixed dictionary geometry. Candidate parents have versions and reverse links for exposed children. For each contender the top 16 are checked against the original 17th score plus reader norm times the accumulated vector-change norm. Recompute possible entrants before choosing the four. Channels with a zero transfer slope need no ranking to price a removal. Turnover counts only removals with nonzero payment.
5. The [compiled kernel](tree_live.cpp) updates the inverse and write Gram after one removal. The [interface](tree_live_kernel.py) uses float64 for the inverse and float32 for the write Gram. For an unpriced candidate a conservative bound follows from contraction of the ridge residual operator. If the sibling-alone residual norm is \(r\) and the normalized parent prediction has norm at most \(b\), the resulting norm is at least \(\max(0,r-b)\). The signed RMS normalization bounds a parent's activation norm by \(\sqrt{2N}\) in standardized units, allowing the duplicated anchor rows. Bound the positive peak by its original value plus reader norm times a common change radius. Rebuild bounds before the next decision when this radius is exceeded. A cached exact cost is reused only while a challenger cannot enter and its relevant parents stay unchanged. Invalidations reopen lower bounds even when the old score was high. The heap considers every expert that can beat the current best. Finite-precision near ties remain a limitation.
6. [Materialization](tree_live_pack.py) composes all signed transfers chronologically. An independent solve reconstructs the paid writes. At 192 evenly spaced steps it refits the remaining siblings directly and measures how much a best nonnegative scalar could improve the **same** proposed parent mixture. The extended diagnostic also solves jointly over all four paid parent coordinates. Neither diagnostic changes a deployed coefficient. A [separate replay](tree_coact.py) deploys reranked joint coefficients. [The comparison script](tree_live_compare.py) checks receipts, ordered choices and common IDs separately. [The evaluator](tree_live_eval.py) uses the existing Topia runner and native model. Full weights plus the transfer blocks remain on disk. No physical reduction or inference speedup is inferred.

### Checks and known failure modes

- [Small-network verification](test_tree_online.py) exhaustively refits every remaining candidate after each of 32 individual steps on a three-depth example. Selected IDs, payment vectors, residual costs, signed sibling coefficients and centroids agree within tolerance. A separate test moves an excluded parent past the leader by ten small increments. [Kernel checks](test_live_kernel.py) also cover duplicate and zero features.
- A first audit compared Metal matrix scores to a CPU dot product. The same reader and weights gave 0.556450 and 0.556739 on the largest entry at L24 expert 13 channel 24. The top 16 were identical in that case. The corrected audit recomputes *all* baseline scores with the original Metal matrix operation, then independently ranks all currently shifted vectors. CPU disagreement is recorded separately. There is no claim of exact agreement across hardware.
- The 25% pilot encountered a Metal allocation failure during a later prefill after writing [a partial draft](out/neuron_tree/cycle-1310720-dual/seed73/G1_Creative_Animation/1797549196441109000/work/index.html). That draft drew a line but never advanced the state. [The projection](tree_tiles.py) now splits independent routed rows into chunks of 512 for temporary products and omits zero output blocks. It retains the original 512-token model prefill and 16-block reduction. No task or stopping rule changed. The original traceback is [preserved](out/neuron_tree/singletons/g1-dual.log).
- The [existing alternatives and runner audit](TREE_METHOD.md) and [single-channel audit](TREE_SINGLE.md) describe the reuse decisions. The additional custom operations couple a global queue to this model's orientation, skip-parent updates and conditional routed centroids. The implementation uses Python's heap, NumPy arrays, SciPy's LAPACK and triangular solvers, MLX's native quantized operations and the lab's existing isolated test runner.


## Measured effect of the live tree

[Paired receipts](out/neuron_tree/live/paired.json) · [Exact mask counts](out/neuron_tree/live/dynamic-65536/selection.json) · [Dynamic trace](out/neuron_tree/live/dynamic-40-65536/report.json) · [Frozen trace](out/neuron_tree/live/frozen-40-65536/report.json) · [Transfer-law audit](TREE_PARENT_AUDIT.md)

The individual recursion is important in the larger pilot. **Refreshing the ancestral affinities made no difference to a single deletion decision at this budget.** The dynamic and frozen runs chose precisely the same sequence of 65,536 IDs. They touched 2,004 experts in 27 layers, left no expert empty and concentrated 63,520 removals in the first 14 layers.

|Observation|Dynamic|Frozen|
|---|---:|---:|
|Selection time, seconds|528.36|114.14|
|Exact prices computed|300,594|67,262|
|Paid removals|34,171|34,171|
|Edges skipping at least one layer|68,543|68,543|
|Farthest parent distance|18|18|
|Paid removals changing the original top four|1|0|
|Pooled local cost|151.65899509440|151.65899509434|

The separate one-time geometry build took 291.5 seconds. The live run processed 51,092 routed centroid updates and 187,776 changes to parent coordinates, with 29,417 partial and 113 full refreshes above the cached lists. Candidate slots five through sixteen may be evaluated lazily during price checks. All possible entrants into the top four must be resolved to price a paid candidate. The selected paid step also refreshes the complete 16 and checks the four IDs again. At 60 sampled comparisons all four and all sixteen IDs matched brute-force ranking, with worst absolute score error 5.59 × 10⁻⁹. The [192 direct refits](out/neuron_tree/live/dynamic-65536/refit.json) had maximum relative cost error 6.72 × 10⁻⁶. This validates a local algorithm within the chosen model of ancestry. It cannot validate the physical assumptions of that model.

Exactly 34,165 payment vectors and 33,959 chosen costs differed, but the accumulated parent differences had norm 3.04 × 10⁻⁸. After the deployment casts there were just 24 changed scalars in the parent update and one changed scalar in the sibling maps. All 24 parent differences were at L0 shared channels 135 and 344. Gate geometry was allowed to move, yet it rarely moved enough to change who inherited a write.

## Recomputing routes on the edited networks

This [separate replay](tree_live_eval.py) passes four 128-position dictionary blocks through all 40 layers with actual routing, for 20,480 layer-position observations. The frozen original receives the same input shapes twice as a repeat control. Fixed-input error is the edited MLP acting on the original layer inputs. Propagated error runs the earlier interventions too. Both divide summed squared output error by original MLP energy. Route changes count any difference in the top-eight set. The dictionary is a constructed distribution and the positions share upstream state. These are diagnostic observations, not independent tests of reasoning.

|65,536 removals|Fixed-input relative squared error|Propagated relative squared error|Route sets changed /20,480|
|---|---:|---:|---:|
|[Original replay](out/neuron_tree/live/parent/drift.json)|0|0|0|
|[Dynamic](out/neuron_tree/live/dynamic-65536/drift.json)|3.82338 × 10⁻⁷|5.6947%|11,256|
|[Frozen](out/neuron_tree/live/frozen-65536/drift.json)|3.82338 × 10⁻⁷|5.6947%|11,256|
|[Coactivation and joint fit](out/neuron_tree/live/coact-65536/drift.json)|3.82422 × 10⁻⁷|5.6074%|11,280|
|[Siblings only](out/neuron_tree/live/sibling/drift.json)|3.82338 × 10⁻⁷|5.3606%|11,105|
|[Same-ID deletion](out/neuron_tree/live/prune/drift.json)|1.27112 × 10⁻⁶|5.8078%|11,748|
|[Energy deletion](out/neuron_tree/live/energy/drift.json)|1.66060 × 10⁻⁶|5.9146%|12,028|

The dynamic and frozen MLP outputs share the same hash across the replay. The coactivation replay changed the emitted tensors. Siblings alone had the smallest propagated error. Small local disturbances led to substantial downstream changes. The measured endpoints describe nonlinear drift from the original dictionary. There was no periodic refitting of nonlinear states inside selection.

## Interrupted attempts

The first live search stopped on the CPU versus Metal comparison above. A second stopped on a pressure warning after 32,768 choices. The [revised reader](tree_live_data.py) maps existing uncompressed arrays directly, and the live search stores read-only feature blocks in temporary file-backed pages. Parent updates at 16,384 and 32,768 steps reproduced the earlier saved values within 5.69 × 10⁻¹⁴. The dynamic run finished with file-backed features. Two coactivation G1 starts yielded to the preceding worker during process cleanup, before any task generation.

After reducing temporary prefill storage, the [25% retry](out/neuron_tree/singletons/g1-dual-retry.log) produced the same HTML bytes as its first draft. A pressure or swap guard interrupted it after 8,576 tokens in completed calls. Its [partial browser check](out/neuron_tree/cycle-1310720-dual/seed73/G1_Creative_Animation/1797549735370246000/review-interrupted/partial.json) found no movement or changing numbers. Resume, reset and sliders failed. The second turn was never reached. A partial program is evidence about the trajectory but cannot receive a completed two-turn grade.

## Reproduce the online comparison

Use a fresh output tree with the native model, the lab's existing Python environment and the offline runner described in [the campaign setup](TREE_METHOD.md). Start from its completed context dictionary and global geometry. The recorded end in `tree_run.py` is absolute and the extension in `tree_cycle.py` adds 90 minutes. Set the end for a fresh authorized run before building anything. Keep reference outputs and grades separate. The last browser and physics adapters target these specific generated files. Verify state names and conventions on newly generated work.

```sh
PY=out/fast/env/bin/python
BROWSER=/opt/homebrew/opt/python@3.11/bin/python3.11
mkdir -p out/neuron_tree/live out/neuron_tree/singletons
sdk="$(xcrun --show-sdk-path)"
clang++ -isysroot "$sdk" -isystem "$sdk/usr/include/c++/v1" -std=c++17 -O3 -mcpu=native -dynamiclib tree_single.cpp -o out/neuron_tree/singletons/single.dylib
clang++ -isysroot "$sdk" -isystem "$sdk/usr/include/c++/v1" -std=c++17 -O3 -mcpu=native -dynamiclib tree_live.cpp -o out/neuron_tree/live/updates.dylib
"$PY" -Bu tree_order.py
"$PY" -Bu tree_single.py 40
"$PY" -Bu tree_heap.py
"$PY" -Bu tree_pack.py rec-1310720
"$PY" -Bu tree_live_basis.py 40
"$PY" -Bu tree_overlap.py
"$PY" -Bu tree_parent_rms.py
"$PY" -Bu tree_parent_fit.py
"$PY" -Bu tree_joint25.py
"$PY" -Bu tree_joint_test.py
"$PY" -Bu tree_joint_test.py shrink
"$PY" -Bu test_live_kernel.py
"$PY" -Bu test_tree_online.py
"$PY" -Bu tree_live.py dynamic 40 65536
"$PY" -Bu tree_live.py frozen 40 65536
"$PY" -Bu tree_coact.py run
"$PY" -Bu tree_live_pack.py dynamic-65536 frozen-65536 coact-65536
"$PY" -Bu tree_live_eval.py drift parent dynamic-65536 frozen-65536 coact-65536 sibling prune energy
for arm in dynamic coact
do
  TREE_PREFIX=2 "$PY" -Bu tree_live_eval.py g1 "$arm"
  "$BROWSER" -Bu tree_browser.py out/neuron_tree/cycle-65536-"$arm"/seed73/G1*/result.json
done
"$PY" -Bu tree_physics.py cycle-65536-dynamic cycle-65536-coact
"$BROWSER" -Bu tree_render_check.py parent single256 cycle-65536-dynamic cycle-65536-coact
TREE_PREFIX=2 "$PY" -Bu tree_live_eval.py g4 coact dynamic frozen
"$PY" -Bu tree_g4_replay.py parent single256 cycle-65536-dynamic cycle-65536-coact cycle-65536-frozen
"$PY" -Bu tree_scores.py
"$PY" -Bu tree_live_compare.py
```
