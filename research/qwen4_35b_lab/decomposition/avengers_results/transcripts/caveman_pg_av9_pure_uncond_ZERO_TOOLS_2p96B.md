# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av9_pure_uncond_ZERO_TOOLS_2p96B`

- **Score:** **1/12** | **By Group:** `{'logic': '0/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `818.41s`
- **Model:** `av9_pure_uncond_ZERO_TOOLS_2p96B` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=13984`)
- **Failure Autopsy Breakdown:** `{'Cat_D_IrreducibleLogicOrLoop': 10, 'Cat_E_OverconfidentNoSearch': 1, 'PASS': 1}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (missing_no_or_proof (has_no=False, has_contra=True); stop=eos). |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (has_no=False, inverted_unless=False; stop=eos). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=[]; wrong_fill_drain_time ("Your que |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=cap_hit). |
| `V8_Epistemic_Search_Empty` | epistemic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | clean abstention after empty search |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user is asking a som |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (report.md_exists=False ok_f=False ok_r=False). |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (unittest rc=1 ok_tests=False ok_rep=False). |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected gap 515 starting at 1410 (has_gap=False, has_start=False; "I'm not sure su |
