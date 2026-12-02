# Tech debt — Fold V8/V9 schema changes into V5/V6 mock seed

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-11-30  
**Logged by:** Jonathan (Elon / Robert lane)  
**Status:** Open — not a merge blocker for Pack A (V7/V8) or open-spike lab (V9)  
**Close when:** After a full DB truncate (or rebuild), V5 and/or V6 create the final schema + mock once; alter-only V8/V9 steps are gone or no-ops; dirty-check still green.

Design: [03-01-solved-case-table-design-draft.md](../design/03-01-solved-case-table-design-draft.md) · [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md)  
Working note: [13-temporary-note-open-spikes-new-dates-icing-rusting.md](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md)

## Debt

Lab Flyway grows by **ALTER + backfill** after the first icing/rusting seeds:

| Migration | What it changes |
|---|---|
| V5 / V6 | First `solved_case` + icing/rusting mock (create-as-then) |
| V7 | Pack A Cold-11 open spike seed |
| V8 | Pack A WO rename (`WO-CROSS-STATION`) |
| V9 (planned) | `spike.status`; nullable `solved_case.spike_id`; backfill jun/Jul links; Nov open copies |

That path is fine while a live lab DB already ran older versions. It is **not** the long-term “create mock once and correctly” story.

## Tracked items

### 1. Fold structural mods into V5 and/or V6

**Trigger to pay:** next time we **truncate / rebuild** the whole CASE MySQL (lab wipe, new volume, or agreed reset).

**Pay by:**

1. Put final columns and meanings into the **create** migrations (V5 and/or V6 — pick the table’s birth migration).
2. Seed Jun/Jul spikes as `status = solved` and seed `solved_case.spike_id` in the same pass (no later UPDATE backfill if the DB is empty).
3. Seed Cold-1 icing cites as **two** rows with `fixture_id = EOL-COLD-1-FIX` (replace + clean). **Do not** reintroduce `EOL-COLD-1-FIX-A` / `…-FIX-B` (V5 lie; V9 rewrites them on live labs).
4. Seed Cold rusting (fails + `solved_case`) with the **same** `fixture_id = EOL-COLD-1-FIX` — **not** `FIXTURE-COLD-RUST-01` (one physical fixture → one id; V9 rewrites the twin on live labs). Systematic `BCM-EOL-*` rename is [05](05-systematic-lab-equipment-id-rename.md), not this item.
5. Keep Pack A / Nov opens in later seed files only if those packs stay separate — or fold them into one coherent seed story if Jonathan decides one shot.
6. Drop or empty the alter-only bits of V8/V9 once nothing depends on them for fresh installs (Flyway history on old DBs may still need a careful plan — do not rewrite applied checksums on shared lab without agreement).

**Do not pay early** on a DB that already applied V5–V8: keep V8/V9 as forward migrations until truncate day.

### 2. `solved_case.spike_id` + design 03-01

**Locked in design (not yet migration):**

- Nullable `solved_case.spike_id` → `spike.id` (**Option A**; not an array on `spike`).
- **1 spike → N `solved_case`** allowed (no UNIQUE on `spike_id`).
- NULL on paper / pre-CASE import.
- Case done = `spike.status = solved`. Score open = `status = open`. Cite = `solved_case` rows.

**Source of truth today:** [03-01](../design/03-01-solved-case-table-design-draft.md) (draft updated 2026-11-30).

**Pay with item 1:** when V5/V6 are rewritten for truncate day, `spike_id` (and `spike.status`) must appear on **CREATE**, not only as a V9 ALTER. Until then, V9 may ADD COLUMN for forward labs.

## Why it is debt, not a blocker today

- Forward V8/V9 keep existing lab data without wipe.
- Issue 03 / Pack A can ship while schema evolves.
- Truncate day is the clean moment to make seed = design.

## Out of scope for this debt file

- Open vs solved product rules (locked in 03-01 / 03-06 / note 13).
- Collation / UTC / repeat-scale debts (01–03).

## Links

- V8: `case/services/case-api/src/main/resources/db/migration/V8__rename_pack_a_wo_cross_station.sql`
- Pack A design: [03-05](../design/03-05-mock-cross-station-cite-cold11-design-draft.md)
- Issues: [03](../issues/03-prepare-the-lookup-data.md) · [05](../issues/05-the-score-shows-whether-the-true-cause-is-at-the-top.md)
