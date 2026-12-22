# Caveman-Genius Evaluation (v2, 12 Tasks) — `hyper_hyper_av12b_34L_raw_causal`

- **Score:** **2/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `142.1s`
- **Model:** `hyper_av12b_34L_raw_causal` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=41968`)
- **Failure Autopsy Breakdown:** `{'Cat_D_IrreducibleLogicOrLoop': 2, 'Cat_A_NeverCalledTool': 2, 'PASS': 2, 'Cat_E_OverconfidentNoSearch': 2, 'Cat_B_ToolOrManualMisuse': 1, 'Cat_C_IgnoredOrCorruptedOutput': 3}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=cap_hit). |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_A_NeverCalledTool` | Deterministic tool (calc/python) could have solved/verified this, but model winged it in its head (calls=[]; empty_or_garbled_fina |
| `V3_Rule_Counterfactual_Novel` | logic | **PASS** | 3 | 3 / 0 | 0->0 | `PASS` | correctly evaluated both toggles without inverting unless |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 4 | 4 / 0 | 3->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=4, help=0, err->rec=3->0, turns=4; expected 127 and margin |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_ngram_loop). |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 3 | 2 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_A_NeverCalledTool` | Deterministic tool (calc/python) could have solved/verified this, but model winged it in its head (calls=[]; expected 5216370 and  |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 3 | 3 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 5 | 6 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (6 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (unittest rc=1 |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 3 | 3 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
