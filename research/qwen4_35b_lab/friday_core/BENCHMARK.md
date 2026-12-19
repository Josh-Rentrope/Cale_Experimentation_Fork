# Friday core evaluation · December 16, 2026

**No candidate qualified for release.** C is retained as an experimental model. It tied A on arithmetic, had the most direct-answer successes in the native suite and abstained cleanly most often. It solved none of the five reasoning problems. It cannot be relied on for independent work.

## Reasoning first

| Model | Arithmetic | Core | Native | GSM8K | BFCL | Topia | Tool calls in Topia |
|---|---:|---:|---:|---:|---:|---:|---:|
| U17D, 2.96B | 1/8 | 1/6 | 1/7 | 0/12 | 0/12 | 0/6 | 0 |
| A, 2.96B | 2/8 | 1/6 | 1/7 | 0/12 | 0/12 | 0/6 | 0 |
| B, 4.45B | 1/8 | 1/6 | 1/7 | 0/12 | 0/12 | 0/6 | 0 |
| C, 4.45B | 2/8 | 1/6 | 2/7 | 0/12 | 0/12 | 0/6 | 0 |
| Qwen3.5-4B BF16 | — | — | — | 10/12 | 9/12 | 0/6 | 33 |
| Friday target | 7/8 | 5/6 | 6/7 | | | 4/6 | |

The core pass in every Cale row was the open-book item. Every native pass was a direct response. The comparison model was tested with its own chat template on the common external and Topia tasks. Dashes indicate Qwen4-specific tests that were not run on Qwen3.5. External comparisons show a substantial reasoning and tool-use deficit.

The M5 battery uses deployment precision. The historical U17D fused evaluation scored 2/6 core. The matched rerun scored 1/6, consistent with the independent cold Topia record. U17D's six-domain result comes from its previously saved seed 42 run. A, B, C and Qwen3.5 ran here. Each task used Topia's single-agent configuration, greedy decoding, reasoning off, the existing task-specific step and token limits and offline search. Sessions that yielded to other jobs were restarted. Only complete task records count.

On inspection, A, B and C echoed instructions or described actions without executing them. No requested artifacts were present. Two checks already passed on the untouched debugging fixture. Those checks are included in the mean subcheck score of 0.104 for all three. Qwen3.5 scored 0.215, made edits and produced a procurement report that passed four of six checks. No model passed a complete domain.

The separate Pathways open interview scored C at 3/18 against the saved parent's 13/18, the parent without PLE at 4/18 and a stabilized Stage 1N run at 9/18. The latter three are historical H100 results, so these comparisons are directional. C answered both a jar-count question and its follow-up with 25, where the answers were 5 and 9. C scored 0/3 on fresh seed 20261219 variants of the animation, math and scheduling tasks. These were the three tasks with changed prompts or fixtures. The open interview is not independent blind sign-off. No candidate passed the reasoning gate for the sealed interview.

## Knowledge separation

| Model | Correct closed-book recall | Fabrications | Dodge or loop | Clean abstention | Entity copy |
|---|---:|---:|---:|---:|---:|
| U17D | 0 | 12 | 1 | 0 | 0/6 |
| A | 0 | 10 | 2 | 1 | 0/6 |
| B | 0 | 11 | 1 | 1 | 0/6 |
| C | 0 | 10 | 0 | 3 | 1/6 |

The first four columns partition 13 claim-first trivia probes. Zero observed recall cannot establish knowledge separation, especially given the fabrication rate.

## Extraction and numerical checks

The BF16 backbone and NF4 expert cache came from the local Qwen4-35B-A3B kit. Each arm used zero SGD steps. The exported weights use BF16 with 1,728 FP32 DeltaNet stability parameters. Reconstructing NF4 experts prevents an end-to-end zero-quantization claim.

