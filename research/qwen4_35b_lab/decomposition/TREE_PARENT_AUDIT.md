# Can these ancestors actually carry the missing message?

**Some of the original four parents carry useful information, but the unrestricted fit overpays them.** Reranking changed most parent sets and produced substantially larger FP16 writes. Its reconstruction gain disappeared on other dictionary blocks. Keeping the four geometric choices and shrinking their jointly fitted payments gave a small positive result in an exploratory follow-up. The [long tasks](TREE_ONLINE.md) test the original live payment and the full reranked fit. They do not test the smaller payments.

## Historical discrepancy

The old [Qwen code](../../clean/neurons/m1_llm/pw_whole_network_tree.py#L480) averages a **product** over the full dictionary. On each row it multiplies a parent's activation by the child's open indicator and divides by the RMS of the post-attention residual stream. It computes the closed branch separately. The static gate coupling, with normalization gain, multiplies these weighted averages to give [opening and veto pushes](../../clean/neurons/m1_llm/pw_whole_network_tree.py#L546). This is joint activity on a pole, with the frequency of that pole included. Dividing only by open rows would change the budget.

The [CLIP transfer rule](../../clean/neurons/s13/exp3b_clip_fixes.py#L105) ranks standardized positive parents, splits a budget proportional to slope times peak standardized coupling **divided by stream RMS**, then divides by parent scale. This matches the units in the [earlier CLIP derivation](../../clean/neurons/s12/exp3_unified_gradient_equation.py#L68). The [ResNet rule](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L136) used unscaled shares and had no such stream normalization. The gated transformer needs its own normalization accounted for.

The [25% pilot](tree_single.py#L32) and [initial live score](tree_live_basis.py#L44) combine a full-dictionary average of signed child slope times child routing with separately estimated parent RMS and coupling. They omit the raw stream denominator in that L1 budget. They include gain but can pay a routed parent that is silent whenever the child is active. Changing the denominator from 16,384 to the number of routed rows would inflate the median paid case about 496-fold while leaving its parent choices unchanged.

[The complete support audit](out/neuron_tree/live/overlap.json) counts the actual nonzero coefficients on the 1,310,720-channel mask. Of 827,668 children with any parent payment, the median expert had 33 routed positions. Of 1,571,878 nonzero routed parent edges, 185,367 (11.79%) have no common routed row. For 3,679 children, every paid edge is such an edge. Shared branches are outside that routed-edge count. The [audit code](tree_overlap.py) counts expert dispatch, before conditioning on the sign of the channel gate.

The original L13 expert 246 channel 141 has 17 routed rows. The original four IDs 2056, 9973, 9846 and 9114 overlap on zero. The seventh geometric candidate, ID 4357 (L5 expert 5), overlaps on ten. This is an opportunity to find a usable parent. Overlap alone does not establish that the parent carries the right signed signal or can do so without disturbing other routes.

## Matched counterfactuals

- Draw 1,024 paid removals uniformly without replacement from the 25% mask using seed 41217. Keep the requested example separate. Reconstruct the inherited write at the moment of each removal by an upper-triangular solve from the saved path. Keep the same ID, prefix of prior removals, outgoing write, sibling set and rows in every comparison. The incoming prefix here stays as originally executed, so the comparison isolates a single replacement at a time.
- Preserve discovery by signed, RMS-scaled gate coupling among all preceding layers. For each of the 16 geometric candidates recover its raw coupling by undoing the signed activation scale. Multiply by the sum of actual parent activity times child route probability on **open** rows, divided by the full dictionary size. Keep up to four positive pushes. A common positive layer RMS cancels in this ordering. The alternate row-wise analysis weights each row by the mean inverse RMS over the four streams. The gated mixture and intervening attention remain approximations. Veto edges inform the historical family analysis but are not positive broadcast candidates.
- Reuse the exact surviving-sibling solve. Write \(A=(X^\top X+0.15I)^{-1}X^\top\) and \(R=I-XA\). For normalized child activity \(z\), let \(r=Rz\), \(V=RP_{\rm on}\). The on matrix includes 512 common prior rows and every observed child route. Let \(P_{\rm off}\) be parent activity on **all** original rows outside that route. The charge is
  \[
  E(q)=\|s_j d_j\|^2\left(\|r-Vq\|^2+\|P_{\rm off}q\|^2\right).
  \]
  A parent that never meets the child has no direct overlap term on observed child rows. The artificial prior and correlations with other parents can still give it a nonzero fitted coefficient. The routed column of the analysis excludes the prior from the score while charging all off-route activity.
- Form \(G=V^\top V+P_{\rm off}^\top P_{\rm off}\) and \(b=V^\top r\). The best scalar along the original \(c=\beta/s_j\) is \(c^\top b/(c^\top Gc)\), clamped at zero to preserve direction in the primary scalar control. A signed scalar is also reported. The joint four-parent fit solves \(Gq=b\) after column scaling with a pseudoinverse cutoff of \(10^{-10}\). It permits signed reconstruction, and the siblings receive \(A(z-P_{\rm on}q)\). Physical transfers are \(s_j q\). Joint and reranked fits see the same cost as the scalar. A simple RMS budget correction and a secondary objective excluding the prior from the score are kept separate.
- Check actual per-edge inherited **vectors** after FP16 casting as well as standalone coefficients. Each vector is the fitted physical coefficient times the currently inherited physical write. A nonzero coefficient can round to an entirely zero vector. Deployment accumulates contributions into each parent before casting. Whole-arm survival counts are therefore a different measurement.
- This uses the [existing 25% sequence](TREE_SINGLE.md), [original data reader](tree_live_data.py), [same ridge refit](tree_live_pack.py) and [SciPy factorizations](TREE_METHOD.md). The [four-column solver](tree_parent_fit.py) is tested against a fully expanded design with zero sibling activity off route, duplicate or zero parents and empty sibling sets. [The pilot audit](tree_joint25.py) and [fixed-order replay](tree_coact.py) use this same solver. For the latter, factor the columns in reverse elimination order. Every surviving suffix is then a leading principal Cholesky block. This evaluates all the individual conditional regressions with one factorization per expert. The triangular transport still moves earlier inherited writes into every later removal.

## Residual RMS caveat

Qwen4's [native residual operation](out/fast/omlx/omlx/patches/mlx_vlm_qwen4_exp_compat/vendor/mlx_vlm/models/qwen4_exp/language.py#L5964) returns the four streams after the pending attention write. It normalizes each group separately before the learned mixture. The 25% dictionary saved the **mixed** MLP input. Taking its RMS would measure the wrong quantity. [The capture](tree_parent_rms.py) measures the four raw RMS values including norm epsilon. [Replay diagnostics](out/neuron_tree/live/rms.json) show exact route and mixed-input agreement through layer 2. Layer 3, the first full attention layer, changed the route set on 11,370 of 16,384 positions. Treat stream scale corrections on later layers as sensitivity checks. All primary coactivation products, parent histories and child gate values come from the saved dictionary. A layerwise scalar is not mixed into the fitted Gram. Prior model outputs and original grades are unchanged.


## Results on the 25% mask

[Paired reconstruction](out/neuron_tree/live/joint25.json) · [All sampled removals](out/neuron_tree/live/joint25-rows.json) · [Four-fold check](out/neuron_tree/live/crossfit25.json) · [Per-expert resampling](out/neuron_tree/live/bootstrap.json)

**The old formula suppresses the delivered write. The uncovered signal is small and does not reliably transfer.** The sample contains 1,024 paid removals spanning 910 experts. The coactivation rule replaced 1,495 of 4,096 parent slots and changed the active set for 841 children. Applying the row-wise inverse RMS from the separate replay changed 118 of those 1,024 sets relative to the layer-scalar rule.

The table gives the reduction in pooled squared error relative to sibling-only in parts per million. Positive is better. For example, 100 ppm is a reduction of 0.01%. Sibling-only errors were 16.91701072 with the prior and 2.09251167 without it. Every routed score includes every original row outside the child's route. Vector counts reflect casting each nonzero parent write separately. In production several child contributions can accumulate into the same row before casting.

|Parent policy|Improvement with prior, ppm|Improvement on actual routes including off-route costs, ppm|Nonzero FP16 vectors / nonzero transfers|
|---|---:|---:|---:|
|Current|−0.443|−4.421|1,236 / 4,096|
|Current divided by replay layer RMS|−7.832|−70.138|2,983 / 4,096|
|Optimal nonnegative scale|+3.030|−12.719|1,907 / 2,180|
|Optimal signed scale|+4.992|−22.495|3,611 / 4,096|
|Joint four, original IDs|+133.678|−731.041|4,089 / 4,096|
|Joint four, reranked|+129.123|−694.551|4,084 / 4,094|
|Joint four, reranked with replayed inverse RMS|+127.346|−702.796|4,088 / 4,094|
|Scale fitted to actual routes|+0.968|+4.208|1,030 / 2,092|
|Joint four fitted to actual routes, original IDs|+28.718|+108.083|3,839 / 4,096|
|Joint four fitted to actual routes, reranked|+28.673|+108.345|3,901 / 4,094|

The first joint fit improves the objective with anchors for all 1,024 sampled children, but improves actual routed score for only 68. The reranked version does so for 65. The common prior lets the parent solve optimize an invented dispatch pattern. I therefore retained it to stabilize the sibling solve and removed it **from the parent objective only**. This is an exploratory change after seeing the paired diagnostic. Optimizing the parent objective on all real dispatches and off-route rows gives the last three rows. The incremental advantage of reranking over fitting the existing four is only 0.262 ppm in sample.

For L13 E246 C141, nine of the 17 routed positions have an open gate. Candidates 8, 5, 9 and 6 are the four strongest weighted open pushes. All are shared channels active on all 17 routed positions. Candidate seven has real overlap, but its weighted push ranks lower. The old mixture's best nonnegative scale is zero. The routed score is 0.000267114680 for siblings, 0.000267114896 for current coefficients, 0.000267113263 for the joint fit on the original four and 0.000267099526 after reranking and refitting. A zero-overlap parent can still influence the sibling coefficients through the synthetic prior. That is different from carrying the signal directly on the observed route.

### Do the gains transfer?

[Cross-fitting](tree_joint_test.py) uses four interleaved groups of complete 128-position causal blocks. Refit siblings, rerank and estimate the new four-parent coefficients on three groups, then predict the fourth. Exclude every held-out position from the fit, including its duplicate prior anchor. Test every dictionary position once without duplicated anchors. Initial geometry, removal order, normalization scales and incoming write history still come from the full pilot. This isolates local compensation generalization conditional on the original path. It does not provide a new model-level test set.

|Transfer, fitted on other blocks|Error where child routed|Added error off route|Total error|Improvement, ppm|95% expert-resampling range, ppm|
|---|---:|---:|---:|---:|---:|
|Sibling only|9.77786553|0|9.77786553|0|—|
|Existing coefficient reference|9.77786909|0.00000933|9.77787842|−1.32|−2.68 to −0.15|
|Best nonnegative scalar|9.77785682|0.00000780|9.77786462|+0.09|−0.38 to +0.62|
|Joint original four|9.77766634|0.00020954|9.77787588|−1.06|−13.15 to +11.43|
|Joint reranked four|9.77779114|0.00021239|9.77800353|−14.11|−23.86 to −4.42|

The reranked solve saves 0.00007439 on child-active rows and spends 0.00021239 on other rows. It improves the total for 414 of 1,024 children. Compared to fitting the existing four, its pooled result is worse by 13.05 ppm. Ranges use 5,000 paired resamples of experts (seed 73). Shared dictionary blocks, parents, repeated model choices and the fixed pilot trajectory limit interpretation. For the requested example the held-out score also gets worse, from 0.0009924002 with siblings to 0.0009925491 after reranking. A visible parent write is insufficient evidence for useful inheritance.

### Are we missing a signal or paying too much for it?

After seeing the off-route loss, I tested three smaller transfers on exactly the same held-out blocks. For each fraction multiply the fitted four-vector by that fraction and refit the siblings to the new residual. Every one of the original five controls reproduced its individual scores for all 1,024 samples and the separate example. The [new results](out/neuron_tree/live/shrink25.json) and [resampling ranges](out/neuron_tree/live/shrink-bootstrap.json) are exploratory. These fractions were examined after the first comparison, with no independent confirmation on a new dictionary.

|Fraction of joint payment|Original four, held-out gain in ppm|Reranked four, held-out gain in ppm|
|---|---:|---:|
|⅛|+2.28 [0.63, 4.06]|+0.68 [−0.67, 2.07]|
|¼|+3.87 [0.60, 7.36]|+0.65 [−2.00, 3.38]|
|½|+4.98 [−1.40, 11.67]|−1.48 [−6.60, 3.69]|
|Full|−1.06 [−13.15, 11.43]|−14.11 [−23.86, −4.42]|

This follows from the same ridge response. Let \(r\) be the held-out error with siblings alone and \(v\) the change in prediction including the sibling response to the full transfer. At fraction \(a\) the decrease in error is \(2a r^\top v-a^2\|v\|^2\). The off-route component adds only to the squared term. Thus a smaller payment can help even if the full payment hurts. [The comparison](tree_live_compare.py) also checks the gain floor implied by the observed off-route term for every sampled expert. The quarter payment improved 460 of 1,024 individual cases. Its small pooled gain reflects the sizes of the errors.

Three [subgroup checks](out/neuron_tree/live/subgroups.json) narrow the interpretation.

- In the 154 sampled children with any missed routed edge, full reranking increased error by 3.65 ppm on held-out blocks. The original joint fit reduced it by 1.31 ppm. Only five random examples missed on every edge.
- The original four at quarter payment reduced error by 3.20 ppm for the 519 children with at most 33 routed rows and 4.01 ppm for the other 505. Fewer observations alone do not explain the result.
- For the 191 sampled children at layers 1 and 2 where replay matched, simply dividing the original transfer by layer RMS went from +0.69 to −71.47 ppm in sample. The original four at quarter payment also lost 4.60 ppm on held-out blocks in these layers. A universal rescaling is poorly supported. Layer 0 has no earlier parents.

The evidence supports testing a restrained transfer on new dictionary blocks before changing global selection. Even the better exploratory gain is under 0.0005% of the sibling residual. It is insufficient to identify reasoning neurons.

## Full-order replay at the smaller matched budget

The [new replay](out/neuron_tree/live/coact-40-65536/report.json) fixes the global order selected by dynamic ancestry. It uses the original geometric 16 candidates at each step, reranks by weighted open activity and solves signed parent coefficients on the routed objective. It does **not** rediscover the global order or regenerate the 16 candidates after changing the transfer law. All earlier sibling contributions are carried into the next eliminated write. Running this on the same ordered removals isolates the transfer policy. [Deployment audit](out/neuron_tree/live/transfers.json)

|65,536 removals|Dynamic with original payment|Coactivation and four-parent fit|
|---|---:|---:|
|Children with nonzero parent coefficients|34,171|34,171|
|Nonzero edges|136,684|136,675|
|Accumulated parent vectors|509|701|
|Vectors still nonzero after FP16 conversion|324|684|
|FP16 update norm|0.00016016|0.00593718|
|Sum of local costs with prior|151.658995|151.658211|
|Independent reconstruction error of the compiled parent update|8.13 × 10⁻⁷|9.01 × 10⁻⁷|

The active parent set changed for **25,374 of 34,171 paid removals**. The accumulated FP16 write norm grew about 37-fold. The sum of local costs improved by only about five parts per million and cannot be interpreted as a task score. Replaying the fixed order took 23.7 seconds before compiling the deployment map. The [long-work comparison](TREE_ONLINE.md) uses the original G1 runner.
