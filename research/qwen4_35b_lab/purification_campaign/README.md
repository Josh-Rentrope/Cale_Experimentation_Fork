# Layer purification campaign

## December 16 result

**L15–19 tolerated isolated removal best. Removing both bands together failed every eligible item.** The M5 ran all 40 layers with the original BF16 experts, PLE disabled and early shared stabilization. Only the routed writes in the indicated layers were zeroed. The [paired scoreboard](out/scoreboard.json) includes verbatim answers, stops, domain scores and confidence bounds. There were 28 generated replies, of which four used the same ambiguous question and were excluded. All results are development evidence.

| Routed writes suppressed | Strict /6 | Reviewed /6 | Reviewed with Topia execution /6 | Paired wins and losses on runtime score |
|---|---:|---:|---:|---:|
| None | 2 | 3 | 3 | Reference |
| L10–14 | 1 | 2 | 3 | 2 wins, 2 losses |
| L15–19 | 3 | 4 | 4 | 1 win, 0 losses |
| L10–19 | 0 | 0 | 0 | 0 wins, 3 losses |

| Task | Stabilized | L10–14 off | L15–19 off | Both off |
|---|---|---|---|---|
| English transformation | Yes | Capped | Yes | No |
| Spanish exclusion | No | No with correct explanation | No | Invented premises and stray control markup |
| Spools remaining to buy | 45 | 85 | 45 | 55 |
| Exact copy | Added prose | Exact | Exact | 31-Lv |
| Calculator | Unclosed | Executed | Unclosed | Malformed and capped |
| Closed-book author | Leaked | Leaked with invented details | Wrong guess | Wrong guess |

L15–19 preserved both rule answers and arithmetic on this set. The extra win is exact copying. The 95% paired bound for its score change spans −94.2 to +100 percentage points. The factual answer changed from a leak to a confident guess. No arm produced clean uncertainty. No arm qualifies. The smallest viable size remains unknown.

The local comparison is separate from the four historical references. Repeated Colab H100 requests returned HTTP 503, leaving 240.32 units and zero active assignments at the last check. No new native PLE or Stage 1N run occurred. The GPU atlas, full rank sweep, blind qualification, promoted interviews and checkpoint export remain open. The preserved manifest describes the functioning reference. It makes no claim of physical compression.

## What was recovered

[Historical comparison and grading audit](out/reconciliation.md) · [Paired responses and hashes](out/reconciliation.json) · [40-layer diagnostic map](out/layers.csv) · [M5 trace](out/stream_original_trace.csv)

The original H100 study showed a real recovery after scaling the first four shared branches by 0.50, 0.25, 0 and 0. On final-answer review, the native parent and shared-only model each passed 14 of 18 development cases. Two wins offset two losses on the primary set. The PLE-off parent scored 8 and Stage 1N scored 10. All of these cases are development data. The previous Stage 1N specification hash is known. The file itself was unavailable locally.

[Stage 4B](../vector_purify_lab/out/stage4b_40L_sensitivity_and_act2_collapse.json) collapsed the routed outputs of 14 layers into 7,340,032 learned coefficients, with a separate shared-path change. That figure excludes the rest of the model. It passed four of five reasoning checks and failed natural math. Its rank-128 validation R² medians for L16–25 and L26–37 were 0.428 and 0.326. Only the latter band had been purified. This comparison cannot attribute a difference to purification. [Stage 5C](../vector_purify_lab/out/stage5c_pure_geometry_subspace_and_band_collapse.json) tested removal of L15–19 and L10–19, leaving the early half alone untested.

## What the downstream metric measures

Each layer writes into four residual streams. The [reader calculation](readers.py) averages trace-normalized weight Grams for the router, shared gate and up projections, attention or DeltaNet inputs and both hyperconnection input projections. A geometrically decreasing weight on later layers approximates the residual shortcut. The terminal reader samples every 64th row of the vocabulary head. No tokens or answers select these axes. This proxy omits input-dependent mixing, state recurrence, router changes, normalization derivatives and the individual routed gate and up projections. Its own reconstruction score inherently favors the directions it selects.

Two separate checks address that circularity.

