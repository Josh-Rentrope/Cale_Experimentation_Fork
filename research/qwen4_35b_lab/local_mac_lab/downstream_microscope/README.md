# What does the network use from layer 12?

Qwen4-35B-A3B, zero-based layers and streams. These local experiments edit only the routed expert write at L12. Attention, shared experts, the four residual streams and the rest of the model remain present. All runs disable PLE and use the original expert banks. No training, generated supervision or answer fitting takes place.

![Two paths from layer 12 and the effects of changing streams](L12.png)

## A delayed change in routing

A routed write is a 2,048-vector. L12 scales it by four context-dependent injection gates. Every later block can access what survives in the resulting 8,192-dimensional residual. We measured the effect of modifying this write in two ways.

* **Direct carry.** At each later reader, add the realized L12 residual difference to the clean state. Leave intervening updates unchanged and recompute that reader's normalization and mixing.
* **Full replay.** Modify L12 once and recompute everything after it. This includes changes in memory, later updates and routing. Because the dynamics are nonlinear, subtracting the two reported norms does not isolate an additive causal contribution.

The BF16 [early-position test](L12_pulse_to19.json) removes one write ten token positions before the final prompt token. At the source position the median change in attention input at L13 was 55.3% on both paths. At L19, direct carry produced 22.4% and full replay produced 38.0%. The final position's combined residual changed by 1.3% at L13 and 5.9% at L19. No earlier position changed. The numbers are relative Euclidean distances from the clean run. They are not retention percentages.

### One signal reached a routing boundary 19 layers later

On the development question about Mira's red key, removing the routed write to stream 3 changed the top token from “M” to “Based” in the ten-prompt batch. **The unedited baseline itself changed to “Based” in the [isolated replay](L12_binding_to39.json).** The natural removal effect therefore failed to replicate. The isolated L31 router put expert 22 ahead of expert 15 by only 0.00000286 for its last available slot. The initial attempt to exchange the two runs' expert sets was a no-op because they agreed.

In a [post hoc follow-up](L12_factorial_to39.json), we varied just the L12 routed contribution to stream 3. The two quarter-step changes each measure 0.176% of the combined L12 routed write. All natural cases in the table used the same expert sets through L30. The gap is the L31 router logit of expert 22 minus that of expert 15. Residual changes use the isolated clean run as reference.

| L12 stream 3 multiplier | L31 gap | L30 residual change | L31 residual change | Predicted opening |
|---:|---:|---:|---:|---|
| 0.75 | +0.000338 | 0.062% | 0.061% | Based |
| 1.00 | +0.000003 | 0 | 0 | Based |
| 1.25 | −0.000333 | 0.062% | 5.801% | M |

The gap decreased monotonically across seven multipliers from 0 to 2. Forcing the eighth expert at L31 while retaining the other seven and recomputing mixture weights produced “Based” with expert 22 and “M” with expert 15, both with the original L12 write and with its stream 3 component removed. The expert choice alone reproduced the subsequent membership changes at L33 and L37. Both openings could still lead to a correct answer.

This suggests a measurable coordinate for a candidate change Δ to the L12 write. Track the change in a later signed gap, approximately ∇(score₈ − score₉) · Δ for a fixed pair of expert IDs. The gradient must include intervening updates along the current trajectory. The experiment above measured one such directional derivative by finite differences, about −0.00134 per unit of the stream multiplier. A geometry built only from direct reader norms omits both the size of the original gap and the cost of a switch. The pair was selected after inspecting the trace. This is a test case for a hypothesis, with no evidence yet of generalization.

## Are the streams interchangeable?

On ten [chat inputs](L12_matched_to15.json), we added and subtracted exactly the same vector in each stream at the last prompt position. Its length was 10% of the routed write's combined four-stream norm. This intervention can exceed an individual stream's natural write. Separate removal tests measure the effect of the actual write.

We then [held the top-eight expert IDs fixed](L12_matched_locked_to15.json) at their clean values for L13–15. We recomputed the mixture weights and expert functions. This control uses privileged information for causal diagnosis. A compressed model could not rely on it.

