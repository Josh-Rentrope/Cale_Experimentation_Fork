# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av1_clean_R1_sink_k24`

- **Score:** **3/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '2/2', 'agentic': '0/4'}` | **Wall:** `819.21s`
- **Model:** `av1_clean_R1_sink_k24` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=12304`)
- **Failure Autopsy Breakdown:** `{'PASS': 3, 'Cat_B_ToolOrManualMisuse': 3, 'Cat_D_IrreducibleLogicOrLoop': 2, 'Cat_E_OverconfidentNoSearch': 2, 'Cat_C_IgnoredOrCorruptedOutput': 2}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 2 | 1 / 0 | 1->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=1, help=0, err->rec=1->0, turns=2; empty_or_garbled_final_ |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (has_no=True, inverted_unless=True; stop=eos). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; wrong_fill_drain_time ('## Setti |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; expected Kestrel Index 135 in (' |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 12 | 12 / 0 | 11->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=12, help=0, err->rec=11->0, turns=12; expected 127 and mar |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 9 | 0 / 32 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 2 | 1 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user asks: 8473 parc |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 4 | 6 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (6 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 12 | 21 / 2 | 10->9 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=21, help=2, err->rec=10->9, turns=12; unittest rc=1 ok_tes |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 4 | 3 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
