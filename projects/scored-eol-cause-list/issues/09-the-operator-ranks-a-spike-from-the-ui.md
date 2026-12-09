# The operator ranks a spike from the UI

**Eng cut:** E6  
**AC approve:** Kai before build  
**Depends on:** E3 + **E4** (gate before UI)  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| UI before honesty gate = accelerate theater | **E4 must be green first** |
| Minimal path only | One “rank this spike” action on existing UI — no new screen farm |
| Show gated result only | Do not display raw no-doc `#1` that E4 would drop |
| Dirty lab packets are not a UI feature | Proto museum |

## In scope

- Minimal control on existing spike UI: rank open spike → call E3/E4 API  
- Show ranked list / unknown after the gate  

## Out of scope

| Leave | Where |
|---|---|
| Extra polish / new dashboards | Delete |
| Re-implementing the gate in the browser | Gate stays in CASE Java |
| Score harness | deprecated-05 |

## Acceptance criteria

1. **Do:** Operator selects a known open spike and ranks it. E4 gate is enabled.  
   **Result:** UI shows only the post-gate list (or unknown). It does not present a dropped no-doc `#1` as the answer.

2. **Do:** Attempt rank UI work while E4 is not on `develop`.  
   **Result:** This issue stays blocked — do not merge UI-only honesty theater.

## Done when

Check 1 passes after E4. Park further UI until the score miss demands it.
