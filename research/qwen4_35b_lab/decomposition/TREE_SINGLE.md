# Single-neuron global elimination

This is the extension to [the original campaign](TREE_RESULTS.md). Its selection differs from the earlier one-pass 10% mask. The intermediate grouped builder was superseded before its first group was complete.

## What changed

[The numerical audit](out/neuron_tree/global/discount.json) confirms the discrepancy raised by the other session. Of 470,396 original removals above layer zero, 190,140 had four zero parent transfers. Of these, 190,139 had a representably lower score after the ancestry discount, 22,796 crossed the threshold, and 18,355 IDs changed on partial reranking. For L21 expert 112 channel 71 the old calculation reduced 0.014808 to 0.008381 despite a transfer of zero. The partial correction could only see coefficients for already chosen channels. The new calculation proposes an actual transfer for *every* candidate.

The [global score calculation](tree_single.py) uses the 16,384 permuted embedding rows, 512 common prior rows for each expert, and the existing top-four positive split with signed value and route duty. Parent candidates include all earlier shared neurons and one conditional mean routed write per earlier expert. For every gate, the routed firing is zero at positions where the expert is inactive. A parent may still fire there. Charge the squared spurious message at those positions too. No G1, solve label, language calibration or parent token prediction enters the score.

## What is recursive

The local model is linearized around fixed dictionary activations, firing scales, route traces and candidate parent shares. The candidate's current write, live sibling set, best response, and cost change after every relevant removal. Retained shared and routed parent *outputs* receive additive increments. These coordinates remain available even if the router later dispatches to a fully emptied expert. They are separate from the channels being removed. The procedure does not re-run 40 nonlinear layers and analyze 5.24 million candidates after each individual cut. The resulting network does reroute in live evaluation. This distinction is material. An edge whose usefulness depends strongly on changed attention, routing or saturation may have the wrong price.

Let the routed, normalized activation columns be Z and original firing norms be s. Store current outgoing writes in rows D with their scales absorbed. For each candidate j, let T_j be the signed parent prediction divided by s_j. The four parent coefficients are fixed by the frozen geometry. For each j use

    target_j = Z_j − T_j
    f_j = argmin_f ||target_j − Z_{−j} f||² + 0.15 ||f||²
    cost_j = ||D_j||² ||target_j − Z_{−j} f_j||²

The second norm in the last line includes the off-route parent message. The ridge term stabilizes the actual solve and is excluded from the cost. A zero transfer has no direct parent credit. Parent activity has a unit-skip approximation at the receiving layer, as in the earlier local replay. The score is the remaining message of this proposed removal on the synthetic distribution. It does not estimate downstream task utility or improvement directly.

For a selected j, add each parent's share times D_j / s_j to the parent's existing output. Then add f_ij D_j to each remaining sibling i. Every subsequent removal of i transfers that inherited write too. In the [CPU update](tree_single.cpp) the write Gram undergoes the exact rank-two update of this operation. Parent increments are summed via a triangular solve at materialization time. Under the fixed parent output coordinates this is equivalent to adding them immediately. Only the live variables in the selected expert change their proposal in the linearized model.

## How individual choices stay fast

Set H = (ZᵀZ + 0.15 I)⁻¹, U = Zᵀ(Z − T), B = HU. A candidate's leave-one-out column is B_j − H_j B_jj / H_jj. After removing j, restrict to the surviving indices and downdate H by H_:j H_j: / H_jj and B by H_:j B_j: / H_jj. The cost uses the identity

    ||target_j||² − f_jᵀ U_j − 0.15 ||f_j||².

The implementation stores the full parent Gram to price off-route firing without storing dense per-child predictions over all rows. [The independent solver](tree_order.py) checks every step of small synthetic cases against explicit refits. [Direct model checks](tree_numeric.py) reconstruct selected decisions from the original weights. Single-precision cancellation can affect near-zero scores. Finite-precision ties use original IDs. Coefficients are saved at FP16 after ranking.

[The global queue](tree_heap.py) merges 10,240 individually ordered streams. Each stream exposes only its current cheapest channel. Pop the cheapest, advance that stream by exactly one, and restore the heap. Future scores may decrease, so sorting all future costs at once would be incorrect. Precomputing the paths is valid because the model above keeps the other experts' states fixed. No expert has a floor, ceiling, budget share or priority by layer. The L12 control repeats the same rule over its 256 experts only.

