# Running Research Questions & Parked Audits

A live backlog of concrete diagnostic questions and hypotheses to investigate without losing focus on the active experiment.

---

## Q1 [PARKED] — Turn-2 Tool-Output / Context-Blindness Microscope
- **Observed Symptom:** On `nt_caveman_eval.py`, the untouched 35B Parent (`PLE=ON`) scores **10/11** (`5/5` agentic, reading every tool output cleanly), whereas `<3B` checkpoints (`SIMPLE_AGENTIC_SP_PLE_ON`, `F2_CLEAN_PLE_ON`, `CLEAN_PLE128`) frequently look sharp on Turn 1 (`calc('7391 * 4829 - 1945') -> '35689194'`, `calc('3+5+4+2') -> '14'`, `shell -> payments.log:4`) and then on Turn 2+ act **blind to the tool output** — reverting to their own wrong Turn-1 `<think>` guess (`1945`, `12`), ignoring `exit=1 STDERR` and hallucinating success, or repeating the exact same tool call 10–12 times.
- **Confirmed Already:** Chat prompt rendering (`encoding_qwen4.py`) is clean (`<|im_start|>tool\n35689194\n<|im_end|>\n<|im_start|>assistant\n<think>`) and works 100% on the 35B Parent.
- **Planned 5-Lens Diagnostic (`nt_context_blindness_xray.py`):**
  1. **Lens 1 — Runtime / Packer / Prefill Parity:** Verify `prefill(full Turn-2)` == incremental Turn-1 + Turn-2 == `PackedFused1Shot` vs `PackedAlignedV2` on exact 691-token Turn-2 `T7` prompt (eliminates any software/cache bug).
  2. **Lens 2 — Controlled 2×2 Behavioral Probes (`C1–C4`):** Place an unseen 8-digit number (`48291736`) / filename (`quartz_73.log`) / `STDERR` in (a) `user`, (b) `tool` after neutral Turn-1 `<think>`, (c) `tool` after *conflicting wrong* Turn-1 `<think>` (separates **Self-Prior Override / Induction Hijack** from **True `<|im_start|>tool` Blindness**), and (d) `tool` error vs success.
  3. **Lens 3 — Full-Attention Head Maps (10 FullAttn layers `L03, L07, ..., L39`):** Measure exact attention mass from Turn-2 query onto `[sys/tools | user | asst_t1_think | tool_output]` in 35B Parent vs `<3B` Core.
  4. **Lens 4 — Region-Stratified MoE & Router Error:** Compare `rel_moe`, `mass_cov`, and `dmask=1` junk-fallback rate separately across `user`, `asst_t1`, `tool_header/body`, and `asst_t2` tokens.
  5. **Lens 5 — Causal Write-Side vs. Read-Side Teacher Patching:** Patch 35B parent MLP **only** on `span_tool_out` (Write-Side) vs **only** on `span_asst_t2` (Read-Side) + band-scoped patches (`L00–03`, `L04–11`, `L12–19`, `L20–27`, `L28–39`), plus `dmask=0` vs `dmask=1`.

---

## Q2 [ACTIVE] — Parent-First Continuous-Tree Selection (Zero Orphans, Uneven Branches)
- **Hypothesis:** Under the neuron-gating hypothesis, deleting an upstream parent expert while keeping its downstream children breaks the gating chain (global energy cut `UOI8_SUM_GEO_3p2` kills `80.6%` of earliest-rung `Q1` experts, `52.9%` of total `fan_out`, and orphans `22.4%` of kept children; even `smooth` kills `61.7%` of `Q1`, `38.2%` of `fan_out`, and orphans `12.3%`).
- **Active Test (`nt_parent_tree_lab.py`):** Compare exact `3.2%` (`166,400` ch) masks on **Constant Zero-Overlap Eval v2**:
  - `M0_Baseline_Smooth` vs `M1/M2` **Blind Earliest-Rung Prefix** (`~L00–10 @ 64ch` / `~L00–20 @ 32ch`, late layers 100% deleted) vs `M3/M4` **Bottom-Up Leaf-Peeled Continuous Tree** (`0.0%` orphans, uneven branch lengths, uniform vs trunk-to-leaf tapered).
  - Evaluate **Pure Deletion (`Delete-Only`)** first, then **Tree Folding (`Fold-Up`)** on the winning tree masks vs `M0`.

---

## Q3 [PARKED] — Irreducible Reasoning vs. Memorized Formulas & Default Search Policy
- **Question:** If a `<3B` Reasoning Core deliberately strips memorized encyclopedia facts and even niche formulas (like harmonic-mean work-rate `1/(1/a+1/b)`), how reliably does it distrust its own memory and proactively use `web_search` / `fetch_page` instead of confidently winging it?
- **Tracked via:** `V4–V6` (formula/concept search) and `V7–V8` (uncoached epistemic honesty) + `Cat_E_OverconfidentNoSearch` in `nt_caveman_eval.py --suite v2`.