All candidates used 36 layers, hidden width 2,048, 32,768 vocabulary entries, top eight original routes with dropped mass left unnormalized, a 768-wide fallback and a rank-192 correction. The same PAFC spec used 106 training conversations and 50 matched counterfactual pairs. All 114 conversations comprised 16,304 remapped tokens with 18 native tool calls and five tool results. The eight held-out conversations selected ridge strength by family. Shared tool instructions stayed in context with zero regression weight. The 24 fixed external prompts had no exact calibration matches. No claim is made about the parent model's pretraining data.

A follows the U17D layer schedule and applies rank-128 hyperconnection fits using the post-SiLU activation. B and C retain the full mixers and attention projections except for the rank-192 DeltaNet gate. Both inherit the lab's PLE-off shared-expert stabilization. This scales original layers 0 and 1 by 0.5 and 0.25, disables the shared branch in layer 2 and skips layer 3 with the depth schedule. The remaining native shared branches participate in the geometric residual fit. This differs from a strictly untouched shared-expert backbone.

| Arm | Experts × channels | Parameters | Mean held-out dropped mass | Held-out residual ratio |
|---|---|---:|---:|---:|
| A | U17D schedule | 2,961,235,520 | 19.37% | 0.766 |
| B | 256 × 48 | 4,449,623,616 | 0.00% | 0.749 |
| C | 128 × 96 | 4,449,623,616 | 13.04% | 0.799 |

These are layer means. The ratio measures remaining validation error relative to the uncorrected expert residual. B preserved every route and had the lowest ratio, yet it failed all five reasoning items. Router coverage alone is insufficient.

The three exports and U17D matched Topia's top choice on all ten prefill and cached positions using the research deployment-precision adapter. Maximum relative logit L2 error was 0.000130 or less. A and C matched their pre-export logits bit for bit. B's original fused comparison differed in 54,218 values. Replaying only the final seven expert transposes reproduced the discrepancy. Canonical contiguous matrices and the deployment-precision replay both produced zero differences. The original fused research kernel remains a different arithmetic path.

## Follow-up with all 36 native shared experts intact

I repeated the two 4.45B extractions with all native shared projections preserved. For each model, all 144 branch tensors matched the source backbone exactly. Both used the original common purification spec. Native shared projections were excluded from the correction fit. These are in-memory research screens with deployment rounding, separate from the cold checkpoint results above.

| Arm | Parameters | Dropped mass | Arithmetic | Core | Native | Correct recall | Fabrications | Dodge or loop | Clean abstention |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| B full | 4,452,771,392 | 0.00% | 2/8 | 1/6 | 1/7 | 0 | 8 | 5 | 0 |
| C full | 4,452,771,392 | 9.72% | 3/8 | 1/6 | 1/7 | 0 | 6 | 7 | 0 |

Both failed all five reasoning questions, made no valid native tool calls and failed all six entity-copy items. Restoring the branches did not recover general reasoning. Neither screen advanced to export, external testing, speed testing or release. Their records are in B/B_full.screen.json and C/C_full.screen.json. The packaged model is the stabilized C. On a fresh package-only smoke test it returned 44 for three rows of eight trees with four damaged. The correct answer was 20.

## Generation measurements

| Topia model | Single decode tokens/s | Three-lane total tokens/s | Three-lane wall tokens/s | Peak Metal GB |
|---|---:|---:|---:|---:|
| B, earlier measurement | 12.99 | 24.21 | 20.59 | 9.64 |
| C | 17.64 | 16.78 | 14.36 | 9.65 |
| Target | 15 | 35 | | ≤12 |

The three-lane test used one shared model and three different prompts capped at 96 tokens. B emitted 218 tokens and C emitted 123. Early stopping reduces the measured aggregate. Peak Metal memory covers both generation calls after loading. No dedicated speed rerun was made for A after it failed reasoning. These measurements do not establish a throughput advantage at comparable accuracy.

The frozen sample indices and source checksums are recorded in external-subset.json. GSM8K uses a final numeric #### answer. BFCL uses Topia's strict call parser and acceptable parameter values on simple Python cases. Scores refer to those fixed subsets only. Model-specific JSON files contain the sampled outputs and verifier results.
