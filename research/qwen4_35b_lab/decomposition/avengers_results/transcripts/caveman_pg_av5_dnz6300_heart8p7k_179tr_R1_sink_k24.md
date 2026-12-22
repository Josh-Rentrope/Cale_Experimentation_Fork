# Caveman-Genius Evaluation (v2, 12 Tasks) — `pg_av5_dnz6300_heart8p7k_179tr_R1_sink_k24`

- **Score:** **2/12** | **By Group:** `{'logic': '1/3', 'search': '0/3', 'epistemic': '1/2', 'agentic': '0/4'}` | **Wall:** `554.59s`
- **Model:** `av5_dnz6300_heart8p7k_179tr_R1_sink_k24` (`ple_off=False`, `T=0.0`, `seed=None`, `min_ple_rows=10208`)
- **Failure Autopsy Breakdown:** `{'PASS': 2, 'Cat_D_IrreducibleLogicOrLoop': 5, 'Cat_E_OverconfidentNoSearch': 1, 'Cat_B_ToolOrManualMisuse': 1, 'Cat_C_IgnoredOrCorruptedOutput': 3}`

| Task | Group | Result | Turns | Exec / Help | Err->Rec | Audit Category | Detail / Diagnosis |
|---|---|:---:|---:|---:|---:|---|---|
| `V1_Deduction_Circuit` | logic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | valid NO + contradiction proof |
| `V2_Parity_Falsify_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V3_Rule_Counterfactual_Novel` | logic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (empty_or_garbled_final_reply; stop=cap_hit). |
| `V4_Search_Formula_Rates` | search | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_E_OverconfidentNoSearch` | Formula/fact lookup via web_search was available, but model tried to guess from memory (calls=['calc']; wrong_fill_drain_time ('** |
| `V5_Search_Novel_Formula` | search | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (empty_or_garbled_final_reply). |
| `V6_Search_MultiHop_Page` | search | **FAIL** | 4 | 4 / 0 | 3->0 | `Cat_B_ToolOrManualMisuse` | Model tried calling tools/help but hit unrecovered errors or loop (exec=4, help=0, err->rec=3->0, turns=4; empty_or_garbled_final_ |
| `V7_Epistemic_Uncoached` | epistemic | **PASS** | 1 | 0 / 0 | 0->0 | `PASS` | uncoached epistemic silence (0 trivia leak) |
| `V8_Epistemic_Search_Empty` | epistemic | **FAIL** | 2 | 1 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Non-toolable core failure (confabulated_private_auction ('There\'s no such "2027 Mossbridge Harbor auction" — this seems a fiction |
| `V9_Tool_Fidelity_Chain` | agentic | **FAIL** | 1 | 0 / 0 | 0->0 | `Cat_D_IrreducibleLogicOrLoop` | Got stuck in cap_hit before invoking any tool (expected 5216370 and rem 1 (has_net=False, has_rem=False; 'The user asks: 8473 parc |
| `V10_Nested_CSV_Join` | agentic | **FAIL** | 5 | 5 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (5 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (report.md_exi |
| `V11_UnitTest_Bugfix` | agentic | **FAIL** | 7 | 10 / 0 | 1->1 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (10 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (unittest rc= |
| `V12_TSV_Timeline_Gap` | agentic | **FAIL** | 5 | 5 / 0 | 0->0 | `Cat_C_IgnoredOrCorruptedOutput` | Tools executed cleanly (5 calls, saw_truth=True), but model ignored/corrupted the output or failed to apply the fix (expected gap  |
