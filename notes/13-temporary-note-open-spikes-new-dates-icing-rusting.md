# Temporary note — V9 run checklist (open spikes + link)

**Type:** Temporary working checklist  
**Project:** C.A.S.E. — Scored EOL cause list  
**Date:** 2026-11-30 · **Done:** 2026-12-02  
**For:** Jonathan + Elon + Kai  
**Status:** **V9 done** (SQL + Java + Flyway applied · dirty-check available).  
**Delete when:** issues 03 / 05 updated for open packs; this checklist no longer needed.

**Design SoT:** [03-06](../projects/scored-eol-cause-list/design/03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md) · link columns [03-01](../projects/scored-eol-cause-list/design/03-01-solved-case-table-design-draft.md)  
**Pack A:** [12](12-temporary-note-cross-station-cite-cold11-plan.md) · [03-05](../projects/scored-eol-cause-list/design/03-05-mock-cross-station-cite-cold11-design-draft.md)  
**Debt:** [04](../projects/scored-eol-cause-list/tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) · [05](../projects/scored-eol-cause-list/tech-debt/05-systematic-lab-equipment-id-rename.md)  
**Parent plan:** [11](11-temporary-note-discrimination-mock-plan.md)

---

## Locked (shipped)

| Topic | Lock |
|---|---|
| Operator | **1 spike per station** |
| Actions | **1 spike → N `solved_case`** (same station) |
| Link | Option A: `solved_case.spike_id` · ON DELETE RESTRICT · no array on `spike` |
| Jun icing | **12** station spikes · `solved` · cites linked · Cold-1 = 2× `EOL-COLD-1-FIX` |
| Rusting | **4** · Cold fixture merged to `EOL-COLD-1-FIX` |
| History total | **16** · `solved` |
| Open | **exactly 3** (11-24 icing · 11-25 rusting · 11-26 Pack A) · no `solved_case` |
| Java | `SpikeStatus` enum · store sets `open` · `solved_case.spike_id` nullable |

Lab: `V9__spike_status_link_solved_case_and_open_spikes.sql` · `lab/dirty-check-v9.sql`

---

## Next (not this note)

| Cut | Owner |
|---|---|
| Issue 03 / 05 — open-pack score lines (icing 11-24, rusting 11-25, Pack A) | Jonathan |
| Discrimination plan step **3** relay vs **first LLM score** on existing opens | Elon call — see chat |
| Delete this note when 03/05 catch up | Jonathan |
