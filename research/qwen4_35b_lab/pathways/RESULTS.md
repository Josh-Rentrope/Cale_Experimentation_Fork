# H100 development results

No model qualified for blind evaluation or deployment. The original scored 8/12, the purified Stage1N source scored 5/12, and the standalone 2,999,600,704-parameter reload scored 0/12. The best existing sub-3B checkpoint in this screen was U17D at 3/12.

For example, the original answered 68 to the tray problem. Stage1N answered 86. The 3B extraction repeated the instruction and hit the limit. The original counterfactual computed 67 but included an explanation, so it failed strict format grading.

All scores below use open prompts. The 300-problem blind test remains sealed.
Each primary score covers two items in each of six domains. The six secondary checks cover changed wording, changed facts, supplied evidence, abstention and two dialogue turns. A response that hits its token limit fails. Full responses and labels are linked in each row.

## Direct answers with up to 64 tokens

| Run | Parameters | Correct /12 | Checks /6 | Capped | Wins | Losses |
|---|---:|---:|---:|---:|---:|---:|
| [parent](out/parent.json) | — | 8 | 5 | 0 | 0 | 0 |
| [no_ple](out/no_ple.json) | — | 3 | 1 | 9 | 0 | 5 |
| [parent_vocab_only](out/parent_vocab_only.json) | — | 6 | 3 | 0 | 0 | 2 |
| [stage1n_1.0](out/stage1n_1.0.json) | — | 5 | 4 | 0 | 1 | 4 |
| [stage1n_0.5](out/stage1n_0.5.json) | — | 5 | 4 | 0 | 1 | 4 |
| [stage1n_0.0](out/stage1n_0.0.json) | — | 5 | 4 | 0 | 1 | 4 |
| [stage1n_plus_native](out/stage1n_plus_native.json) | — | 5 | 4 | 0 | 1 | 4 |
| [stage1n_plus_sparse](out/stage1n_plus_sparse.json) | — | 5 | 4 | 0 | 1 | 4 |
| [raw_plus_sparse](out/raw_plus_sparse.json) | — | 2 | 3 | 4 | 0 | 6 |
| [shared_only_1.0](out/shared_only_1.0.json) | — | 5 | 5 | 1 | 2 | 5 |
| [shared_only_0.5](out/shared_only_0.5.json) | — | 5 | 5 | 1 | 1 | 4 |
| [stage1n_depth_only](out/stage1n_depth_only.json) | — | 4 | 3 | 0 | 1 | 5 |
| [stage1n_vocab_only](out/stage1n_vocab_only.json) | — | 5 | 3 | 0 | 1 | 4 |
| [stage1n_vocab_depth](out/stage1n_vocab_depth.json) | — | 4 | 2 | 0 | 1 | 5 |
| [u17d_1_36l_raw32k_milestone1_sub3b_bf16](out/u17d_1_36l_raw32k_milestone1_sub3b_bf16.json) | 2,961,235,520 | 3 | 2 | 0 | 1 | 6 |
| [u20_1_32l_untouched_attn_sub1p8b_bf16](out/u20_1_32l_untouched_attn_sub1p8b_bf16.json) | 2,172,762,944 | 0 | 1 | 0 | 0 | 8 |
| [u20_3_32l_zerorouter_sub1b_bf16](out/u20_3_32l_zerorouter_sub1b_bf16.json) | 599,016,256 | 0 | 0 | 0 | 0 | 8 |
| [u23_crown_36l_rawhc_anchormoe_sub3b_bf16](out/u23_crown_36l_rawhc_anchormoe_sub3b_bf16.json) | 2,970,738,240 | 2 | 2 | 0 | 1 | 7 |
| [ple_norm1](out/ple_norm1.json) | — | 2 | 2 | 6 | 0 | 6 |
| [ple_norm4](out/ple_norm4.json) | — | 3 | 3 | 4 | 0 | 5 |
| [ple_norm8](out/ple_norm8.json) | — | 3 | 4 | 1 | 0 | 5 |
| [ple_head1](out/ple_head1.json) | — | 4 | 0 | 6 | 1 | 5 |
| [ple_random1](out/ple_random1.json) | — | 2 | 3 | 7 | 0 | 6 |
| [experts_only](out/trials/experts_only.json) | — | 0 | — | 12 | 0 | 8 |
| [budget_7B](out/trials/budget_7B.json) | 6,997,427,776 | 1 | 0 | 15 | 0 | 7 |
| [budget_5B](out/trials/budget_5B.json) | 4,993,599,040 | 0 | 0 | 17 | 0 | 8 |
| [budget_3B](out/trials/budget_3B.json) | 2,999,600,704 | 0 | 0 | 18 | 0 | 8 |
| [budget_2B](out/trials/budget_2B.json) | 1,999,521,344 | 0 | 0 | 18 | 0 | 8 |
| [roundtrip_3B](out/roundtrip_3B.json) | 2,999,600,704 | 0 | 0 | 18 | 0 | 8 |

