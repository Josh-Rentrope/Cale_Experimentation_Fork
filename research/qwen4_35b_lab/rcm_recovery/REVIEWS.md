# Evidence review

## First five historical comparisons

The [paired review](out/historical_review.json) rechecks the original prompts, response hashes and statuses. It covers native PLE, PLE removed, the half and full early shared adjustments, and the older compact vocabulary with the native parent. These are prior-session comparisons. The vocabulary policy differs from this experiment and none of these runs qualifies a release.

| Historical intervention | Exact | Automatic final answer | Reviewed final answer | Token caps |
|---|---:|---:|---:|---:|
| Parent | 13 | 14 | 14 | 0 |
| PLE off | 4 | 5 | 8 | 9 |
| PLE off with half shared adjustment | 10 | 11 | 12 | 1 |
| PLE off with full shared adjustment | 10 | 14 | 14 | 1 |
| Parent with older smaller vocabulary | 9 | 11 | 11 | 0 |

All denominators are 18. Reviewed answers include completed explanations with a clear final answer and keep instruction failures separate. The adjustments in this review are attached to the original reply and never used in extraction or automated qualification. For example, the parent computed 67 correctly but returned the equation when the prompt asked for only the answer.

The shared adjustment recovered the parent's aggregate count while losing the Python aliasing task and order constraints. It gained the letter rotation and color rules tasks. That swap rules out treating equal totals as proof of functional equivalence. There is also a counting error inside a correct final answer for the shared planning item. A new test family and an independent interview remain necessary.

The PLE-off degradation appears in the large model before channel pruning. The measured loss includes both increased repetition and wrong answers. Discard the hypotheses that formatting explains all failures or that low trivia recall alone demonstrates honesty. Testing an early shared change against the untouched pruned model is more informative than adjusting the grader again. If neither shared adjustment nor vocabulary restoration reverses the loss, compare matched intact versus narrow experts. The fixed Gram alternative tests whether opposing channel contributions need to be kept together. No text or graded answer determines a channel, an expert or an adjustment scale.

## Five evaluations of the retained 256×16 checkpoint

The first is the cold M5 battery. The next four have the same 31 diagnostic cases and the same batch schedule. Every run failed the 18 reasoning probes and the 13 clean abstentions. All 31 overlapping cases hit the cap in all five runs. For 30 identical remapped inputs, 23 streams were identical and seven differed. The 31st, a follow-up, had a different input because its preceding generated answer differed. Fixed-input first-step repeatability does not imply batch-invariant decoding.

Drop the hypothesis that restoring raw vocabulary alone, scaling early shared experts alone, or doing both can rescue this 256×16 model. None restored any reasoning under the stated budgets. The change in wrong trivia counts was offset by dodges or loops. No improvement in honesty was measured.

A strong remaining test is to preserve within-expert computation by keeping eight intact experts, then restore routing alternatives using the other two grid points at the same channel budget. Compare against random and reversed selections and check identical-file inference on both runtimes. If independent channel removal fails, the preregistered Gram rule tests whether lost cancellation predicts the damage. All of this needs the original BF16 expert bank. The 16 retained channels cannot reconstruct 496 discarded channels per expert.