[The compiler](tree_pack.py) uses the upper triangular sequence of single-step coefficients E. In chronological order, the effective writes of removed units are (I − E_DD)⁻ᵀ D_D. Their final normalized sibling map is (I − E_DD)⁻¹ E_DS. Only after composing do we undo scale normalization. The sibling-only control keeps exactly those IDs and that order. With zero parent transfers, successive ridge elimination on a fixed Gram equals a single restricted ridge solve on the final survivors, which is checked separately. [The MLX adapter](tree_tiles.py) stores the resulting map as 32 × 32 blocks and checks it against dense multiplication. The down projection still uses its original packed tensor. This is a causal test of deleting computation. Storage and wall time can increase.

## Reused machinery

The top-four split and residual are from the [historical implementation](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L136) adapted by [the routed implementation](tree_parent.py). [Torch-Pruning](https://github.com/VainF/Torch-Pruning/blob/master/torch_pruning/pruner/algorithms/base_pruner.py) offers a global iteration schedule for PyTorch dependency groups. [REAP](https://github.com/CerebrasResearch/reap) handles whole-expert calibration and pruning. Neither supplies the recursive signed-write update on MLX. The small compiled loop is used for the per-removal inverse and Gram downdates. Existing MLX gather multiplication, [SciPy's BSD-licensed triangular solve](https://github.com/scipy/scipy/blob/v1.18.1/scipy/linalg/_basic.py), the lab's native PLE model, [Topia G1](gauntlet.py) and the [paired answer scorer](tree_ground.py) supply the rest.

## What changed at heavier cuts

All counts use a shared global threshold on the next available cost. The fixed-ancestry pilot and its one-pass control use the same dictionary, solver and objective. The comparison is about recursion at a fixed count. [Queue receipts](out/neuron_tree/singletons/heap.log)

|Cumulative removals|Fraction of routed channels|IDs replaced versus one pass|Experts touched|Empty experts|
|---:|---:|---:|---:|---:|
|65,536|1.25%|20,935|2,047|0|
|524,288|10%|133,013|5,282|0|
|1,310,720|25%|272,346|8,205|0|
|2,621,440|50%|335,647|9,391|0|

The 50% result is a selection only. The 25% intervention has [compiled maps](out/neuron_tree/singletons/rec-1310720/transport.json) and was run through the network. [Paired answers](out/neuron_tree/singletons/answers-1310720/summary.json) are a diagnostic on the same 40 development items used in the earlier campaign. The [long tasks](TREE_ONLINE.md) test actual work.

|25% experiment|Correct /40|Correct in both orders|Fixes / losses vs original|Text loss on 128 positions|
|---|---:|---:|---:|---:|
|Original|32|24|—|.8234|
|Parent first, siblings on residual|32|23|5 / 5|.9683|
|Siblings only|31|24|4 / 5|1.0117|
|Delete same IDs|29|22|3 / 6|.9999|
|Energy only|25|14|2 / 9|1.0079|

All five had 40/40 averaged correct-answer margins on the easier answer-supplied version. Parent-first corrected seven energy errors with zero losses. Its 95% paired family-bootstrap accuracy difference was +7.5 to +27.5 percentage points. Against deletion the difference ranged from −5 to +22.5 points, and against siblings from −5 to +10. The evidence is stronger for changing the ranking away from raw energy than for giving parents an extra role. The energy comparison changes both the selection and compensation. [Matched outcomes](out/neuron_tree/singletons/answers-1310720/matched.json)

**Numerical limitation.** The [direct reconstruction audit](out/neuron_tree/singletons/direct.json) found a median relative cost error of 0.27% and 95th percentile of 2.93% on the sampled choices. Three small positive costs were reported as zero. The earlier example at L21 expert 112 neuron 71 had zero transfer, with cost 0.00659 versus 0.00773 in the direct check. These are sensitivity measurements on a pilot. Use the higher precision [online comparison](TREE_ONLINE.md) for the effect of changing ancestry.