Wins and losses compare paired primary answers with the parent. Capped counts include secondary checks when present. Parameter counts for existing files come from tensor headers. Budget rows use the allocation ledger. An empty cell indicates a diagnostic intervention or an omitted check.

## Selection and restoration

The five layouts each retain 6,144 routed hidden channels per surviving layer. Router storage differs by up to 18 million parameters. The fixed 36-layer backbone consumes 1,712,449,088 parameters.

| Experts × channels | Balanced | Frequency | Random |
|---|---|---|---|
| 256x24 | [0](out/trials/balanced_256x24_restricted.json) / [0](out/trials/balanced_256x24_original.json) | [0](out/trials/frequency_256x24_restricted.json) / [0](out/trials/frequency_256x24_original.json) | [0](out/trials/random_256x24_restricted.json) / [0](out/trials/random_256x24_original.json) |
| 96x64 | [0](out/trials/balanced_96x64_restricted.json) / [0](out/trials/balanced_96x64_original.json) | [0](out/trials/frequency_96x64_restricted.json) / [0](out/trials/frequency_96x64_original.json) | [0](out/trials/random_96x64_restricted.json) / [0](out/trials/random_96x64_original.json) |
| 48x128 | [0](out/trials/balanced_48x128_restricted.json) / [0](out/trials/balanced_48x128_original.json) | [0](out/trials/frequency_48x128_restricted.json) / [0](out/trials/frequency_48x128_original.json) | [0](out/trials/random_48x128_restricted.json) / [0](out/trials/random_48x128_original.json) |
| 24x256 | [0](out/trials/balanced_24x256_restricted.json) / [0](out/trials/balanced_24x256_original.json) | [0](out/trials/frequency_24x256_restricted.json) / [0](out/trials/frequency_24x256_original.json) | [0](out/trials/random_24x256_restricted.json) / [0](out/trials/random_24x256_original.json) |
| 12x512 | [0](out/trials/balanced_12x512_restricted.json) / [0](out/trials/balanced_12x512_original.json) | [0](out/trials/frequency_12x512_restricted.json) / [0](out/trials/frequency_12x512_original.json) | [0](out/trials/random_12x512_restricted.json) / [0](out/trials/random_12x512_original.json) |

Across the 30 grid runs, 339 of 360 replies reached the token cap. Repeated questions across runs do not increase the number of independent problems.

Each cell shows the number correct under restricted routing followed by original routing with missing contributions zeroed. Including routers and the dense compatibility channel, these layouts store 3,072,509,504 to 3,090,499,136 parameters.
All layouts tied. The first balanced layout supplied a deterministic tie break. All five group restorations also tied, so the first two groups were used for the individual-layer checks. The experiment did not identify sensitive layers. The solver therefore received equal sensitivities.

