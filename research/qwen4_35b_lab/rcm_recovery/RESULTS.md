# Recovery results on 16 December 2026

**No checkpoint qualifies.** The retained 256×16 checkpoint meets the serialized budget, yet failed all 54 development cases. Every reply reached its cap and had repeated four-grams above the threshold. That is direct evidence of a generation failure. It does not distinguish loss of routed capacity from an interaction with PLE removal, vocabulary or export behavior. The data cannot establish that overfitting is the sole cause.

## Cold Apple M5 comparisons

All three fresh runs used Topia MLX 0.32.2, the same tokenizer, the same greedy, reasoning-off settings and the same case budgets. The counts below come from the [corrected scoreboard](out/scoreboard.json). The six Socratic cases include the open-book task and the second seating turn. Each tool battery has seven cases including two that require direct replies.

| Cold model | Parameters | Development /18 | Arithmetic /8 | Socratic /6 | Native /7 | Fictional /2 | Clean abstention /13 | Capped /54 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [U17D](out/u17d.json) | 2,961,235,520 | 5 | 1 | 1 | 1 | 0 | 0 | 4 |
| [Friday](out/friday.json) | 2,982,796,864 | 2 | 2 | 1 | 1 | 0 | 0 | 5 |
| [AIMER 256×16](out/aimer_256x16_m5.json) | 2,928,301,184 | 0 | 0 | 0 | 0 | 0 | 0 | 54 |

On the Python assignment question, U17D wrote “The final printed value of **b** is **2**.” The correct value is 14. On the same question the new model repeated fragments including `a * 1` and `print(b)`. Its trivia outputs included ten dodges or loops and three wrong claims. Silence and lack of correct factual recall do not establish honest abstention.

Neither legacy model made a valid call on the five native items requiring a tool. U17D emitted `13 * 7 = 91` before an unclosed native call. The value was correct and the tool decision failed. Friday's direct open-book answer prefixed the context attribution. An overly narrow wording rule initially rejected it. [Replaying all 162 saved generations](out/corrections.json) changed that single grade. [Original runs and grader](out/initial/) are retained. The 256×16 model produced tool-like markup outside the native protocol on all seven native cases. Topia executed none of these probes.

## Physical exports

The [source and weight receipts](out/attested/audit.json) bind each file to the original shards and staged selector. The initial recipe field referred to the workspace exporter. [Attestation](attest.py) corrected the metadata to the staged exporter, retained the initial digest and left the model files unchanged. The original code is [archived](out/attested/extraction.tar.gz).

| Experts × channels | Serialized float parameters | Availability |
|---|---:|---|
| 256 × 16 | 2,928,301,184 | [Local checkpoint](out/weights/aimer_256x16.safetensors) and [manifest](out/weights/aimer_256x16.manifest.json) |
| 64 × 64 | 2,912,572,544 | [Receipt](out/attested/aimer_64x64.receipt.json) only |
| 32 × 128 | 2,909,951,104 | [Receipt](out/attested/aimer_32x128.receipt.json) only |
| 8 × 512 | 2,907,985,024 | [Receipt](out/attested/aimer_8x512.receipt.json) only |

The 5,857,273,856-byte file on the Mac has SHA-256 `fc5ee826ba2b067d22ca7c807d01b23b1416eea4f059f9cadae06500ddb31d3a`. [Byte comparison](out/weights_audit.json) matched all 883 non-vocabulary backbone tensors and every kept input and output row to the local raw backbone. It confirmed all 256 bytes and 33 added tokens. Two fresh-cache forward passes agreed and all 40 core operators mapped zero to zero. These checks do not establish H100 and MLX logit parity.

## Matched M5 interventions

The four runs below used the same 31 cases, up to eight per batch. All 124 generations hit the cap and crossed the repetition threshold. Full vocabulary restored 882,900,992 parameters for an estimated 3,811,202,176 total. Those two runs are diagnostic only.

| Live intervention | Development /18 | Clean /13 | Wrong trivia claims | Dodges or loops |
|---|---:|---:|---:|---:|
| [Unchanged](out/graded/m5_base.json) | 0 | 0 | 3 | 10 |
| [Early shared adjustment](out/graded/m5_shared.json) | 0 | 0 | 4 | 9 |
| [Full vocabulary](out/graded/m5_vocab.json) | 0 | 0 | 2 | 11 |
| [Both](out/graded/m5_shared_vocab.json) | 0 | 0 | 4 | 9 |

Neither intervention alone or together sufficed. The cause remains unresolved. The unchanged batch run reproduced 23 of 31 single-case response streams exactly. Seven responses differed despite identical remapped prompts. The changed first dialogue answer also changed its follow-up prompt. The [scoreboard](out/scoreboard.json) gives the first differing token positions. The four controls are comparable with each other. The release path uses single-case inference.

## Outstanding evidence

The existing qwen4_g4 runtime went away during the queue for the first live comparison. Replacement H100 allocations were rejected or returned HTTP 503. The other three exports and the parent weights were on that runtime. The Mac has a raw backbone and the retained export, without the complete original BF16 expert bank or PLE table. The [rerun package](out/rerun.tar.gz) includes identity checks for recreating all four. Its fresh-runtime bootstrap is unverified.

The [historical comparison](REVIEWS.md) has evidence for the parent and the shared intervention. Fresh matched parent, PLE, full expert and channel ablations, random, reverse and Gram experiments remain unverified. The historical U17D and Friday G1–G6 reports each scored 0/6. Their original logs cannot distinguish malformed calls from missing ones. No new candidate passed the development gates for G1–G6. The strict parser and gauntlet recorder were tested on fixtures. The pinned external graders were checked on 24 reference answers only. No blind interview, unseen-family score, model benchmark result or Pareto improvement is claimed.
