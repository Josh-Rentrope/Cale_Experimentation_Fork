# Kant and the two candidate directions

The experiment is isolated under `out/kant_resident/judgments_v2`. The checkpoint, original candidates, plane export and earlier qualification runners are read-only inputs. The [results](out/kant_resident/judgments_v2/REPORT.md) distinguish the intact teacher, observed directions and interventions.

## What the signs mean

**Predication** compares applying a named predicate to the tracked subject (+) with denying that same predicate (−). An empty object can be described affirmatively. Denying emptiness reverses the sign. The predicate itself stays fixed within a comparison. [Kant, Logic §22](https://korpora.org/kant/aa09/103.html), [Critique of Pure Reason, AA III 88](https://www.korpora.org/Kant/aa03/088.html) and [Negative Magnitudes, AA II 172](https://korpora.org/kant/aa02/172.html) motivate this distinction. The tasks measure commitment to a predicate, including under double negation. They do not settle whether the model represents Kant's precise grammatical classification of infinite judgments.

**Exact opposition** compares two claims that must differ in truth value (+) against two for which at least one possible world gives them the same truth value (−). This follows [Logic §§47–50](https://korpora.org/kant/aa09/117.html). Third possibilities come from the [smell example](https://www.korpora.org/Kant/aa03/346.html). Simultaneous opposing forces follow [Negative Magnitudes, AA II 171](https://korpora.org/kant/aa02/171.html). The metadata value `independent` means that both-true and both-false assignments exist. The `equivalent` family is a special case with only those two assignments. It is reported separately.

## Corpus and fitting

Each axis uses 512/128/256 pairs for extraction, development and reserved confirmation. Each pair has two prompts with the same question. A four-pair block uses both question polarities and crosses either the tracked entity or the first claim with the two completions. Training has 128 blocks in four domains, development has 32 blocks in one domain and confirmation has 64 blocks in two domains. Shared scaffolding and logical operators remain. Nouns, predicate lists, identifiers, reporting frames and question templates change by split. The sample sizes count paraphrases and repeated frames, not independent discoveries.

[SymPy](https://github.com/sympy/sympy/blob/master/sympy/logic/boolalg.py) 1.14 (BSD) enumerates the finite assignments to each symbolic template. This checks formal labels, not every interpretation of English. Each block has equal positive and negative word counts for each question polarity. For quantified opposition each individual claim appears once on each side. Overlap between the two claims can still be predictive, so the audit includes a word-overlap baseline and independent subjects, times, respects, opposing forces, equivalent claims and cardinality changes.

The resident MLX Q4 engine uses the original tokenizer, four streams, trigram PLE, a 15 GiB wired limit and eight prompts per inference batch. The startup message from the old loader shows its own default of four. Each batch preserves complete blocks. Captures contain the float16 four-stream mean after each layer and attention writes before stream injection. Slots are first claim, complete evidence, and final prompt token. For predication the first two slots coincide. For opposition, only the completed comparison can see both claims.

For each layer, average both question polarities and both pairs of cells **before** normalizing. The opposition contrast is proportional to `h00 − h01 − h10 + h11`. Normalize within each domain and family, then normalize their equal-weight mean. Save independently for residual and attention, at evidence and pre-answer. The two conceptual axes have no orthogonality constraint. Field `v` in each `directions.npz` has shape [2, 2, 40, 2048]. The first two indices follow `vectors.json`. Each `candidate.npy` is just the selected [40, 2048] evidence vector. Auxiliary fields include controls, training mean, scale, projection SD, and cosines between independent halves of the domains and template families.

[Contrastive activation addition](https://aclanthology.org/2024.acl-long.828/) motivates the signed contrasts. The [reference code](https://github.com/nrimsky/CAA/blob/main/generate_vectors.py) uses PyTorch. [MLXterp](https://github.com/coairesearch/mlxterp) hooks standard module paths. Both projects are MIT licensed. This implementation reuses the local engine's layer hooks, attention projection list, projection code, metrics and runner primitives to preserve its custom four-stream and recurrent computations. No training, gradient updates, answer-logit fitting or teacher-assisted inference in a standalone export.

## Decision rules

Calculate AUROC from the mean of 40 projections standardized with extraction statistics. Use one development block per family for signed sweeps at 1%, 3% and 6% of the mean training norm in that layer. Probe both sites. Only the evidence position precedes the question and can be selected. The inherited ranking prioritizes AUROC ≥0.90, then the harmonic mean of the two question effects, overall effect, weaker polarity, AUROC and smaller dose. Freeze both choices in `selection.json`.

An intervention succeeds on a pair only if the True-minus-False margin moves in the expected direction on **both** prompts. Reverse this direction when the question reverses. Count ties as failures. Compare with random units and balanced block-sign shuffles. Removal subtracts the centered component and restoration adds it back in the same pass. Compare restored and clean margins exactly. Test collateral effects on 64 unrelated examples. If separation fails, use a different 32-pair development panel for all controls. Otherwise run all 128 development pairs, including the pilot. The gates are ≥80% directed success, ≥75% in each wording, ≥15 percentage points over the better control, ≤3 percentage points collateral loss, ≥0.90 AUROC and exact restoration. Only development survivors open the corresponding confirmation set.

Independent transfer uses 32 matched indices in each of six [ScoNe](https://github.com/selenashe/ScoNe) conditions (CC0) and four instantiations of eleven [LoNLI](https://github.com/microsoft/LoNLI/blob/main/data/checklist_master.tsv) templates (MIT). Preserve original labels. Ask entailment for ScoNe and both entailment and incompatibility for LoNLI. The separate projection checks concern affirmative scope at the premise and exact opposition across claims. The latter uses only the six quantified LoNLI templates with three objects. No transfer score participates in selection.

## Reproduce

Run sequentially from this directory on the Mac with the original MLX environment. The transfer runner downloads only missing pinned CSV/TSV inputs. Source, checkpoint, data and candidate hashes protect the measurements. Saved scores are replays. Use a new output version and fresh confirmation subjects after revising a candidate.

```sh
python3 -B -m unittest test_judgments test_plane test_kant_resident test_head_search test_fast_mac_lab
python3 -B -u judgment_capture.py
python3 -B -u judgment_steer.py
python3 -B judgment_audit.py
python3 -B judgment_transfer.py
python3 -B judgment_stability.py
python3 -B judgment_line.py export
python3 -B judgment_line.py evaluate
python3 -B judgment_report.py
```

The last two model commands run in separate processes. They skip rejected directions. The one-dimensional export uses a temporary orthogonal companion during the existing projection and strips its row or column from every read and write before saving. Compare one-coordinate RMS, raw coordinates and 80 fixed gains calibrated using deterministic random vocabulary IDs. Check ±0.01 and ±0.03 coordinate increments at the evidence site. Require 90% accuracy, 80% complete pairs and 80% directed success at both doses. Keep all control results. Joint composition is conditional on both individual directions passing.

