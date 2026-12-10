# CASE closes a spike from confirmed tries

**Eng cut:** E0.5  
**AC approve:** Kai before build  
**Depends on:** E0 foundation + `spike_try` port  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Design:** [03-01-solved-case-table-design.md](../design/03-01-solved-case-table-design.md) § Close path  
**UI:** [10-ui-close-spike-enter-fixed-at.md](../design/10-ui-close-spike-enter-fixed-at.md) (engineer enters `fixed_at`)

## Proto lesson

Proto `SpikeTryService.recordTry` only saves the try row. It does **not** close the spike, write `solved_case`, or flip `spike.status` to `solved`. This cut adds that ownership as one dedicated backend close step. Do not bury it in paper import, packet build, or a god-service.

## In scope

- Port `spike_try` table + Java onto `develop`
- One dedicated close step on `spike_condition = stopped`
- Write **one `solved_case` per current `confirm`** on that spike
- Set `spike.status = solved`
- Tests for confirm / deny / close behavior

## Out of scope

| Leave | Where |
|---|---|
| Old paper-report import path | E0 foundation only |
| Rank packet build | E2 |
| Rank API | E3 |
| Cite-or-drop gate | E4 |
| Try-history diary / append-only retries on the same cause | Later split if audit or training needs it |
| Close / `fixed_at` UI polish beyond the control in [10-ui](../design/10-ui-close-spike-enter-fixed-at.md) | Tracked in that UI draft; API can land first |

## Acceptance criteria

1. **Do:** Record a spike try with `cause_mark = confirm` and `spike_condition = still present` on an open spike.
   **Result:** CASE stores the try. CASE writes **no** new `solved_case`. `spike.status` stays `open`.

2. **Do:** On the same spike, record a try that sets `spike_condition = stopped` with at least one current `confirm` (zero denies is allowed), and provide an engineer-entered `fixed_at` clock time (after the team monitored manufacturing results and saw no new fails).
   **Result:** The dedicated close step writes **one `solved_case` per current confirm** on that spike. Each row has `spike_id` set, rack / fixture / nest / product copied from the try, and **`fixed_at` equal to the engineer entry** (not the try’s `recorded_on`). `spike.status` becomes `solved`.

2b. **Do:** Attempt close with `spike_condition = stopped` but **no** engineer `fixed_at`.
   **Result:** CASE refuses the close write (or leaves status open). It does **not** invent `fixed_at` from `recorded_on` or wall clock.

3. **Do:** Record deny tries on a spike, then close later with confirms present.
   **Result:** **Deny rows never become `solved_case`.** Only current `confirm` rows become cites.

4. **Do:** Inspect the cut for write ownership.
   **Result:** Paper-import API does not write live close rows. Rank packet builder does not write `solved_case` or flip `spike.status`.

## Done when

Checks 1–4 pass on a PR into `develop`. CASE can record engineer tries and close a spike without inventing a god-service.
