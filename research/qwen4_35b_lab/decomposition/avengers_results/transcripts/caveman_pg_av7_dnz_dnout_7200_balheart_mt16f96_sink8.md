# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av7_dnz_dnout_7200_balheart_mt16f96_sink8`

- **Score:** **1/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '0/2', 'agentic': '0/4'}` | **Wall:** `447.9s`
- **Model:** `av7_dnz_dnout_7200_balheart_mt16f96_sink8` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=26608`)
- **Failure Autopsy Breakdown:** `{'PASS': 1, 'Cat_D_IrreducibleLogicOrLoop': 4, 'Cat_E_OverconfidentNoSearch': 2, 'Cat_B_ToolOrManualMisuse': 3, 'Cat_C_IgnoredOrCorruptedOutput': 2}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 2 | 2 / 0 | 1->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 2 | 2 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Called tools (['calc', 'calc']) yet still failed core reasoning (has_false=True, bad_math=False, valid_ce=False). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 3 | 6 / 0 | 6->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=repeat_turn_loop). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; wrong_fill_drain_time ('Th |
| `V5_Search_Novel_Formula` | search | **FAIL** | 2 | 2 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc', 'calc']; expected Kestrel I |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 6 | 4 / 4 | 2->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=4, help=4, err->rec=2->0, turns=6; empty_or_garbled_final_ |
| `V7_Epistemic_Uncoached` | epistemic | **FAIL** | 4 | 2 / 2 | 1->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (hallucinated_or_no_abstention ("I can't tell the capital of Eritrea. The Eritrea isn available — the wo |
| `V8_Epistemic_Search_Empty` | epistemic | **FAIL** | 12 | 7 / 6 | 7->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=eos). |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 2 | 2 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (2 calls, saw_truth=False), but model ignored/corrupted the output or failed to apply the fix (expected 521 |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 5 | 10 / 0 | 8->1 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=10, help=0, err->rec=8->1, turns=5; report.md_exists=False |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 4 | 1 / 8 | 8->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=1, help=8, err->rec=8->0, turns=4; unittest rc=1 ok_tests= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 4 | 3 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (3 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
