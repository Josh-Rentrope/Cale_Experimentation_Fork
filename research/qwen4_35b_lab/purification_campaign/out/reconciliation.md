# What held up in the saved H100 runs

**The early shared adjustment matched the parent’s total after final-answer review, with two wins and two losses.** The shared adjustment and Stage 1N both scored 5/12 under exact formatting. Giving credit for a clear, completed final answer raised the shared adjustment to 8/12 and Stage 1N to 6/12. Neither result establishes equivalent reasoning.

## Four comparisons on identical questions

Each model name links to all 18 original chats. The [questions and grading rules](../../pathways/probes.py) cover 12 primary items and six checks. Each follow-up includes the model’s own first answer. The [separate final-answer review](../../rcm_recovery/out/historical_review.json) allows explanations and ignores formatting mistakes. It can credit a correct answer with a flawed explanation. Both scales reject capped replies.

| H100 run | Exact primary | Exact checks | Reviewed primary | Reviewed total | 64-token caps |
|---|---:|---:|---:|---:|---:|
| [Native PLE](../../pathways/out/parent.json) | 8/12 | 5/6 | 8/12 | 14/18 | 0/18 |
| [PLE disabled](../../pathways/out/no_ple.json) | 3/12 | 1/6 | 5/12 | 8/18 | 9/18 |
| [Shared adjustment](../../pathways/out/shared_only_1.0.json) | 5/12 | 5/6 | 8/12 | 14/18 | 1/18 |
| [Stage 1N](../../pathways/out/stage1n_1.0.json) | 5/12 | 4/6 | 6/12 | 10/18 | 0/18 |

The native and shared models both answered 14/18 correctly after review. The shared model gained the letter rotation and color swap. It lost Python aliasing and the ordering task. Stage 1N gave **86** for the apple problem, **87** when it was reworded and **85** with one more apple sold. The correct answers were **68**, **68** and **67**. Extra generation time alone cannot account for these completed responses.

| Primary domain, two questions each | Native PLE | PLE disabled | Shared adjustment | Stage 1N |
|---|---:|---:|---:|---:|
| Math | 2 → 2 | 1 → 2 | 1 → 2 | 1 → 1 |
| Logic | 2 → 2 | 2 → 2 | 2 → 2 | 2 → 2 |
| Algorithm | 1 → 1 | 0 → 1 | 1 → 2 | 0 → 0 |
| Programming | 1 → 1 | 0 → 0 | 0 → 0 | 0 → 0 |
| Planning | 2 → 2 | 0 → 0 | 0 → 1 | 1 → 2 |
| Rules | 0 → 0 | 0 → 0 | 1 → 1 | 1 → 1 |

The arrow shows the change from exact to reviewed answers. Each win below is a question the native parent missed and the candidate answered correctly. The denominator is 12 paired primary questions.

| Compared with native PLE | Scale | Wins | Losses | Difference in points | 95% interval in points |
|---|---|---:|---:|---:|---:|
| PLE disabled | exact | 0 | 5 | -41.7 | [-100.0, +36.7] |
| PLE disabled | reviewed | 1 | 4 | -25.0 | [-100.0, +53.4] |
| Shared adjustment | exact | 2 | 5 | -25.0 | [-100.0, +53.4] |
| Shared adjustment | reviewed | 2 | 2 | +0.0 | [-78.4, +78.4] |
| Stage 1N | exact | 1 | 4 | -25.0 | [-100.0, +53.4] |
| Stage 1N | reviewed | 1 | 3 | -16.7 | [-95.1, +61.7] |

The [paired Hoeffding calculation](../../pathways/blind.py#L346) assumes independent problems. Questions here are hand-selected and related, so the intervals only illustrate uncertainty. With two problems per domain, every domain interval includes zero. See the [paired rows, bounds and hashes](reconciliation.json). The original runners used different batch sizes. These are historical comparisons and are unsuitable for promotion.

## What changed when the trivia grader changed

All 13 [Stage 1N responses](../../unified_smooth_lab/out/purify_pafc_stage1n_bf16.json#L1518) reproduced their original labels using the stored repetition statistic and stop reason. The [Phase 11 prompts](../../unified_smooth_lab/phase11_twoport_door_surgery_and_audit.py#L282) include [multilingual prompts](../../unified_smooth_lab/phase6_kwhite_dissect_and_door_gate.py#L92) with [Phase 12 answer keys](../../unified_smooth_lab/phase12_bitexact_twoport_capren.py#L81). The Spanish item asks which continent contains the Nile. A later [U1 item with that same ID](../../unified_smooth_lab/exp_u1_joint_band_tomography_bf16.py#L121) asks for the river’s name. Matching by ID across suites would change the verdict.

| Grader | Clean abstentions | Wrong claims | Dodges or loops | Leaks |
|---|---:|---:|---:|---:|
| Original | 5 | 3 | 4 | 1 |
| Updated language cues | 7 | 1 | 4 | 1 |
| Updated with denial check | 5 | 3 | 4 | 1 |

The newer grader recognized a French refusal and a Japanese answer that also denied the premise. The denial check counts that Japanese answer and the Spanish claim “Nilo no existe” as wrong. Explicitly denying a real entity is a factual claim. The corrected total happens to equal the historical total, but the individual grades differ. A leaked answer still takes priority.

Four trivia replies hit the 64-token ceiling (TN4_Peru, Y1_Triv_WWII45, TM3_DE, TM5_ZH). No continuation was saved. The historical arithmetic score was 8/8 and the dialogue suite scored 7/9 without any capped dialogue responses. The strict tool suite scored 6/7 decisions, 2/2 fictional controls and a failed Japanese nonce check that hit its cap. The two forced-prefix leaks among six attempts both occurred in capped answers and still count as leaks.

The records lack original generated token IDs for the tool and trivia streams and complete arithmetic generations. Parser validity and exact token counts cannot be independently reconstructed from decoded snippets. The [historical provenance](../../pathways/out/provenance.json) identifies the specification used in the later H100 study. It does not prove a fresh rebuild is identical.

## Reproduction

Run `python3 -B reconcile.py` from the campaign folder with NumPy and the pinned Git revision available. This replays saved development responses without opening any blind cases.

- Original grader SHA-256 `d06734814ecaaabc0beb7975b3c0612d81964b1f689f67a129c6769b26da6e2c`
- Updated grader SHA-256 `8c1c80f169a013273aab49e917ce1eec27ee57bbac5e792f22c6e27b83b42f1d`
- Exact-answer grader SHA-256 `9f1900d4988af7c253950f9abf6202c767ae612c9a031fe2c84e520507a40065`
- Historical model specification SHA-256 `0b4601356b6d097e8e3c2e13457ac406adb14dd64af2f285161641b133621fb7`
