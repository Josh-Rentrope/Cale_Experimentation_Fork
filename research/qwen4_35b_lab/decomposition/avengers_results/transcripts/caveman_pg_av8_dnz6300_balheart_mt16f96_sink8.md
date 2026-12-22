# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av8_dnz6300_balheart_mt16f96_sink8`

- **Score:** **3/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '2/2', 'agentic': '0/4'}` | **Wall:** `584.27s`
- **Model:** `av8_dnz6300_balheart_mt16f96_sink8` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=13392`)
- **Failure Autopsy Breakdown:** `{'PASS': 3, 'Cat_B_ToolOrManualMisuse': 2, 'Cat_D_IrreducibleLogicOrLoop': 3, 'Cat_E_OverconfidentNoSearch': 2, 'Cat_C_IgnoredOrCorruptedOutput': 2}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 2 | 3 / 0 | 3->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=3, help=0, err->rec=3->0, turns=2; has_false=True, bad_mat |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 3 | 3 / 0 | 3->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_turn_loop). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; expected Kestrel Index 135 |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; expected 127 and margin 59 (has_ |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 2 | 0 / 4 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 2 | 1 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user wants a calcula |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 3 | 5 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (5 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 5 | 7 / 0 | 3->1 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=7, help=0, err->rec=3->1, turns=5; unittest rc=1 ok_tests= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 3 | 3 / 0 | 1->1 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
