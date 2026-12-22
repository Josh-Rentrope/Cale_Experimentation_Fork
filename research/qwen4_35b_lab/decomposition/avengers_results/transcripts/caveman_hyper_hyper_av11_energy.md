# Caveman-Genius Evaluation (v2, 12 Tasks) — `hyper_hyper_av11_energy`

- **Score:** **2/12** | **By Group:** `{'logic': '2/3', 'search': '0/3', 'epistemic': '0/2', 'agentic': '0/4'}` | **Wall:** `208.63s`
- **Model:** `hyper_av11_energy` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=48864`)
- **Failure Autopsy Breakdown:** `{'PASS': 2, 'Cat_A_NeverCalledTool': 2, 'Cat_D_IrreducibleLogicOrLoop': 4, 'Cat_B_ToolOrManualMisuse': 1, 'Cat_C_IgnoredOrCorruptedOutput': 3}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_A_NeverCalledTool` | Deterministic tool (calc/python) could have solved/verified this, but model winged it in its head (calls=[]; has_false=False, bad_ |
| `V3_Rule_Counterfactual_Novel` | logic | **PASS** | 3 | 3 / 0 | 3->0 | `PASS` | correctly evaluated both toggles without inverting unless |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 6 | 6 / 0 | 4->1 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=6, help=0, err->rec=4->1, turns=6; empty_or_garbled_final_ |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 3 | 0 / 9 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (hallucinated_or_no_abstention ("I can't help the capital of Eritrea — I don't have access to it. Let me |
| `V8_Epistemic_Search_Empty` | epistemic | **FAIL** | 4 | 4 / 0 | 3->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_turn_loop). |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_A_NeverCalledTool` | Deterministic tool (calc/python) could have solved/verified this, but model winged it in its head (calls=[]; expected 5216370 and  |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 5 | 6 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (6 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 4 | 8 / 1 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (8 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (unittest rc=1 |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 4 | 3 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