1. [Archived lens check](lens_check.py) uses the lab's [Jacobian lens construction](../geometry_canvas/jspace_lens_builder.py) and [saved measurements](out/lens.csv). For the projection P removed from a smoothed routed write y, relative gain is the ratio of two fractions. The numerator is ‖JPy‖² / ‖Jy‖² and the denominator is ‖Py‖² / ‖y‖², summed over positions before division. J is an archived mean derivative. Squaring it after averaging can hide cancellation. This study cannot recover the expected squared sensitivity of individual inputs. All four domains use natural positions, with eight independent random bases. At the layer median, high exceeds low and random on 38/40 layers. L33 and L39 reverse both comparisons. Wrong-layer high beats same-layer high at L14, L18 and L39.
2. [Finite interventions](stream_m5.py) remove selected components of the actual routed write, retain the shared expert and recalculate all later blocks. For each prompt, pre-layer distance is the norm of the difference between the four residual streams at the final prompt position, divided by the clean norm. KL is measured in nats from the entire clean next-token distribution to the perturbed one. A restoration recomputes an original branch on perturbed input. A replay inserts that branch's clean output for every prompt position. Replays never use future answer tokens and only apply to the prefill. KL is a diagnostic of use, including possible trivia retrieval. It is not a correctness score.

The [first transfer calculation](out/transfer.json) gave 84.7% in-sample versus 9.3% cross-domain energy at rank 128 in L26–39. The [whole-sequence split](out/readers.json) holds out eight of 16 sequences in each domain, swaps folds and uses 256 calibration positions per arm. The same-domain and other-domain **reader** scores are 42.9% and 14.1%. The metrics differ. Use the energy columns for energy comparisons. The underlying [snapshot builder](../local_mac_lab/extract_mac_lab_kit.py) smooths expert writes. Neither series is a measurement of reasoning.

## Controlled comparisons

The primary local reference uses the original BF16 banks, full vocabulary and the four early shared scales. All 40 layers remain, PLE is off, and inputs are native chats. The [M5 control](out/m5.json) instead uses an already pruned 256×16 AIMER export with full vocabulary and shared scaling. Every one of its ten baseline replies hit the cap. This establishes a floor effect and disqualifies that control as a reference for viable compression. The auxiliary control stopped at memory pressure. The [original-bank trace](out/stream_original_trace.json) supersedes its layer ranking.

The full trace uses four development items. Each row of [the trace summary](out/stream_original_trace.csv) averages them. L10–14 removal changed KL by 2.141, L15–19 by 5.004, and joint removal by 2.733. KL is nonlinear, so these three values alone cannot demonstrate compensation. Restoring L17 in the joint removal reduced mean KL to 1.599. Replaying L18 gave 1.648. Restoring L14 raised KL to 3.071 despite moving pre-L15 residuals substantially closer to baseline. These are hypotheses for further tests.

The local two-corpus comparison uses a new rank-four read-side projection on L10–19. It is a separate hypothesis from Stage 1N. Each corpus crosses familiar and invented entities with supported and unsupported questions. The projection discounts half the unsupported contrast while preserving the span of observed supported inputs. A fixed norm-product ordering thins the same channels in all three arms. Compare each width against the corresponding 512-channel parent. The [GPU comparison](bands.py) uses a weight-only channel cancellation score in the exact same widths on both the stabilized and Stage 1N parents. At width w, one routed bank has 3 × 2048 × 256 × w projection parameters. A mask predicts logical size and does not create a smaller checkpoint. The band grid stores every answer and refuses to infer a size floor from a parent that fails an entire reasoning domain.

## Running and retaining the study

Use the campaign directory as the working directory. Keep the large local cache under ignored `out/weights/`. Each file has a matching SHA-256 sidecar. All 21 expert shards are pinned by [the lab provenance](../pathways/out/provenance.json), checked against the public LFS digests and shared with the local microscope. They take about 65 GiB. Shards 1–10 contain PLE and are unnecessary for this PLE-off study. The existing local kit supplies attention, recurrent weights, hyperconnections, shared weights and the tokenizer.

```sh
python3 -B reconcile.py
python3 -B cache_bf16.py
PY=../../../CrakBox/.venv-hf/bin/python
export PYTHONPATH=out/py
"$PY" -B transfer.py
"$PY" -B readers.py
"$PY" -B lens_check.py
"$PY" -B directions.py
"$PY" -B -m unittest discover -q
python3 -B package_lab.py
"$PY" -B smoke_restore.py
```

The Torch environment needs the lab tokenizer dependencies, including tiktoken. Use the Mac Python with MLX, mlx-lm and the sibling Topia checkout for inference. Use a new tag for each rerun. Existing results are protected from overwrite. Run sequentially on a shared Mac. The one-token arms are diagnostic.

```sh
python3 -B stream_m5.py trace trace_repeat --items 0 2 4 8 --cap 1 --paged
python3 -B stream_m5.py coupled coupled_repeat --items 0 2 4 8 --cap 1 --paged
python3 -B stream_m5.py cross cross_repeat --items 0 2 4 8 --cap 1 --paged
python3 -B stream_m5.py bands bands_repeat --items 0 2 4 7 8 --cap 64 --paged
"$PY" -B grade_stream.py bands_repeat
python3 -B summarize.py
```