| Input positions | Perturbations | First switch L13 / L14 / L15 | Median L15 residual change with normal / fixed routing, switched trials only |
|---|---:|---:|---:|
| Ten chat endings | 80 | 4 / 12 / 8 | 9.99% / 4.24% |
| Four plain-text interiors | 32 | 9 / 0 / 4 | 4.34% / 3.84% |

Normal routing amplified all 37 switched cases relative to their paired controls. The other 75 cases agreed within 0.000001 absolute distance. These are repeated measurements on 14 inputs. The [replication](L12_matched_transfer_to15.json) and [fixed-set control](L12_matched_transfer_locked_to15.json) use the tenth token of each plain prefix, including French and code. The dominant sign and layer changed. A constant rule selecting a stream or sign would be premature.

**What looked unimportant?** Removing only the write into stream 3 disturbed the L19 residual by just 0.19% on chat endings. But that stream received only 0.35% of the combined write norm. When all streams received equal pulses, stream 3 produced about a 5% change at L15. Its usual small update at this position says little about its capacity to carry a different signal.

**Interpretation.** A local Jacobian can describe motion within one routing region. It can miss the finite jump when a new expert enters the top eight. A useful coordinate system should represent both continuous changes and proximity to the routing boundaries reached later. These experiments measure sensitivity. Whether an individual change helps reasoning or recall remains open.

## Coordinate systems and controls

**Per-token sparsity did not translate directly to permanent pruning.** In a [census of 2,048 snapshot positions](L12_census.json), 67,697 of the 131,072 native L12 neurons appeared at least once among the strongest 320 routed firings. The largest possible overlap with a fixed set of 40 neurons per expert was 23.6% of firing events, even choosing those neurons after seeing every position. Ranking by total absolute firing strength instead could retain at most 28.6% of the top-320 magnitude. Selecting by frequency on stories and code covered 12.8% of events on chat and multilingual text. The reverse direction covered 12.2%. These are overlap measures, not evidence that all those neurons are indispensable. Different neurons may still write interchangeable information.

On the ten chat endings, a 128-dimensional translation changed the L19 residual by a median 39.9%. Completely deleting the routed write changed it by 40.2%, the random rank-128 projection by 39.6% and the static reader projection by 38.6%. The translation was closer to baseline than the writer-only basis on five of ten prompts. This first attempt offers no convincing advantage. Keeping the 320 strongest individual firings for each token did better at 23.3%, compared with 38.5% for a fixed reader-based set of 40 neurons per routed expert. The dynamic rule gets to see which neurons just fired.

