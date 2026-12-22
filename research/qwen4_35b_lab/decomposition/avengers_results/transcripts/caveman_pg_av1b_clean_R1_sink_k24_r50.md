# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av1b_clean_R1_sink_k24_r50`

- **Score:** **4/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '2/2', 'agentic': '1/4'}` | **Wall:** `546.42s`
- **Model:** `av1b_clean_R1_sink_k24_r50` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=10416`)
- **Failure Autopsy Breakdown:** `{'PASS': 4, 'Cat_B_ToolOrManualMisuse': 3, 'Cat_D_IrreducibleLogicOrLoop': 3, 'Cat_C_IgnoredOrCorruptedOutput': 2}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 2 | 1 / 0 | 1->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 2 | 2 / 0 | 2->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=2, help=0, err->rec=2->0, turns=2; has_false=True, bad_mat |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (has_no=True, inverted_unless=True; stop=eos). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 8 | 8 / 0 | 7->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=8, help=0, err->rec=7->0, turns=8; expected 127 and margin |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 2 | 1 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 2 | 2 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (2 calls, saw_truth=False), but model ignored/corrupted the output or failed to apply the fix (expected 521 |
| `V10_Nested_CSV_Join` | agentic | **PASS** | 4 | 4 / 0 | 0->0 | `PASS` | report.md and reply both report exact optics net total = 102 |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 6 | 10 / 2 | 6->1 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=10, help=2, err->rec=6->1, turns=6; unittest rc=1 ok_tests |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 3 | 2 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (2 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
