# UI — close spike and enter `fixed_at`

Issue (backend close): [10-case-closes-a-spike-from-confirmed-tries.md](../issues/10-case-closes-a-spike-from-confirmed-tries.md)  
Table SoT: [03-01-solved-case-table-design.md](03-01-solved-case-table-design.md)  
Rank UI (separate): [09-the-operator-ranks-a-spike-from-the-ui.md](../issues/09-the-operator-ranks-a-spike-from-the-ui.md)

**Status:** Draft. Tracks the field-engineer screen for live close. Not a freeze of pixels. Backend close ownership stays in issue 10.

## Problem

Field engineers fix the line, then **watch manufacturing results** for a while (experience). When new fails stop, they close the spike and must enter **`fixed_at`** — the datetime from which “fails after the fix” are judged. That date may be **later than the storm / first-fail day** if fix and sign take more time. CASE must not invent that time from try `recorded_on` or wall clock.

## Decisions

1. The close screen is for an **open** spike. It is not the rank-this-spike control (E6).
2. The engineer can record spike tries (`cause_mark`, `spike_condition`, check) on this flow or a sibling control. Close requires at least one current **confirm** and `spike_condition = stopped` on the closing try (see 03-01).
3. Before CASE writes `solved_case` rows and sets `spike.status = solved`, the screen requires an engineer-entered **`fixed_at`** (date + clock time).
4. The **Close spike** action stays disabled until `fixed_at` is present and non-blank.
5. The screen does **not** pre-fill `fixed_at` from try `recorded_on`, from browser “now,” or from the last fail’s `created_at`. The engineer types or picks the clock after monitoring.
6. Optional helper copy on the screen (plain language): watch manufacturing results; when fails have stopped, enter the time the machine / storm is considered fixed.
7. On success, the screen shows the spike as **solved** and that `solved_case` rows were written for each current confirm (count is enough; full table optional).
8. If the API refuses close (missing `fixed_at`, no confirms, spike not open), the screen shows the backend `message` when present.
9. While the close request is in flight, Close spike is disabled until the request settles.

## Out of scope

- Rank / model call UI (issue 09 / E6).
- Paper-import of old reports.
- Auto-deriving `fixed_at`.
- Try-history diary UI.
- Pixel layout / brand polish.

## Open choices

- Same page as try-entry vs a dedicated “close” step after tries — pick before issue AC grows UI checks.
- Whether issue 10 ships API-only first and this UI rides a later PR (still track the control here).