See [all trials](out/trials.json), [restoration gains](out/sensitivity.json), [budget allocations](out/ladder.json) and [paired statistics](out/paired.json). The paired 95% Hoeffding bounds assume independent problems. These hand-selected items are correlated and too few to support population claims.

## Five-iteration reviews

| Through trial | Best correct in last five | Distinct sets of replies |
|---|---:|---:|
| [5](out/review_005.json) | 0 | 4 |
| [10](out/review_010.json) | 0 | 5 |
| [15](out/review_015.json) | 0 | 4 |
| [20](out/review_020.json) | 0 | 5 |
| [25](out/review_025.json) | 0 | 4 |
| [30](out/review_030.json) | 0 | 5 |
| [35](out/review_035.json) | 0 | 5 |
| [40](out/review_040.json) | 0 | 5 |
| [45](out/review_045.json) | 0 | 5 |
| [50](out/review_050.json) | 1 | 5 |

## Whole experts on the 40-layer purified source

The 256-expert control must reproduce all primary responses before the sweep proceeds. Each intervention keeps every channel in retained experts and changes no shared or attention weights.

| Run | Parameters | Correct /12 | Checks /6 | Capped | Wins | Losses |
|---|---:|---:|---:|---:|---:|---:|
| [whole_256_original](out/boundary/whole_256_original.json) | — | 5 | — | 0 | 1 | 4 |
| [whole_240_original](out/boundary/whole_240_original.json) | — | 4 | — | 0 | 1 | 5 |
| [whole_240_restricted](out/boundary/whole_240_restricted.json) | — | 5 | — | 0 | 1 | 4 |
| [whole_224_original](out/boundary/whole_224_original.json) | — | 4 | — | 0 | 0 | 4 |
| [whole_224_restricted](out/boundary/whole_224_restricted.json) | — | 5 | — | 0 | 1 | 4 |
| [whole_192_original](out/boundary/whole_192_original.json) | — | 4 | — | 0 | 0 | 4 |
| [whole_192_restricted](out/boundary/whole_192_restricted.json) | — | 4 | — | 0 | 0 | 4 |
| [whole_160_original](out/boundary/whole_160_original.json) | — | 4 | — | 1 | 0 | 4 |
| [whole_160_restricted](out/boundary/whole_160_restricted.json) | — | 4 | — | 1 | 0 | 4 |
| [whole_128_original](out/boundary/whole_128_original.json) | — | 3 | — | 1 | 0 | 5 |
| [whole_128_restricted](out/boundary/whole_128_restricted.json) | — | 4 | — | 0 | 0 | 4 |
| [whole_96_original](out/boundary/whole_96_original.json) | — | 3 | — | 0 | 1 | 6 |
| [whole_96_restricted](out/boundary/whole_96_restricted.json) | — | 4 | — | 1 | 1 | 5 |
| [whole_64_original](out/boundary/whole_64_original.json) | — | 3 | — | 3 | 1 | 6 |
| [whole_64_restricted](out/boundary/whole_64_restricted.json) | — | 2 | — | 0 | 1 | 7 |
| [whole_40_original](out/boundary/whole_40_original.json) | — | 1 | — | 4 | 0 | 7 |
| [whole_40_restricted](out/boundary/whole_40_restricted.json) | — | 1 | — | 1 | 0 | 7 |
| [whole_24_original](out/boundary/whole_24_original.json) | — | 0 | — | 3 | 0 | 8 |
| [whole_24_restricted](out/boundary/whole_24_restricted.json) | — | 0 | — | 6 | 0 | 8 |
| [whole_12_original](out/boundary/whole_12_original.json) | — | 0 | — | 7 | 0 | 8 |
| [whole_12_restricted](out/boundary/whole_12_restricted.json) | — | 0 | — | 11 | 0 | 8 |

## Diagnostic cold reload

The failed 3B configuration matched 17 of 18 live response strings after serialization and reload. [Manifest](out/roundtrip_manifest.json) and [comparison](out/roundtrip_summary.json).

