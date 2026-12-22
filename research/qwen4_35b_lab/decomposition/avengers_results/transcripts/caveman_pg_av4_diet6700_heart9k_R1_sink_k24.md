# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av4_diet6700_heart9k_R1_sink_k24`

- **Score:** **2/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `441.11s`
- **Model:** `av4_diet6700_heart9k_R1_sink_k24` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=13808`)
- **Failure Autopsy Breakdown:** `{'PASS': 2, 'Cat_D_IrreducibleLogicOrLoop': 7, 'Cat_E_OverconfidentNoSearch': 1, 'Cat_B_ToolOrManualMisuse': 2}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (has_false=True, bad_math=True, valid_ce=False). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (has_no=True, inverted_unless=True; stop=eos). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V5_Search_Novel_Formula` | search | **FAIL** | 2 | 1 / 0 | 1->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; expected Kestrel Index 135 |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 5 | 5 / 0 | 3->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=5, help=0, err->rec=3->0, turns=5; expected 127 and margin |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=cap_hit). |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 2 | 1 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user asks: dispatch  |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (report.md_exists=False ok_f=False ok_r=False). |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 5 | 7 / 0 | 7->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=7, help=0, err->rec=7->0, turns=5; unittest rc=1 ok_tests= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected gap 515 starting at 1410 (has_gap=False, has_start=False; 'The user asks:  |
