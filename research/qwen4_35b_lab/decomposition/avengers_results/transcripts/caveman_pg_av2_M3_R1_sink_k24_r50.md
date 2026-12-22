# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av2_M3_R1_sink_k24_r50`

- **Score:** **1/12** | **By Group:** `{'logic': '0/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `355.29s`
- **Model:** `av2_M3_R1_sink_k24_r50` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=11760`)
- **Failure Autopsy Breakdown:** `{'Cat_D_IrreducibleLogicOrLoop': 9, 'Cat_E_OverconfidentNoSearch': 2, 'PASS': 1}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (missing_no_or_proof (has_no=True, has_contra=False); stop=eos). |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=cap_hit). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; wrong_fill_drain_time ('## Answe |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; expected 127 and margin 59 (has_ |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (confabulated_private_auction ("I don't have information about that auction — it's a fictional scenario, |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user asks: a freight |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (report.md_exists=False ok_f=False ok_r=False). |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (unittest rc=1 ok_tests=False ok_rep=False). |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected gap 515 starting at 1410 (has_gap=False, has_start=False; 'The user wants: |
