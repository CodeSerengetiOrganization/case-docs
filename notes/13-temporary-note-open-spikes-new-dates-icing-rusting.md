# Temporary note — V9 run checklist (open spikes + link)

**Type:** Temporary working checklist  
**Project:** C.A.S.E. — Scored EOL cause list  
**Date:** 2026-11-30  
**For:** Jonathan + Elon + Kai  
**Status:** Design locked. **V9 SQL written** (Java entity cut still separate).  
**Delete when:** V9 applied, dirty-check green, issues 03 / 05 updated if needed.

**Design SoT (read this first):** [03-06](../projects/scored-eol-cause-list/design/03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md) · link columns [03-01](../projects/scored-eol-cause-list/design/03-01-solved-case-table-design-draft.md)  
**Pack A:** [12](12-temporary-note-cross-station-cite-cold11-plan.md) · [03-05](../projects/scored-eol-cause-list/design/03-05-mock-cross-station-cite-cold11-design-draft.md)  
**Debt:** [04](../projects/scored-eol-cause-list/tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) · [05](../projects/scored-eol-cause-list/tech-debt/05-systematic-lab-equipment-id-rename.md)

---

## Locked in one screen

| Topic | Lock |
|---|---|
| Operator | **1 spike per station** |
| Actions | **1 spike → N `solved_case`** (same station) |
| Link | Option A: `solved_case.spike_id` · ON DELETE RESTRICT · no array on `spike` |
| Jun icing | V5 **1**/day → V9 **3**/day · **12** total · link by **`fixture_id`+`fixed_at`** (COLD-1: 2× `EOL-COLD-1-FIX`) · **ban** `…FIX-A`/`…FIX-B` |
| Rusting | Keep **4** · Cold twin `FIXTURE-COLD-RUST-01` → `EOL-COLD-1-FIX` · link by fixture+`fixed_at` · rename map → [debt 05](../projects/scored-eol-cause-list/tech-debt/05-systematic-lab-equipment-id-rename.md) |
| History total | **16** · `solved` (backfill then tighten `status`) |
| Open | **exactly 3** (11-24 one icing · 11-25 rusting · 11-26 Pack A) · no `solved_case` |
| V9 PR | **One cut:** Flyway + Java entities + dirty-check |

Full axioms, prove table, migrate steps: **03-06**.

---

## V9 working order

```text
1  Design 03-06 / 03-01 locked — done
2  V8 Pack A WO rename — written (separate file)
3  V9 SQL + dirty-check-v9.sql — written
4  Java: SpikeEntity.status + store sets open; SolvedCaseEntity.spike_id — written
5  Apply Flyway V9 · dirty-check vs 03-06 Prove
6  Issues 03 / 05 if needed
7  Delete this note
```

---

## Open for Jonathan

_(none — go V9)_
