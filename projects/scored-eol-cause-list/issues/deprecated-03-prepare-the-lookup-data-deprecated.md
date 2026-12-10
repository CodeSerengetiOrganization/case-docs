# Prepare the lookup data

The agent looks up solved-case reports and maintenance logs. The two short documents in "Learn the model call" are practice. They are not this set.

1. Collect the solved-case reports and the maintenance logs into the **lookup set** (fixed cites only).
2. Build the **open case** as an **unsolved spike** — fails (+ humidity when the pack needs it) on a **date that is not a `solved_case` day**. A spike is not a solved case. Do not recycle a solved day’s report as the open case.
3. Leave every `solved_case` row in lookup. Cite fixed rows only. Do not invent a score-time “hold-out” filter to hide an answer sheet you should never have reused.

Close this issue when the open spike and the lookup set both exist.

**Eng merge onto `develop`:** [06-bring-the-lookup-foundation-onto-develop.md](06-bring-the-lookup-foundation-onto-develop.md) (cut E0 — schema, status, humidity stand-in, seeds; no LLM).

---

## Lab lookup set (issue 03 — current packs)

Seed lives in `case-api` Flyway until a-mes owns MES tables. Do not rewrite applied migrations.

| Pack | Seed | Role in lookup |
|---|---|---|
| Icing | V5 + V9 · design [03-03](../design/03-03-probe-pin-icing-mock-design.md) · [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md) | Fixed cites (`solved` station spikes). **Open:** 2026-11-24 |
| Rusting | V6 + V9 · design [03-04](../design/03-04-mock-probe-pin-rusting-design.md) · [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md) | Fixed cites (near-miss vs icing). **Open:** 2026-11-25 |
| Cross-station cite (Pack A) | V7/V8 + V9 status · design [03-05](../design/03-05-mock-cross-station-cite-cold11-design.md) | **Open case** 2026-11-26 — fails + heavy RH on `EOL-COLD-11`; **no** `solved_case` for `EOL-11-*` |

### Pack A open case (the case under test)

| Field | Value |
|---|---|
| Day | `2026-11-26` (not a V5/V6 `solved_case` day) |
| WO | `WO-CROSS-STATION-20261126` |
| Station | `EOL-COLD-11` |
| Rack / fixture / nest | `EOL-11-RACK` / `EOL-11-FIX` / `1` |
| Phenomena | `switch-open` |
| Humidity | Work Center RH ≥ 76 before / through fails |
| `solved_case` for this station | **None** — cite V5 icing on other Cold racks |

Plan: [notes/12-temporary-note-cross-station-cite-cold11-plan.md](../../../notes/12-temporary-note-cross-station-cite-cold11-plan.md).  
Open spikes + link (V9): [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md) · design [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md). **Keep** Jun/Jul history as `solved` (do not drop).

### Open-spike rule (all packs)

| Do | Do not |
|---|---|
| Open case = unsolved `spike` + fails on a **new** date | Reuse a `solved_case` day as the open case |
| Keep all fixed `solved_case` rows in lookup | Score-time hold-out of twin icing days (note 11 step 0 — **deleted**) |
