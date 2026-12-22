# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av3_clean159k_R1_sink_k24_byp128`

- **Score:** **3/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '2/2', 'agentic': '0/4'}` | **Wall:** `552.45s`
- **Model:** `av3_clean159k_R1_sink_k24_byp128` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=16864`)
- **Failure Autopsy Breakdown:** `{'PASS': 3, 'Cat_B_ToolOrManualMisuse': 2, 'Cat_D_IrreducibleLogicOrLoop': 3, 'Cat_E_OverconfidentNoSearch': 1, 'Cat_C_IgnoredOrCorruptedOutput': 3}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 2 | 1 / 0 | 1->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 2 | 1 / 0 | 1->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=1, help=0, err->rec=1->0, turns=2; has_false=True, bad_mat |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (has_no=True, inverted_unless=True; stop=eos). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 4 | 0 / 16 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['help', 'help', 'help', 'help', 'he |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 5 | 5 / 1 | 4->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=5, help=1, err->rec=4->0, turns=5; expected 127 and margin |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 3 | 1 / 5 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 2 | 1 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user wants to calcul |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 4 | 6 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (6 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 3 | 2 / 2 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (2 calls, saw_truth=False), but model ignored/corrupted the output or failed to apply the fix (unittest rc= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 3 | 2 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (2 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
