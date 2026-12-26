# CASE gathers cites by fail family and station

**Eng cut:** E5  
**AC approve:** Kai before build  
**Depends on:** E2 (builder exists); prefer after E4 so honesty is already owned  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice D · [tech notes 08](../tech-notes/08-service-owns-the-query.md) · [09](../tech-notes/09-system-feeds-all-facts-model-ranks-no-LLM-decide-query-to-get-data.md)  
**Pack A:** [03-05](../design/03-05-mock-cross-station-cite-cold11-design.md) · naming [03-07](../design/03-07-eng-packet-bound-seed-naming.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| Service owns the query — model does not decide SQL | [tech note 08](../tech-notes/08-service-owns-the-query.md) |
| True cause must not be assumed by gather | No filter on `root_cause` to “help” icing win |
| Pack A: station-only filter on open-case equipment → **0** cites | Cross-station cite from other racks |
| Product-code-only dump is a thin B gather — not issue close | Replace with fail-family / cross-station scope |
| Name scrub still applies to cite headers | [03-07](../design/03-07-eng-packet-bound-seed-naming.md) |

## In scope

- Scoped `solved_case` gather: fail family / cross-station (and cross-product when frozen)  
- Builder uses this gather instead of naive product dump  
- Tests for Pack A: open equipment → zero local cites; other-rack icing history still available  

## Out of scope

| Leave | Where |
|---|---|
| Abstract-facts / nest crosstabs engine | [note 19](../../../../project-vector/notes/casepath/19-stats-to-abstract-facts-before-llm.md) later |
| Pack-rule store productization | After honesty |
| UI | E6 |

## Acceptance criteria

1. **Do:** Build / gather for the Pack A open case (2026-11-26) with station-only filter on that case’s equipment ids.  
   **Result:** **Zero** `solved_case` rows for that equipment (cross-station rule).

2. **Do:** Run the eng scoped gather for that open case.  
   **Result:** Cites come from allowed other-station / fail-family history — not from inventing the open rack’s own solved_case. No `root_cause` filter that assumes the answer.

3. **Do:** Scan cite headers in the packet for ban substrings in [03-07](../design/03-07-eng-packet-bound-seed-naming.md).  
   **Result:** No `ICING` / `ICE` / `RUST` / `COLD` / `HOT` id leakage.

## Done when

Checks pass. Issue-style honest lookup no longer assumes the true cause in the query.