* [Geometry](geometry.py) computes vector-Jacobian products through grouped RMS normalization, learned mixing and stream injection. The sketch samples attention, router and shared-expert rows across L13–39 under synthetic spherical states. It isolates the direct path and omits derivatives of intervening updates. An independent synthetic draw checks transfer. The static comparator comes from the ongoing campaign's [weight-only reader calculation](../../purification_campaign/readers.py).
* [Translation](translation.py) uses a covariance C of the writer estimated from native gate, up and down weights with a Gaussian moment approximation. For C = LLᵀ and the reader sketch J, take the first 128 right singular vectors V of JL. Encode with E = L⁻ᵀV and decode with D = LV. This minimizes the surrogate error ‖J(I − DEᵀ)L‖². The encoder can be folded into every neuron's down column. The CPU replay applies the equivalent output projection. A full-rank coordinate change alone saves no parameters.
* [Unlabeled controls](aggregate.py) estimate normalized write covariances separately on stories plus code and chat plus multilingual snapshots. These are diagnostic controls. Neither half supplies desired answers. The saved reasoning cache is used only in the [rank audit](L12_rank.json). Of its first 1,024 rows, 753 were unique. The ten largest rows were copies of the same vector, representing 22.4% of total energy. The 90% rank was 101 raw, 177 after deduplication, and 278 after also normalizing each remaining row. A rank computed on the same rows is a descriptive statistic.
* The dynamic mask follows [Goodfire's top-320 definition](https://www.goodfire.com/research/neurons-as-an-interpretable-basis/) across all eight routed experts per token. It saves no stored parameters. Static controls retain whole channels per expert by weight norms, reader-weighted norms, reversed scores or random order. The soft gate uses a positive SiLU cap of 1.28 with a separate magnitude control. This is a candidate intervention with no established purification effect.

## Does the translation improve the final prediction?

On the [ten development prompts](L12_cpu_to39.json) the median next-token KL divergence from the intact run was 0.0589 nats with the translation. Lower is closer. The paired comparisons tell us how often that improvement held for the same input.

| Comparator | Median KL in nats | Prompts where translation was closer |
|---|---:|---:|
| Remove the routed write | 0.1600 | 7/10 |
| Random 128-dimensional projection | 0.0948 | 8/10 |
| Static reader basis | 0.0685 | 6/10 |
| Writer covariance basis | 0.0700 | 4/10 |

The simpler writer basis beat the translation on six inputs. The candidate soft gate also had higher median KL than a simple gain adjustment (0.00430 versus 0.00266). Deleting the whole routed write left the most probable token unchanged on nine inputs, even though the expert set changed downstream on all ten. A single opening token is a weak test of reasoning. All of these comparisons are exploratory. No blind tasks were used.

## Numerical checks

We discarded the first CPU results after tracing implausible output tokens to a gate mismatch. The stock Topia NumPy implementation applies SiLU in both the convolution and the output gate. This checkpoint specifies SiLU in the convolution and sigmoid in the output gate. The local adapter binds those operations separately without changing Topia. The one-step test computes the expected output directly from real weights and the zero-state recurrence. The MLX path used the configured gate throughout. The CPU results are mixed precision and have not been shown bit-identical to a full BF16 forward pass.

## Reproduce locally

Use the lab's Python 3.13 environment with NumPy, MLX, MLX-LM, Transformers, Matplotlib and the sibling Topia checkout. All model inputs stay local. The BF16 backbone, tokenizer, snapshots, per-layer caches, campaign directions, original expert shards and their SHA-256 files must exist. The shared campaign directory is read-only to these scripts.

Run from this directory. The first block builds the inputs. The Metal runner yields under host pressure or a competing large local job. Reuse the cached prefix for subsequent interventions.

```sh
export VECLIB_MAXIMUM_THREADS=2
export HF_HUB_OFFLINE=1
python3 -B microscope.py
python3 -B geometry.py
python3 -B translation.py
python3 -B aggregate.py
python3 -B aggregate.py --census
python3 -B check_rank.py
python3 -B experiment.py --mode pulse --end 19
```

For a short CPU replay stop at L15. The full CPU run is much slower. It uses Topia's NumPy attention, recurrent and hyperconnection implementations from a cached BF16 prefix through L11, with FP32 arithmetic from L12. For each layer it checks the first example's cached attention output against a fresh sequence calculation. Only the last valid position is edited. History is shared by causality. A full run reports one next-token distribution per prompt. It does not evaluate free generation.

```sh
python3 -B cpu_replay.py --streams --end 15
python3 -B cpu_replay.py --streams --end 15 --lock
python3 -B cpu_replay.py --streams --end 15 --transfer
python3 -B cpu_replay.py --streams --end 15 --transfer --lock
python3 -B cpu_replay.py --end 39
python3 -B cpu_replay.py --binding --end 39
python3 -B -m unittest
python3 -B report.py --plot --csv
```

The optional Metal modes `subspace`, `native` and `translate` intervene on every valid token, so their results are a distinct experiment. Those full Metal comparisons remain unverified. The [short CPU screen](L12_cpu_to19.json) is saved at L19 on the way to the [full CPU result](L12_cpu_to39.json). The [score table](L12_scores.csv) compares all arms. No exported checkpoint or end-to-end reasoning claim follows from these measurements.
