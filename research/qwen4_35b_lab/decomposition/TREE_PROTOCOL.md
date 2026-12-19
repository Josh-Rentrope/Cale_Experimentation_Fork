# Family coarsening on Qwen4

Frozen before reading any new G1 output. Run window 2026-12-17 13:46:26 to 17:46:26 EST. Parent oQ3e-mtp native PLE, quantized resident, batch one. G1 seed 73 is a development observation. 72 and 74 and G2–6 wait until freeze. No task traces, language labels, or scores may enter any eligible weight calculation.

## Hypotheses

1. Repeated coarsening selects general computation. Within routed experts, recursively eliminate the most replaceable channels at 512 → 448 → 384 → 256 → 128. Recompute family redundancy and importance using surviving writes after each fold. Compare against one-shot at identical width, magnitude, deletion on identical IDs, generic ridge and scrambled ancestry. A zero-edit round trip controls conversion drift. Freeze keep lists before evaluation. Compare how deep neurons survive versus coverage of downstream computation on new material, after controlling for original strength and layer. Regressions on actual tasks count even if a proxy improves.
2. Ancestry matters beyond co-firing. Test opener and veto push, same-branch twins, split-branch rivals, parent broadcast with a **signed residual solve**, and broadening reads. Hold all hardware, routing and quantization constant between matched interventions. A weight-only map uses frozen embedding rows as unordered, independent roots. A real-text diagnostic has independent inputs and no path back to the builder.
3. Protect weak double-negative activity only if it materially improves a matched transfer. Compare sign-aware reconstruction with ordinary uncentered moments. Compare same-expert against shared cross-expert compensation. Preserve existing parent writes, tie compensation to a real path, never count a reconstructed message twice.

## Evaluation

All families receive local replay tests. Evaluate first at L12, then representatives 4/15/20/28 and whole depth. Compare parent and rescue128 on G1 with 8192 tokens per reply and 32768 context. Test the strongest structural candidate at each feasible budget, paired with a control. Prefer smallest passing candidate with both turns verified and no hidden parent weights. Break ties by independently measured reconstruction error. G1 can reject a model, never revise the mathematics to mimic its output. Freeze before opening wider tasks. Distinguish official score from functional and scientific review. If nothing passes, preserve confirmation. No release on development results.

