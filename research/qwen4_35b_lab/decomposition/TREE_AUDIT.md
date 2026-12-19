# What transfers from the original family experiments?

The source records below are from this checkout. This audit compares the recorded numbers and code paths. It does not rerun the historical training jobs.

## One child can have many parents

[One coarse neuron, sections 5 and 7](../../clean/onecoarse/VECMATH.md) found 22.9% KL recovery from the single parent column versus 70.4% from surviving gates in one ResNet block. Adding the parent to all survivors barely changed the score. The original experiment used photographs to estimate moments. An experiment with much larger cuts recovered 71.4% of a *larger* KL error at the 384-channel cut. Its absolute residual was about 0.774 nats compared with 0.006 nats at the 11-channel cut. Even a stable recovery fraction can leave a broken model. The [five-parent check](../../clean/neurons/SESSIONS.md#session-8-2026-11-27-night-shonus-parent-theory-tested-on-neuron-184s-write) failed to show a trained parent simply points its new write at its deleted children.

## Broadcast and subtract

[Session 13 implementation](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L136) allocated a positive broadcast in matched units and solved the sibling residual after deducting that broadcast. It could change a skip projection without changing parent reads. The [saved sweep](../../clean/neurons/out/s13/exp1_pure_weight_twin_rival.json) used a held-out choice of four parents and 0.15 regularization. On random test photos the full method beat the sibling-only comparison on eight of nine cuts. Recovery was 63.5% versus 53.0% at 192 deletions but 55.0% versus 58.3% at 384. Bias restoration mattered. On w50p_40 the no-bias version scored 42.1% versus 57.6% with bias. The chosen settings therefore have historical development provenance.

SwiGLU is signed and Qwen4 lacks that independent skip column. Applying the old positive sum to raw gate weights would mishandle polarity and alter unrelated downstream readers. The new diagnostic uses the original credit partition, estimates the broadcast amplitude in matched units, then solves the signed residual. Its isolated broadcast uses the previous layer's shared channels. Only joint residual replay can validate a real change to their outgoing weights. The safer deployable variant changes surviving routed writes in their native expert and uses parent overlap as a continuous coupling prior.

## Directional tree evidence and limitations

The [Qwen3.5 compiler](../../clean/neurons/m1_llm/pw_whole_network_tree.py#L359) uses vocabulary vertices, directional opener and veto contributions and same-level product moments. A rival needs both gate opposition and shared positive parents. Its long paths include a separate attention and recurrent approximation. The [saved verification](../../clean/neurons/out/m1_llm/pw_whole_network_tree_audit.json) reports the following fractions across 128 selected children per layer. The [verifier](../../clean/neurons/m1_llm/verify_whole_network_tree.py#L503) sampled the most active half, so these estimates exclude very quiet children.

|Layer|Removing predicted parents reduced gate opening more than random|Same comparison for total firing energy|Pair correlation, predicted vs real|Mean real correlation of top predicted twins|
|---|---:|---:|---:|---:|
|2|.922|.836|.136|.018|
|8|.945|.539|.174|.032|
|15|.938|.852|.283|.064|
|22|.969|.680|.381|.111|

All 147,456 units carried some energy, while 147,371 ever opened. The [symmetry report](../../clean/neurons/out/m1_llm/pw_whole_network_tree_sym.json) has zero repeat drift and small nonzero changes under equivalent representations. The [sensitivity microscope](../../clean/neurons/out/m1_llm/exp2c_directed_wiring_microscope.json) found only 10.55% overlap of the top 32 static and live children, across 16 sampled parents and four sequences. Parent identification, likely co-firing and causal substitutability require separate tests.

## Refinements for the routed model

- Use independent dictionary vertices at the native input, including the real singleton PLE path. This approximates the 2B compiler with singleton states and a systematic subset of vocabulary. It cannot recover token-to-token context by construction.
- Measure gate, value and signed output inside each actual route. Use the entire available spherical-normalized opener and veto signature against the preceding shared bank. This covers one source of ancestry. Routed parents, older writes and cross-position bridges remain missing from that particular signature.
- Use a continuous redundancy score and full Gram matrices. The earlier [hard top-k sibling experiment](../../clean/NEURON-TREE-THEORY.md#L210) lost coverage. After each reduction recalculate residual importance with inherited writes. Track channel identities and compare with single-step selection, shuffled family membership and plain reconstruction.
- Check whether survivors are enriched on unseen reasoning relative to recall, controlling initial activation and write strength. Labels belong in this evaluation only. Repeated survival could simply select frequent or high-magnitude channels.
- Measure weak sign quadrants separately. Changing both the up and down sign leaves the model unchanged while swapping the two negative-gate quadrants. The sign-specific intervention is a checkpoint diagnostic. The combined weak-gate version avoids making semantic claims from an arbitrary polarity.


## The earlier reasoning-core result is a relevant benchmark

The [24-layer scorer](../../clean/neurons/m1_llm/rcore_stage1_24rung_explorer.py#L208) compares unit writes against downstream mixing, gate and exit reads, estimates how many positive exit tokens receive each write, and aggregates adjacent and skip parent opening and veto edges. [Stage two](../../clean/neurons/m1_llm/rcore_stage2_extractor_and_router.py#L146) averages ranks with write energy. This matters because firing rarely can describe a math channel as well as a fact channel.

The [raw knockout file](../../clean/neurons/out/m1_llm/rcore_stage1_24rung_anatomy.json) has 57/64 closed-book and 46/64 reasoning for the dense Qwen3.5 parent. An energy-matched 50% cut of layers 14–22 on the wire-only axis got 24/64 reasoning cutting leaves, 5/64 cutting hinges. Open-book facts changed from 56 to 14 correct between those arms too. The effect is large and compatible with general damage. It cannot by itself establish a reasoning-specific mechanism.

|Nine-layer reduction|Reasoning with energy + structure and repair|Reasoning with energy and repair|
|---|---:|---:|
|25%|35/64|25/64|
|50%|19/64|12/64|
|75%|10/64|10/64|
|87.5%|9/64|9/64|

Read from [raw stage two](../../clean/neurons/out/m1_llm/rcore_stage2_lookup_core.json) using the PW arms and all items. The [scorer](../../clean/neurons/m1_llm/rcore_stage1_24rung_explorer.py#L907) checks teacher-forced greedy agreement over the answer span. That is much shorter than creating and revising a working artifact. The new work tests recurrent survival, preserves the routing switchboard, and separately examines downstream reads, including cases where the original parent's answer was wrong.
