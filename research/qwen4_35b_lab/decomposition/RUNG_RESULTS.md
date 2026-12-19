# Which computations survive an uneven fold?

The test is whether the smaller model can complete difficult work, revise its solution, use tools and recover. The parent is a reference for task difficulty and elapsed time. It supplies no target answers, reasoning trace, prompts or training text to extraction. Different correct programs and different solution lengths get credit.

## What counts as solving a task

Use [Topia's six development tasks](gauntlet.py), including the second user turn. Record both the delivered result after revision and whether the model succeeded on both turns. An initial error repaired under the new requirement is a recovery. Inspect the initial and final files, tool execution, failed attempts, verification and follow-through. Report prompt processing, generation, tool time and exact cycles separately. A budget stop is incomplete evidence. The new runs allow up to 16,384 generated tokens per call inside 32,768 tokens of context. The original runs had an 8,192-token limit per call. Both use low reasoning effort. Timing includes prompt processing for every step. Long tasks remain development evidence.

| Saved run on seed 73 | Both turns passed | Final task state passed | G4 generated tokens | G4 inference seconds |
|---|---:|---:|---:|---:|
| [Parent](out/neuron_tree/rungs_v1/parent-long.json) | 5/6 | 5/6 | 1,900 | 79.1 |
| [Earlier layer 12 intervention](out/neuron_tree/rungs_v1/single256-long.json) | 5/6 | 6/6 | 5,053 | 190.5 |

The earlier intervention fixed its spreadsheet engine on the second turn and kept the original research report correct when the contract changed. Both are useful observations. It cut just one block's routed width in half. The [previous audit](TREE_RESULTS.md) records further defects in the spreadsheet programs. These are harness passes, without a blanket claim of artifact correctness.

G4 requires a runnable tool workflow to solve a recurrence at a huge index and a constrained graph problem, followed by an amendment. [Independent verification](tree_crosscheck.py) reduces powers of a polynomial and enumerates feasible paths. G6 independently enumerates schedules. G1 also needs a browser and physics check before any qualification claim. Fresh seeds, unhinted tasks and the sealed evaluation remain separate from development. Static G2, G3 and G5 instances are not made novel by changing a seed.

The [short tests](rung_merit.py) are diagnostics. A private lookup returns two different values to the same question and then goes offline. A successful call alone earns no credit for using the returned information. Forced answer choices never decide which core wins.

## Extraction and limitations

1. [Trajectories](rung_trails.py) follow the quantized, frozen [M5 model](README.md) with 512 × 128 Sobol draws. Half start from the discovered opener (ID 2), half from distributed vocabulary entries. There were 19,126 distinct sampled IDs. Even trajectories supply 32,768 fit positions. Held probes use 4,096 positions from odd trajectories. No prompt data or SGD enters fitting. This split leaves less support than fitting all 65,536 positions.
2. [Capture](rung_capture.py) replays native four-stream writes in execution order. The first batch in each block had zero maximum output difference from the native call. This is an instrumentation check. The largest relative squared error of the int8 activation cache was 0.00006843. Seven routed experts had no observations.
3. [Graph](rung_graph.py) estimates parents using conditional mean directions, RMS strengths and measured mixing. It has 21,642 macro nodes including root, PLE, heads, routers and experts. The maximum absolute error in normalized row sums was 3.46e-8. The final block spans macro depths 11.06–11.96. These are continuous estimates under this accounting of nodes. Frozen mean mixing omits its derivatives. The geometry includes recurrent controls and key/value paths, but gives no exact token-to-token attention attribution. Shared neurons are grouped at the expert level. The micro scores resolve routed channels. Each expert initially accounts for 512 units of computational value. The output vocabulary has no additional vote.
4. [Selection](rung_rank.py) uses a [global heap](tree_heap.py). At each removal the [conditional inverse and inherited write norms](rung_order.cpp) change. Blind cost is the regularized, route-weighted centered residual times current write energy. Guided cost multiplies that price by reverse dependency value. The only eligibility guard requires at least two effective weighted samples in each fitting half and nonzero observed activity per channel. This is a low floor. It cannot certify coverage of rare behavior.
5. [Transfers](rung_fold.py) use a signed full sibling regression, one route-conditioned intercept, then a joint response solve for at most two earlier retained routed carriers per expert. Fully removed expert nodes are bypassed in graph order. Off-route parent energy enters the normal equations. The parent write is added through the original router, with the sibling response subtracted. The production solve uses an identity readout of the residual message. The [SciPy LSMR reference](rung_math.py) accepts an arbitrary downstream Jacobian and the local audit uses a nonlinear reader. The packed experiment does not solve every downstream reader through a full nonlinear Jacobian. This limits any inference about endpoint folding.
6. [Packing](rung_pack.py) concatenates actual gate and up rows and requantizes folded down columns to four bits. A tile crossing an expert boundary is masked separately for each route. Rounding and quantization can affect behavior, so matched deletion uses the same packing. Packed output relative error versus dense evaluation of the stored coefficients was 0.00500 on the synthetic ragged test. Tile dispatch can still do work for inactive slots, so measured speed matters.

## Does the map transfer?

[Local audit](out/neuron_tree/rungs_v1/audit/summary.json) on the earlier 50% mask. This is a 16-expert adaptation with the next shared write as a nonlinear diagnostic and a frozen estimate of the injection gain. The experts are chosen by fit-bank coverage. Evaluation text is never a fit input. Percent recovery compares aggregate squared error with deletion.

| Evaluation | Native sibling correlation | Dictionary correlation | Full sibling recovery | 32-row ridge | Gated | Scrambled |
|---|---:|---:|---:|---:|---:|---:|
| Held native | .503 | .159 | 32.14% | 18.42% | 17.08% | 17.02% |
| Language | .205 | .127 | 13.15% | −5.62% | −7.85% | −8.04% |

Median fit split agreement was .536. Matched gates beat scrambled gates in 9/16 cases on each bank. The earlier 14/16 gate result did not repeat under this design. The full fit uses more rows than the matched gate comparison. The side session's language-calibrated result is not directly comparable.

[Knockouts](out/neuron_tree/rungs_v1/knockouts.json) tested signed routed ancestors spanning multiple blocks. One target had no eligible pair and two targets did not route on the replay. Among the five observed cases three had the predicted sign. Prior-token perturbations affected later reads, with unmatched prior firing counts. There is no strong evidence yet for signed family identification or an accurate cross-word map.


## Do blind and guided selection agree?

[Complete comparison](out/neuron_tree/rungs_v1/comparison.json) and [per-block masks](out/neuron_tree/rungs_v1/rank/masks.json). Twenty-five under-supported experts, or 12,800 channels, were forced to survive. Exclude them from both numerator and denominator. For each expert with B and G survivors the expected intersection under independent random selection at the same widths is B × G / 512. This is a descriptive null. Both rules use the same activations, conditional inverse and write energy, so a high overlap is plausible even without reasoning specialization.

| Removed | Eligible survivors per rule | Kept by both | Overlap | Within-expert random expectation | Median width blind / guided | Empty experts blind / guided |
|---|---:|---:|---:|---:|---:|---:|
| 25% | 3,919,360 | 3,674,963 | 93.8% | 88.1% | 508 / 492 | 53 / 54 |
| 50% | 2,608,640 | 2,242,920 | 86.0% | 74.3% | 200 / 230 | 108 / 117 |
| 75% | 1,297,920 | 1,024,597 | 78.9% | 56.4% | 37 / 68 | 593 / 337 |
| 87.5% | 642,560 | 487,036 | 75.8% | 42.2% | 11 / 25 | 1,929 / 826 |
| 96.875% | 151,040 | 101,288 | 67.1% | 22.9% | 1 / 3 | 4,788 / 2,829 |

The blind 50% cut takes 81.0%, 76.7%, 30.0% and 12.3% in successive groups of ten physical blocks. Guided takes 58.2%, 72.6%, 39.4% and 29.8%. These are summaries of the finished shapes. The selection queue never saw a block quota. Median logical depth among eligible survivors changes from 8.98 to 8.53. A plausible concern is that a raw write in an early, low-amplitude residual stream looks cheap even when later computations need it. The overlap does not establish that removing the common channels would be more damaging than removing equally energetic alternatives.

The blind 50% cut costs 43.4% of original router-weighted width on language, versus 41.9% for guided. Neither percentage measures reasoning or task speed.

## Review checkpoints

- After five algebra tests, retain the conditional update, signed residual solve and route-conditioned intercept. The CPU comparison passed at absolute tolerance 0.00002. The Metal solve reached maximum relative discrepancy 0.00176 on the synthetic uneven-width test. The original strict per-element CPU tolerance failed on Metal, so the test retains the strict CPU check and separately checks relative norm error on Metal against 0.005.
- After the local deletion, mean, sibling, ordinary ridge and downstream gate tests, the small matched gate solve did not improve on ordinary ridge. Retain ordinary reconstruction for the scalable study and report the scrambled control separately.
- After five cut budgets, the rules overlap beyond width-matched chance. No new selection rule is warranted from that alone. Evaluate behavior before assigning any interpretation to survivors.


## Reuse and scope

The [original definitions](../../clean/DEFINITIONS.md), [compiler](../../reasoning_geometry/whole_tree/unified_tree_compiler.py), [scaling playbook](../../reasoning_geometry/whole_tree/SCALING-PLAYBOOK.md) and [Twin + Rival implementation](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py) motivate the decomposition. This port adapts the trail generator and weighted parent recurrence. It does not invoke the old dense compiler as a drop-in Qwen4 model.

[AIMER](https://github.com/ZongfangLiu/AIMER) and [REAP-MLX](https://github.com/0xSero/reap-mlx) address expert selection. Neither supplies per-channel inheritance through the four-stream Qwen4 adapter used here. [Circuit Tracer](https://github.com/decoderesearch/circuit-tracer) uses trained replacement features. [Goodfire's native neuron study](https://www.goodfire.com/research/neurons-as-an-interpretable-basis/) motivates measuring the gates. Firing sparsity by itself says little about permanent removal. No external pruning package was vendored. The adapter reuses the [pinned local oMLX loader](fast.py), [MLX gather operations](https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.gather_qmm.html), [SciPy LSMR](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.lsmr.html), [recursive composition](tree_pack.py), [Topia sandbox](gauntlet.py) and the [protocol-only vocabulary selection](../unified_smooth_lab/export_rcm_from_h100.py) serialized by [the previous extractor](../rcm_recovery/extract.py).

## Reproduction

Run from this directory on the pinned Apple Silicon environment, one process at a time. The first four lines rebuild the ranking kernel only for a fresh results directory. A changed kernel or source digest invalidates an existing recipe. The capture and graph have per-layer receipts. The model lock is shared with the existing Qwen4 lab. The full capture needs about 3.4 GiB of scratch in addition to the graph and rank caches. The local run retired its own intermediate activations after the transfer audit. The model builder regenerates them in memory and verifies their hashes before reuse. The raw scores and manifests remain. Restore the full trace with the capture command before recomputing the audit or exposure reports.

```sh
PY=out/fast/env/bin/python
mkdir -p out/neuron_tree/rungs_v1
SDK="$(xcrun --show-sdk-path)"
clang++ -isysroot "$SDK" -isystem "$SDK/usr/include/c++/v1" -std=c++17 -O3 -mcpu=native -dynamiclib rung_order.cpp -o out/neuron_tree/rungs_v1/order.dylib
"$PY" -B -m unittest test_rungs test_rung_work
"$PY" -B test_rung_metal.py
"$PY" -Bu rung_trails.py
"$PY" -Bu rung_capture.py
"$PY" -Bu rung_graph.py
"$PY" -Bu rung_audit.py
"$PY" -Bu rung_pack.py
"$PY" -Bu rung_knockout.py
"$PY" -Bu rung_rank.py
"$PY" -Bu rung_report.py
"$PY" -Bu rung_long.py
"$PY" -Bu rung_run.py 50 blind direct work --tasks 4
"$PY" -Bu rung_run.py 50 guided direct work --tasks 4
"$PY" -Bu rung_cold.py export
TREE_PREFIX=2 "$PY" -Bu rung_cold.py cold --tasks 4
```

The [development runner](rung_matrix.py) enumerates 39 configurations including the two old recursive comparisons and separate PLE and vocabulary interventions. Use `rung_matrix.py --tasks 4 --models 0` to collect completed results without launching inference. The default batch runs up to five missing configurations through the six domains. A missing result never earns a failure or success. The [matched ablation runner](rung_ablate.py) accepts the same model arguments as the main runner with `work --tasks 4`. Interpretation requires an intact task success, a loss under the removal, a matched control, and demonstrated recovery on restoration.


## Fifty percent diagnosis

The follow-up holds the cut at 2,621,440 of 5,242,880 routed channels. Each 50% resident bank has 18,952,451,236 logical text parameters including the intercepts, plus 20,480,458,752 PLE coefficients. The [blind receipt](out/neuron_tree/rungs_v1/runs/50-blind-direct/frozen.json) separately records 7,864,320 padding coefficients and a 7,763,271,840-byte routed bank including affine metadata. These are resident interventions. No standalone 50% export or speedup has been established.

| Seed 73 development G4 | Initial | Amendment | Generated tokens | Inference seconds | Observed behavior |
|---|---|---|---:|---:|---|
| [Original blind transfer](out/neuron_tree/rungs_v1/runs/50-blind-direct/long/seed73/G4.metrics.json) | Fail | Fail | 209 | 201.6 | Read the file, malformed generation, then repeated reads |
| [Original guided transfer](out/neuron_tree/rungs_v1/runs/50-guided-direct/long/seed73/G4.metrics.json) | Fail | Fail | 2,427 | 202.7 | Exact generation cycles both times |
| [Identical blind deletion](out/neuron_tree/rungs_v1/runs/50-blind-delete/long/seed73/G4.metrics.json) | Fail | Fail | 2,329 | 173.8 | Two file calls, two protocol errors, no answers file |
| [Identical guided deletion](out/neuron_tree/rungs_v1/50-guided-delete.log) | Interrupted | — | — | — | The memory safeguard interrupted decoding |

The initial transfer used router probabilities as upstream features. It tested local recovery with an intercept per parent, with no estimate of the response of downstream readers to changing a parent's activation-dependent write. A failure of that method does not resolve the original endpoint question.

### Are early writes undervalued?

[Repricing](rung_prices.py) multiplies all prices within an expert by the same factor. The adaptive sequence inside each family is unchanged. The heap still chooses one removal globally. On [independent diagnostic routes](out/neuron_tree/rungs_v1/fifty/selection.json) the fraction of positions that encounter any block with router-weighted width at most 64 was 97.06% for blind and 41.17% for guided. Scaling by the squared gain at the next mixers increased these to 98.29% and 71.45%. The bottleneck moved.

[Family normalization](rung_relative.py) divides by each expert's median original uncentered weighted channel write energy. The [relative version](out/neuron_tree/rungs_v1/fifty/relative.json) reduced this diagnostic to zero. The [per-route version](out/neuron_tree/rungs_v1/fifty/per-route.json) multiplies the result by total squared route weight to put demand back in. It gave 1.32% and average effective widths of 338, 316, 308 and 278 by physical quarter. On the native fit routes it retained 353 channels on average versus 281 with relative alone. These measurements use the reference router. No language observations enter the cost or reconstruction. Smoothing a bottleneck gives no guarantee of solving a task.

[Fixed ridge](rung_fold.py) uses the trace of the centered route-weighted Gram over all original channels divided by the original width in both scoring and reconstruction. Historical runs retain the old surviving-width penalty. The [independent tests](test_rung_metal.py) exercise empty, partially retained and intact families. Maximum relative differences across the checks were 2.05e-7 on CPU and 0.00177 on Metal.

### Endpoint intervention

[Branch test](rung_endpoint.py) changes the shared expert's down projection at block 17 while preserving its nonlinear activation. Remove channels in blocks 18 and 19 together. Keep other surrounding interventions fixed within this comparison. Compare head outputs, router scores, shared outputs and mixed MLP inputs in blocks 19 through 22. Fit on eight even native trajectories and check eight odd trajectories. A regularized regression toward block 20 proposes eight disjoint groups of parent writes. Positive and negative replays through the network estimate the response of every measured reader, including routing changes. The solver minimizes normalized squared error on every fourth position with damping. Score a fresh nonlinear pass on all positions in the held trajectories. Permute the fitted parent rows as a control and restrict the intervention to the first 64 positions to check for effects at later words.

This is a small, restricted solve around the sibling solution. The upstream prefix is native and the observers cover a subset of readers. A deletion through the original projections preserves source quantization while the transferred writes use packed projections. The comparison between sibling and endpoint has identical packing. The sibling run measures this branch as a diagnostic and leaves the model unchanged. Only the endpoint arm deploys the extra matrix.

The [measured branch](out/neuron_tree/rungs_v1/fifty/per-route-sibling-4bit/branch.json) produced the following mean normalized squared errors across 16 reader measurements.

| No transfer, source down precision | Packed siblings | Packed siblings plus fitted parent | Shuffled parent rows |
|---:|---:|---:|---:|
| 0.024223 | 0.024712 | 0.024831 | 0.024808 |

The fitted response reduced the fit-set residual norm by 0.61%, but all 16 held-out reader errors rose, by 0.48% on average using the aggregate error ratio. The prefix-only change reached later positions in every measured read. This establishes cross-word sensitivity only. The branch correction showed no transfer benefit and was kept out of the main run.

The [per-route sibling model](out/neuron_tree/rungs_v1/fifty/per-route-sibling-4bit/long/seed73/G4.metrics.json) made two valid file calls. It then entered exact cycles with periods of one and eight tokens across the two turns. It generated 947 tokens over 91.0 inference seconds and delivered no answer file. Fixing the ridge and broad width bottleneck together was insufficient. This comparison does not isolate the ridge effect.

### Earlier standalone attempt

Before the scope narrowed to 50%, the [cold-load trial](out/neuron_tree/rungs_v1/runs/96.875-blind-direct/cold/long/seed73/G4.metrics.json) failed both turns with exact cycles. It produced no tool call or answer file. The [manifest](out/neuron_tree/rungs_v1/runs/96.875-blind-direct/checkpoint/manifest.json) records a PLE-free, reduced vocabulary model with 2,956,498,048 coefficients including padding, plus quantization metadata and offsets. The export occupied 2,275,128,930 bytes. Its regenerated tensor payload was [retired](out/neuron_tree/rungs_v1/runs/96.875-blind-direct/retired.json) after testing to free scratch space. The receipts and full recipe remain. Further work here is restricted to 50%.

