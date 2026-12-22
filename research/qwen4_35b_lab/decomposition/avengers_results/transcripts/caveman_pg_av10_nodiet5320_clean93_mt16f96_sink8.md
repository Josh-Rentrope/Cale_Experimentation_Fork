# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av10_nodiet5320_clean93_mt16f96_sink8`

- **Score:** **2/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `437.55s`
- **Model:** `av10_nodiet5320_clean93_mt16f96_sink8` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=10496`)
- **Failure Autopsy Breakdown:** `{'PASS': 2, 'Cat_D_IrreducibleLogicOrLoop': 3, 'Cat_E_OverconfidentNoSearch': 3, 'Cat_A_NeverCalledTool': 1, 'Cat_C_IgnoredOrCorruptedOutput': 3}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 12 | 10 / 2 | 10->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 3 | 3 / 0 | 3->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_turn_loop). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; wrong_fill_drain_time ('The user |
| `V5_Search_Novel_Formula` | search | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; expected Kestrel Index 135 |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 3 | 0 / 3 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['help', 'help', 'help']; empty_or_g |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **FAIL** | 4 | 4 / 0 | 3->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_turn_loop). |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_A_NeverCalledTool` | Deterministic tool (calc/python) could have solved/verified this, but model winged it in its head (calls=[]; expected 5216370 and  |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 5 | 6 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (6 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 7 | 10 / 2 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (10 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (unittest rc= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 5 | 4 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (4 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