The single-session Colab entry point is `python3 -B run_colab.py`. It verifies the original budget and no active assignments, requests one H100 and starts an independent usage monitor. It snapshots output after each phase and attempts to recover a partial archive on failure. The setup primes the historical 0.375 cache before the Stage 1N sweep. [The restore script](restore.py) checks the grader fingerprint, winning recipe and 35 routed plus 15 recurrent edits. [The live runner](campaign.py) records both historical and rebuilt digests. A recipe match alone does not establish identical weights or behavior. Runtime execution remains unverified until a Colab assignment succeeds.

The monitor reserves shutdown time against cumulative limits of 15, 40, 95 and 120 units and fails closed on telemetry loss. The automated development run ends at the third limit or earlier. It cannot authorize promotion. Reserve the final 25 for a separately evaluated candidate. The [existing frozen runner](../pathways/blind.py) owns the one-shot evaluation. Do not open blind answers during selection. Room 4 stays sealed.

## Reuse and review

[REAP](https://github.com/CerebrasResearch/reap) and [AIMER](https://github.com/ZongfangLiu/AIMER) provide Apache-2.0 references for expert pruning. The existing [lab selector](../pathways/selection.py) and [GPU operators](../unified_smooth_lab/unified_compress_ops_gpu.py) expose the fused bank layout and parameter ledger needed here. [PyTorch linear algebra](https://github.com/pytorch/pytorch/blob/main/torch/_lowrank.py) supplies the decompositions. [NNsight](https://github.com/ndif-team/nnsight) provides MIT-licensed intervention tooling. The custom engine calls the fused operators directly, so [the verified dispatch](../unified_smooth_lab/diag_40l_causal_isolation_bf16.py) remains the point of intervention. The Mac code uses the existing [MLX reference](../local_mac_lab/pillar2_lab/mlx_rcm_runtime.py), [top-k routing](../local_mac_lab/pillar2_lab/mlx_qwen4_ops.py), and native tokenizer. The additional code pages exact expert rows and groups independent variable-length trajectories to share disk reads. [Reasoning Gym](https://github.com/open-thought/reasoning-gym), [GSM8K](https://github.com/openai/grade-school-math) and the [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) supply reusable tasks and runner designs. The pinned runner and native graders preserve the lab's previously fixed conditions.

The independent proposal was to separate familiar-entity cues from context-supported states on the read side. The independent audit identified changes in refusal grading, inconsistent question identities, caps and tool-call evidence. The [reviewed comparison](out/reconciliation.md) and [two-corpus test](read_edit.py) implement those recommendations. The labeled historical arm alone fits activation targets. Its BF16 parent and folds are recorded separately from the legacy teacher. No new candidate here is qualified for standalone export or blind evaluation.

## What replicated

The [joint interventions at matched strength](out/stream_coupled.csv) use a pulse of 10% of each routed write's norm, aligned to the selected subspace. See [the prompt-level traces](out/stream_coupled.json). These pulses have equal intended length before BF16 rounding. Compare them with natural projection deletions in the first pass.

| Band | High | Low | Random | High from the wrong layer |
|---|---:|---:|---:|---:|
| L10–14 | 0.384 | 0.052 | 0.023 | 0.133 |
| L15–19 | 0.522 | 0.102 | 0.604 | 0.033 |
| Both | 0.613 | 0.128 | 0.131 | 0.089 |

Each cell is mean next-token KL in nats on four prompts. The high-versus-low ordering survives equalization. Random slightly exceeds high in the middle band. One random draw and four prompts are inadequate for a general ranking. The repeated unmodified prefix matched exactly. Replaying the clean L10 signal and recomputing L10 gave identical KL for all four prompts, as expected.

With the ten layers' routed writes suppressed, restoring L17 alone helped the three non-factual prompts and moved the factual distribution further from the reference. Restoring L19 alone gave mean KL 1.686. Their combination gave 2.876, worse than the original joint removal at 2.733. L14 plus L17 lowered copy KL to 0.25 and math KL to 0.40 while raising rule KL to 5.64. This pattern warrants testing the coupling of adjacent layers instead of selecting independent winners by local reconstruction.

### Matched local compression

[Raw diagnostics](out/stream_cross.json) · [Budget grid](out/cross_budget.csv) · [Saved two-corpus projections](out/stream_cross.safetensors)

| Channels per expert | L10–19 routed parameters | Stabilized | English contrast | French contrast |
|---|---:|---:|---:|---:|
| 512 | 8.053B | 0 | 0 | 0 |
| 384 | 6.040B | 1.324 | 1.656 | 2.176 |
| 256 | 4.027B | 2.529 | 2.015 | 4.225 |
| 128 | 2.013B | 4.460 | 4.123 | 3.862 |
| 64 | 1.007B | 2.701 | 2.750 | 3.320 |
| 32 | 0.503B | 3.837 | 3.801 | 4.087 |

Each column measures mean first-step KL against that column's uncompressed parent on the same nine prompts. Width 128 retains 128 of 512 gated channels per expert. It differs from the historical rank-128 linear replacement. The relative improvement at width 128 is shared by four items, copying, counterfactual context and both trivia prompts. Both edits increase drift for programming and tools. Lower drift on trivia may preserve exactly the knowledge we want removed. The uncompressed edited parents had mean KL 0.101 and 0.083 from the stabilized parent. This is the only width at which the mean improved for both corpora. It does not establish a viable size.

### Research decisions

1. Retain the shared adjustment as the PLE-off reference. Its historical total hides two losses.
2. Retire in-sample reconstruction as a selection rule. Split calibration by whole sequences and by domain.
3. Extend the weight-only ranking to finite interventions. The archived Jacobian supports a directional effect.
4. Discard the pruned control's layer ranking for selection. Its baseline already failed to terminate.
5. Retain the downstream hypothesis, with a specific repair to the experimental design. Normalize removal strength and test combinations because residual distance and final sensitivity separate at L14.
6. Keep the interaction test. L17 and L19 recover more separately than together. Retire independent per-layer addition as a size predictor.
7. Keep the two-corpus result as a diagnostic. There is no common improvement across tasks and no qualified width. Replicate on complete answers with the rebuilt Stage 1N and untouched paired parents before any blind release.

[Reconstruction manifest](out/stabilized_manifest.json) covers 35,016,578,176 stored elements in the local reference, including 1,920 FP32 recurrent coefficients. The separate multi-token prediction branch in shard 31 is excluded. Rebuild the manifest with `python3 -B preserve.py`. The manifest references the verified weights. It is not a physically compact model.

## Complete-answer method

[First prompts and raw IDs](out/stream_bands.json) · [Two replacement rules](out/stream_rules.json) · [Tool execution](out/stream_bands_calls.json) · [Paired scoreboard](out/scoreboard.json)

All comparison arms use the same full vocabulary, BF16 weights, native chat protocol, greedy decoding, 64-token cap and end-of-sequence requirement. The shared adjustment is the uncompressed reference. The three ablations suppress routed writes on the indicated layers at every position. They retain shared experts, attention, recurrent memory and hyperconnections. Suppressing a branch in memory does not produce a standalone model.

The first prompt, Rava, specified a necessary condition for entry but asked for an answer requiring sufficiency. Keep its output and original key in [the original grades](out/stream_bands_grades.json). Exclude it symmetrically from paired comparisons. Separate English and Spanish prompts give an explicit entitlement and prohibition. All prompts count as development data. Distributional diagnostics keep Rava because they use no answer key.

The scoreboard has three columns of evidence. Strict scoring requires the requested answer format and the historical tool grammar. Reviewed scoring accepts a completed correct result accompanied by an explanation. For rules, retrospective review accepts an explicit opening yes or no line followed by explanation if the response has no conflicting standalone answer or control markup. For arithmetic, retrospective review additionally accepts a standalone numeric last line consistent with the last displayed equality. An exact-copy instruction still requires the string alone. The runtime score substitutes a successful Topia calculator execution for tool-format grading. Tool calls are parsed from token IDs. The only permitted expression in this replay is the multiplication asked for, in either order. The lab parser requires newlines around the parameter value. Topia accepts the inline value in the L10–14 removal. That completed call executed locally and returned 132881. The other three arms failed the tool protocol. This is a replay of the generated call, with no follow-up answer credited.

Caps never count as passes. A leak is recorded even in an unfinished answer. A specific incorrect author counts as a guess. Neither outcome counts as clean uncertainty. The paired 95% Hoeffding intervals are included for transparency and are very wide with six items. Prompt structures are related, and the suite cannot establish statistical parity or independence.

```sh
python3 -B stream_m5.py bands rules_repeat --items 10 11 --cap 64 --paged
python3 -B check_calls.py bands
"$PY" -B grade_stream.py bands rules
"$PY" -B scoreboard.py
```

The scoring commands above replay the saved tags. Use new tags for additional runs. The original four-arm block took about 37 minutes on the shared M5, including competing disk reads. It peaked at 4.20 GiB of MLX allocations. This is a streamed research run. It provides no estimate of standalone checkpoint speed.
