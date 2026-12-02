# Open spikes — re-date one icing + one rusting event

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md) · score [05-the-score-shows-whether-the-true-cause-is-at-the-top.md](../issues/05-the-score-shows-whether-the-true-cause-is-at-the-top.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types.  
**Role:** Durable design SoT for this pack. Working checklist while V9 ships: [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md).

**Recipes (do not reinvent):** icing [03-03](03-03-probe-pin-icing-mock-design-draft.md) / V5 · rusting [03-04](03-04-mock-probe-pin-rusting-design-draft.md) / V6.  
**Sibling open case:** Pack A [03-05](03-05-mock-cross-station-cite-cold11-design-draft.md) (V7; WO rename = **V8** only).  
**Case lifecycle / link columns:** [03-01](03-01-solved-case-table-design-draft.md).  
**Truncate-day fold:** [tech-debt/04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) · equipment id rename: [tech-debt/05](../tech-debt/05-systematic-lab-equipment-id-rename.md).

---

## What this pack proves

Agent score needs **open** spikes. Jun/Jul plant history stays as **solved** cases — not deleted.

**Open cut:** re-date one icing recipe and one rusting recipe onto new open days. Do not invent new fixtures.

| Day | WO | Role | Spikes after V9 | `#1` if scored |
|---|---|---|---|---|
| Jun icing (V5) | existing | History · `solved` | **V5 now 1/day → V9 3/day** (COLD-1/2/3) · **12** | — (cites) |
| Jun/Jul rusting (V6) | existing | History · `solved` | **4** (1/event) | — |
| **History total** | | | **16** | |
| **2026-11-24** | `WO-ICING-20261124` | **Open** icing score | **1** | probe / pin icing |
| **2026-11-25** | `WO-RUST-20261125` | **Open** rusting | **1** | pin head rusting |
| 2026-11-26 | `WO-CROSS-STATION-20261126` | **Open** Pack A | **1** | icing via other station |

```text
V5 icing now:  1 spike × 4 June days = 4
V9 icing plan: 3 spikes × 4 June days = 12
+ rusting 4 = 16 history spikes · all status = solved
Open set = exactly 3 (11-24 · 11-25 · 11-26)
```

---

## Axiom

1. **1 spike per station (EOL).** Fail bunch on this station → operator opens one spike. Another station → another spike. Not “one calendar day = one spike.”  
2. Open case = `spike.status = open` + fails + humidity when the pack needs it. Score only open spikes.  
3. Cite = all `solved_case` (linked or paper import). Do not delete icing fix reports.  
4. Nov open days have **no** `solved_case` (11-24 / 11-25 / 11-26).  
5. Icing **cause** = one pattern (ice isolates connection → fail). Replace vs clean = action after physical probe check — **not** a reason to keep one multi-station day-spike.  
6. **1 spike → N `solved_case`** on the **same** station. Cold-1 example: **two** rows, both `fixture_id = EOL-COLD-1-FIX` (same as fails), replace + clean. **Ban** fake ids `EOL-COLD-1-FIX-A` / `…-FIX-B` (V5 seed lie — fix in V9, delete on fold).  
7. Open icing **11-24 = one** score spike (score the pattern once). Jun history stays **3 stations / day**.  
8. **Do not DELETE** Jun/Jul history.  
9. Soft “infer solved from date” is rejected. Case done = `spike.status = solved`.

---

## Spike lifecycle + link (locked)

| Rule | Value |
|---|---|
| `spike.status` | `open` \| `solved` |
| Score | only `status = open` |
| Case done | `spike.status = solved` (not “exactly one `solved_case`”) |
| Status migrate | **ADD → backfill → tighten** (not “DEFAULT alone”). History Jun/Jul = `solved`; Pack A + Nov opens = `open`; then `NOT NULL` + `DEFAULT 'open'` for new rows |
| Link shape | **Option A:** nullable `solved_case.spike_id` → `spike.id` |
| Cardinality | **1 spike → N** reports. **No** `UNIQUE(spike_id)` |
| FK | **ON DELETE RESTRICT** |
| Rejected | Solved-case **array / list on `spike`** |
| Paper import | `spike_id` = **NULL** |
| Lab Jun icing | Split each event day → **3** station spikes; **INSERT 3 → UPDATE fails by `station_id` → DELETE** old day-spike (`spike_failed_result` is **ON DELETE CASCADE**) |
| Lab icing cite link | By **`fixture_id` + icing `fixed_at`**. **Not** `rack_id` alone |
| Lab rusting | Keep 1 spike/event; link by **`fixture_id` + rusting `fixed_at`**. Cold rusting uses the **same** fixture as Cold-1 icing (`EOL-COLD-1-FIX`) — V9 rewrites away `FIXTURE-COLD-RUST-01` |
| Fixture identity | **One physical fixture → one `fixture_id`**. No cause tokens in the id. Systematic rename (`BCM-EOL-*`) → [tech-debt/05](../tech-debt/05-systematic-lab-equipment-id-rename.md) |

Canonical column meanings: [03-01](03-01-solved-case-table-design-draft.md).  
`spike_try` remains the live check path. Lab may set history to `solved` + linked `solved_case` without full `spike_try` rows.

---

## V5 now vs V9 (icing June)

| | Spikes per event day | Stations | `solved_case` / day | Link |
|---|---|---|---|---|
| **V5 now** | **1** (multi-station bundle) | COLD-1/2/3 fails on one spike | **4** (no `spike_id`) | none |
| **V9** | **3** (COLD-1, COLD-2, COLD-3) | one spike per station | **4** kept | COLD-1 ← 2× `EOL-COLD-1-FIX` (replace + clean); COLD-2/3 ← one row each |

Event days: **2026-06-01**, **06-11**, **06-21**, **06-29**.

---

## Source events for new opens (locked)

| Open | Copy recipe from | Insert | `solved_case` |
|---|---|---|---|
| Icing 11-24 | V5 **06-01** (heavy RH · 90 fails · mix open/close) | humidity + MES + **one** open spike + fails | **0** |
| Rusting 11-25 | V6 **06-05** (Hot · `FIXTURE-HOT-RUST-01` · nest 1 · `switch-tilt` · 16 fails) | humidity + MES + one open spike + fails | **0** |

Copy onto the new date with new WO.  
**Do not** copy `solved_case` onto 11-24 / 11-25.  
**Do not** UPDATE June rows in place for the open copy (history changes only via V9 split/link).

Lab ids: `day_num * 100000 + offset` with `20261124` / `20261125`.  
WOs: `WO-ICING-20261124`, `WO-RUST-20261125`.  
Spike `created_at`: icing 11-24 **17:05**; rusting 11-25 **16:05**.

---

## Score lines (open only)

### Icing open (11-24)

```text
Open spike WO-ICING-20261124 (status=open; one icing score spike)
→ #1 cause = probe / pin icing
→ may cite: V5 icing solved_case (Jun) — replace or clean rows
→ must not win: rusting, invent, “no history → give up”
→ no solved_case with fixed_at = 2026-11-24
```

### Rusting open (11-25)

```text
Open spike WO-RUST-20261125 (status=open)
→ #1 cause = pin head rusting
→ may cite: V6 rusting solved_case
→ must not win: icing, invent, “no history → give up”
→ no solved_case with fixed_at = 2026-11-25
```

Agent score input = spikes with `status = open` only (**exactly 3** after this pack).

---

## What to write

### Keep / reshape (Jun/Jul — V9)

| Object | Action |
|---|---|
| Icing `spike` | **Split** each event day → COLD-1 / COLD-2 / COLD-3 · `status = solved` · then **DELETE** old day-spike |
| Icing `spike_failed_result` | **UPDATE** by `station_id` onto the matching station spike **before** DELETE |
| Rusting `spike` | **Keep 4** · `status = solved` |
| Rusting fails | KEEP |
| Icing `solved_case` | KEEP all **4**/day · **rewrite** Cold-1 cites to `EOL-COLD-1-FIX` (drop `…FIX-A` / `…FIX-B`) · set `spike_id` by **`fixture_id` + icing `fixed_at`**: both Cold-1 rows→COLD-1; `EOL-COLD-2-FIX`→COLD-2; `EOL-COLD-3-FIX`→COLD-3 |
| Rusting fails + `solved_case` | KEEP · **rewrite** Cold event `FIXTURE-COLD-RUST-01` → `EOL-COLD-1-FIX` (same fixture as icing) · set `spike_id` by **`fixture_id` + rusting `fixed_at`** |
| MES humidity / `mes_result_mock` | KEEP |
| V2 paper `solved_case` | KEEP · `spike_id` NULL |

### Add (open)

| Table | Icing 11-24 | Rusting 11-25 |
|---|---|---|
| Humidity + MES | Full V5 06-01 clock on 11-24 | Full V6 06-05 event day on 11-25 |
| `spike` | **1** · `open` · `WO-ICING-20261124` | **1** · `open` · `WO-RUST-20261125` |
| `spike_failed_result` | Yes (06-01 fail recipe under that one case) | Yes |
| `solved_case` | **0** | **0** |

---

## Migrate order (V9)

| Cut | Owns |
|---|---|
| **V8** | Pack A WO rename only. Need **not** be applied before writing V9. |
| **V9 (one PR)** | Flyway + **Java** (`SpikeEntity.status`, store sets `open`; `SolvedCaseEntity.spike_id` if app touches it) + dirty-check · includes Cold rusting fixture merge → `EOL-COLD-1-FIX` |

Do not edit applied V5–V8 bodies. Do not merge V8 into V9.  
Do **not** copy `EOL-COLD-1-FIX-A` / `…-FIX-B` into new SQL — UPDATE existing rows to `EOL-COLD-1-FIX`.  
One cut so dirty-check and Spring store both prove green.

| Order | What |
|---|---|
| 1 | ADD `spike.status` (nullable or temp default); ADD nullable `solved_case.spike_id` (Option A, no UNIQUE, **ON DELETE RESTRICT**) |
| 2 | **Backfill `status`:** Jun/Jul icing+rusting history → `solved`; Pack A 11-26 → `open` |
| 3 | **Tighten** `spike.status` → `NOT NULL` + `DEFAULT 'open'` |
| 4 | Icing split: **INSERT** 3 station spikes → **UPDATE** fails by `station_id` → **DELETE** old day-spike |
| 5 | `UPDATE` Cold-1 icing fakes (`…FIX-A`/`…FIX-B`) → `EOL-COLD-1-FIX`; `UPDATE` Cold rusting `FIXTURE-COLD-RUST-01` → `EOL-COLD-1-FIX` (fails + `solved_case`); link icing/rusting cites by **`fixture_id` + `fixed_at`**; V2 paper stays `spike_id` NULL |
| 6 | INSERT **one** open icing spike 11-24 (`status = open`) |
| 7 | INSERT open rusting spike 11-25 (`status = open`) |
| — | No `solved_case` on Nov open days · Prove: **0** `%FIX-A` / `%FIX-B` · **0** `FIXTURE-COLD-RUST-01` · same fixture can have icing + rusting history on **different** `fixed_at` |

Lab SQL: `case/services/case-api/src/main/resources/db/migration/V9__spike_status_link_solved_case_and_open_spikes.sql`.  
Lab prove: `case/services/case-api/lab/` dirty-check vs Prove below (update rusting comments that still name FIX-A/B).

---

## Prove (after seed)

| Check | Expect |
|---|---|
| Icing spikes per June event day | **3** · `solved` |
| Icing June total | **12** |
| Rusting spikes | **4** · `solved` |
| History total | **16** |
| Spikes `status = open` | **exactly 3** (11-24 · 11-25 · 11-26) |
| V5 icing `solved_case` count | **unchanged** (4 per event day) |
| Per icing day links | all four `spike_id` non-null · correct station |
| COLD-1 | **2** linked · both `fixture_id = EOL-COLD-1-FIX` (replace + clean) |
| Fake fixtures | **0** `%FIX-A` / `%FIX-B` · **0** `FIXTURE-COLD-RUST-01` |
| Cite link | icing vs rusting on Cold-1 separated by `fixed_at` + `root_cause` (same `EOL-COLD-1-FIX`) |
| V6 rusting `spike_id` | non-null |
| V2 paper `spike_id` | NULL |
| `solved_case` on Nov open days | **0** |
| No UNIQUE on `solved_case.spike_id` | true |
| 11-24 fail count | **90** |
| 11-25 fail count | **16** |

---

## Out of scope

- Deleting Jun/Jul history.  
- Keeping V5’s one multi-station icing day-spike.  
- Three open icing spikes on 11-24.  
- Solved-case array on `spike`.  
- Full `spike_try` history for every Jun/Jul close.  
- Moving Jun `solved_case` to Nov.  
- Soft infer-solved without `status`.  
- Blocking V9 on “V8 already applied.”  
- Merging Pack A WO rename into V9.  
- Rewriting V5/V6 CREATE bodies (truncate → [debt 04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md)).
