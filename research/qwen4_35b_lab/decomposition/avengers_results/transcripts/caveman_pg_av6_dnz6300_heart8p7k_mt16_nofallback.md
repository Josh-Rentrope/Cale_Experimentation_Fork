# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av6_dnz6300_heart8p7k_mt16_nofallback`

- **Score:** **3/12** | **By Group:** `{'logic': '2/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `702.8s`
- **Model:** `av6_dnz6300_heart8p7k_mt16_nofallback` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=10352`)
- **Failure Autopsy Breakdown:** `{'PASS': 3, 'Cat_D_IrreducibleLogicOrLoop': 4, 'Cat_E_OverconfidentNoSearch': 2, 'Cat_C_IgnoredOrCorruptedOutput': 2, 'Cat_B_ToolOrManualMisuse': 1}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V3_Rule_Counterfactual_Novel` | logic | **PASS** | 3 | 2 / 0 | 2->0 | `PASS` | correctly evaluated both toggles without inverting unless |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; expected Kestrel Index 135 |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 4 | 9 / 4 | 6->2 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['help', 'help', 'help', 'help', 'ca |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (hallucinated_or_no_abstention ('I can\'t help that question — "capital of Eritrea" isn a valid question |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 3 | 2 / 0 | 1->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'Let me compute: 8473 par |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 4 | 4 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (4 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 12 | 17 / 2 | 10->4 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=17, help=2, err->rec=10->4, turns=12; unittest rc=1 ok_tes |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 5 | 16 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (16 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap |
