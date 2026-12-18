# Entry 036 — Proposed route-condition design checks
Executed standalone Boolean route predicates against crafted inputs; not a game runtime, save migration, or proof of end-to-end reachability. Checks represent draft gate expectations; event flags must be supplied by actual independent NPC/world events and genuine player decisions before runtime use.

| Scenario | Intended | Observed | Result |
|---|---|---|---|
| Timely rescue witness retains joke | BOOT | BOOT | Pass |
| Delayed rescue or missed joke; recognizable acquaintance | ROAD | ROAD | Pass |
| First encounter, no prior history | STRANGER | STRANGER | Pass |
| No Fenn presence | blocked | blocked | Pass |
| Rescue unresolved | blocked | blocked | Pass |
| Prior acquaintance but voice not retained | STRANGER | STRANGER | Pass |
| Actual freely chosen fear disclosure | FEAR | FEAR | Pass |
| Later reported rescue only; no witnessing | blocked | blocked | Pass |
| Missed invitation window | blocked | blocked | Pass |
| Eligible optional return | CHOICE | CHOICE | Pass |
| No actual invitation | blocked | blocked | Pass |
| Solo familiar bakery | SHORT | SHORT | Pass |
| Solo unknown family | SHORT-NEW | SHORT-NEW | Pass |
| No import from Dual timeline | blocked | blocked | Pass |
| Only storm, no supply disruption | blocked | blocked | Pass |
| Purchase at valid terms | SALE | SALE | Pass |
| Retry already committed sale | blocked | blocked | Pass |
| Stock exhausted | blocked | blocked | Pass |
| Cannot afford one penny | blocked | blocked | Pass |
| Rabbit memory and replenishment retained | RABBIT | RABBIT | Pass |
| Missing rabbit memory | blocked | blocked | Pass |
| Shortage still active / supply not replenished | blocked | blocked | Pass |
| Named application actual approved and received | GRANT | GRANT | Pass |
| Pending decision isn't grant | blocked | blocked | Pass |
| No actual submission | blocked | blocked | Pass |
| Read and valid general second-source verification | GENERIC | GENERIC | Pass |
| Nellin retained/authorized and selected | NELLIN | NELLIN | Pass |
| Nellin memory unavailable | GENERIC | GENERIC | Pass |
| Reading permission invalid | DENIED | DENIED | Pass |
| Different instruction revision | blocked | blocked | Pass |
| No actual retained reference | blocked | blocked | Pass |
| Record copy expired | blocked | blocked | Pass |
| Confirmation note permitted and requested | NOTE | NOTE | Pass |
| Note already issued | blocked | blocked | Pass |
| Nellin-aware scene previously departed | blocked | blocked | Pass |
Result: 35 of 35 proposed guard cases passed.
## Predicate precedence
- Cobbler: reject unless alive, actual independent outside event, presence and safe route; then timely witness + retained boot/name + mutual recognition -> BOOT; then actual prior encounter + mutual recognition + voice memory -> ROAD; else STRANGER without assuming acquaintance. Fear requires compatible actual witness/fear/retained memory/consent. Later revisit requires actual invitation, retained identity, consent, window, closure, presence.
- Bakery: Solo, actual disruption, small-loaf plan, open/present; choose names-retained or generic. Purchase requires actual visit/terms, stock, sufficient funds, voluntary acceptance, no prior transaction. Rabbit return requires actual earlier shortage, replenishment, retained rabbit/name memories, open/present, Solo world.
- Verification: actual reading/ref/intent/office first; no authorization -> denied; authenticated certificate and separately maintained matching current index required before success; branch by actual Nellin-context eligibility and player selection, no case lookup. Note requires still at generic consultation, permission, request, terms honored, no previous issue. Application grant requires actual scope-limited submitted application, independently made approval, currency and receipt.
- Negative cases are design outcomes only. An unsupported/blocked event must not fabricate a death, cure, clue or commitment. Need further paired-player/chronology/inventory/recovery tests in eventual runtime.
