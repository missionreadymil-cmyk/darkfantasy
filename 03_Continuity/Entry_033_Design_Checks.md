# Entry 033 — Proposed decision truth-table checks
Design-level JavaScript checks executed while creating this entry, not production game code, not proof of full reachability or narrative correctness. Classifier proposal and intervention eligibility only.

| Case | Expected | Actual | Result |
|---|---|---|---|
| resolved=false, major=false | Debt Unfinished | Debt Unfinished | PASS |
| resolved=false, major=true | Debt Unfinished | Debt Unfinished | PASS |
| resolved=true, major=false | Roses Remain | Roses Remain | PASS |
| resolved=true, major=true | Price of a Promise | Price of a Promise | PASS |
| all dual gates | true | true | PASS |
| dual missing verified | false | false | PASS |
| dual missing authority | false | false | PASS |
| dual missing consent | false | false | PASS |
| dual missing costKnown | false | false | PASS |
| dual missing feasible | false | false | PASS |
| dual missing compatible | false | false | PASS |
| dual missing presentA | false | false | PASS |
| dual missing presentB | false | false | PASS |
| dual missing commitA | false | false | PASS |
| dual missing commitB | false | false | PASS |
| solo valid without partner | true | true | PASS |
| solo lacks feasibility | false | false | PASS |

17/17 checks passed. Does not validate actual magic mechanics, chronology, prices, route graph, runtime synchronization, persistence, UI, save inheritance or endings prose. Those remain release gates. No code deployed.
