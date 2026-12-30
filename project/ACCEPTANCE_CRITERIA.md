# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | No cancellations in success denominator | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | successful<=completed | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | published rates reconcile within displayed rounding | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | same quarters and scope | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | five source cells checked. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `quarter,scope,completed_requests,successful_requests,success_rate_pct,cancelled_requests,cancellation_pct,complaints,off_contract_requests` (unsupported optional values null with reason). |
| A4 | Fulfilment and cancellations trend lines in separate panels plus complaints/off-contract counts. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three investigation actions with specific period, metric, owner and additional operational evidence; do not infer cancellations caused failed trials. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.