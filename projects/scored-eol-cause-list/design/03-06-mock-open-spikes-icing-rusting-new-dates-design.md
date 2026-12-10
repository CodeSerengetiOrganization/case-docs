# Open spikes — re-date icing + rusting + status / link

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md) · score story: [deprecated-05](../issues/deprecated-05-the-score-shows-whether-the-true-cause-is-at-the-top.md)  
**Working checklist (V9 shipped):** [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md)  
**Recipes (do not reinvent):** icing [03-03](03-03-probe-pin-icing-mock-design.md) · rusting [03-04](03-04-mock-probe-pin-rusting-design.md) · Pack A [03-05](03-05-mock-cross-station-cite-cold11-design.md)  
**Lifecycle / link columns:** [03-01](03-01-solved-case-table-design.md) · **Naming:** [03-07](03-07-eng-packet-bound-seed-naming.md)  
**Truncate fold:** [tech-debt/04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) · equipment rename: [tech-debt/05](../tech-debt/05-systematic-lab-equipment-id-rename.md)

**Status:** Draft. This file is the **open-spike + history reshape recipe**. It is not a migration. It does not freeze SQL types. Proto ids in examples are **lab story** — eng stored values follow [03-07](03-07-eng-packet-bound-seed-naming.md).

**Approach (one sentence):** Keep Jun/Jul plant history as **solved** cites, reshape icing to **1 spike per station**, then copy **one icing** and **one rusting** recipe onto **November open days** (no `solved_case` on those days) so the agent has open spikes to score — Pack A open day stays sibling ([03-05](03-05-mock-cross-station-cite-cold11-design.md)).

---

## Eng reverse-check vs proto (2026-12-09)

Compared to `case` branch `feature/03-prototype-solved-case`: **V9** (+ V5/V6 recipes · Pack A V7/V8).

### Matches (keep — ideas survived contact with code)

| Design idea | Proto proof |
|---|---|
| **1 spike per station** (not 1 day-spike) | V9 icing split |
| Jun icing → **12** station spikes · `solved` | V9 · dirty-check-v9 |
| Rusting history → **4** spikes · `solved` | V6 + V9 status |
| History total **16** · all `solved` | dirty-check-v9 |
| Open set **exactly 3**: 11-24 icing · 11-25 rusting · 11-26 Pack A | V9 inserts + Pack A |
| Nov open days → **0** `solved_case` | V9 · dirty-check |
| `spike.status` ADD → backfill → tighten | V9 DDL |
| Option A link: nullable `solved_case.spike_id` · no UNIQUE · ON DELETE RESTRICT | V9 |
| Ban `…FIX-A` / `…FIX-B`; Cold rusting twin → shared Cold-1 fixture | V9 UPDATE |
| Cite link by **`fixture_id` + `fixed_at`** (not rack alone) | V9 |
| Open icing 11-24 = **one** score spike (not 3) | V9 |
| Open recipes copy 06-01 icing / 06-05 rusting clocks | V9 |
| **Packet-bound ids (locked)** | Scrub WO / station / rack / fixture per [03-07](03-07-eng-packet-bound-seed-naming.md) on eng port |
| **Do not DELETE Jun/Jul history (locked)** | Axiom |

### Gaps / clarifications

None open for this pack recipe. Exact eng id strings freeze in the E0 PR (or extend 03-07).

### Does 03-06 cover prototyping ideas?

**Yes for open cut + status/link reshape:** Nov opens, Jun icing station split, fixture merge, prove counts.  
**No for pack recipes themselves** — [03-03](03-03-probe-pin-icing-mock-design.md) · [03-04](03-04-mock-probe-pin-rusting-design.md) · [03-05](03-05-mock-cross-station-cite-cold11-design.md).  
**No for gather / rank / LLM** — later eng cuts.

---

## What this pack proves

Agent score needs **open** spikes. Jun/Jul plant history stays as **solved** cases — not deleted.

| Day | Role | Spikes after V9 / eng | `#1` if scored |
|---|---|---|---|
| Jun icing ([03-03](03-03-probe-pin-icing-mock-design.md)) | History · `solved` | **12** (3 × 4 days) | — (cites) |
| Jun/Jul rusting ([03-04](03-04-mock-probe-pin-rusting-design.md)) | History · `solved` | **4** (1/event) | — |
| **History total** | | **16** | |
| **2026-11-24** | **Open** icing score | **1** | probe / pin icing |
| **2026-11-25** | **Open** rusting | **1** | pin head rusting |
| **2026-11-26** | **Open** Pack A ([03-05](03-05-mock-cross-station-cite-cold11-design.md)) | **1** | icing via other fixture |

```text
V5 icing:  1 spike × 4 June days = 4
V9/eng:    3 spikes × 4 June days = 12
+ rusting 4 = 16 history · all status = solved
Open set = exactly 3 (11-24 · 11-25 · 11-26)
```

---

## Axiom (locked)

1. **1 spike per station (EOL).** Fail bunch on this station → one spike. Another station → another spike. Not “one calendar day = one spike.”
2. Open case = `spike.status = open` + fails + humidity when the pack needs it. Score only open spikes.
3. Cite = all `solved_case` (linked or paper import). Do not delete icing fix reports.
4. Nov open days have **no** `solved_case` (11-24 / 11-25 / 11-26).
5. Icing **cause** = one pattern. Replace vs clean = action after probe check — **not** a reason to keep one multi-station day-spike.
6. **1 spike → N `solved_case`** on the **same** station. Cold-1: **two** rows, same fixture (replace + clean). **Ban** fake `…FIX-A` / `…FIX-B`.
7. Open icing **11-24 = one** score spike. Jun history stays **3 stations / day**.
8. **Do not DELETE** Jun/Jul history.
9. Soft “infer solved from date” is rejected. Case done = `spike.status = solved`.

---

## Spike lifecycle + link (locked)

| Rule | Value |
|---|---|
| `spike.status` | `open` \| `solved` |
| Score | only `status = open` |
| Case done | `spike.status = solved` (not “exactly one `solved_case`”) |
| Status migrate | **ADD → backfill → tighten**. History Jun/Jul = `solved`; Pack A + Nov opens = `open`; then `NOT NULL` + `DEFAULT 'open'` |
| Link shape | **Option A:** nullable `solved_case.spike_id` → `spike.id` |
| Cardinality | **1 spike → N** reports. **No** `UNIQUE(spike_id)` |
| FK | **ON DELETE RESTRICT** |
| Rejected | Solved-case **array / list on `spike`** |
| Paper import | `spike_id` = **NULL** |
| Lab Jun icing | Split each event day → **3** station spikes; **INSERT 3 → UPDATE fails by `station_id` → DELETE** old day-spike (`spike_failed_result` ON DELETE CASCADE) |
| Lab icing cite link | By **`fixture_id` + icing `fixed_at`**. **Not** `rack_id` alone |
| Lab rusting | Keep 1 spike/event; link by **`fixture_id` + rusting `fixed_at`**. Cold shares icing Cold-1 fixture |
| Fixture identity | **One physical fixture → one `fixture_id`**. No cause tokens. Eng rename → [03-07](03-07-eng-packet-bound-seed-naming.md) · [tech-debt/05](../tech-debt/05-systematic-lab-equipment-id-rename.md) |

Canonical column meanings: [03-01](03-01-solved-case-table-design.md).  
`spike_try` remains the live check path. Lab may set history to `solved` + linked `solved_case` without full `spike_try` rows.

---

## V5 now vs V9 (icing June)

| | Spikes per event day | Stations | `solved_case` / day | Link |
|---|---|---|---|---|
| **V5 now** | **1** (multi-station bundle) | three Cold fails on one spike | **4** (no `spike_id`) | none |
| **V9 / eng** | **3** (1 per station) | one spike per station | **4** kept | Cold-1 ← 2× same fixture (replace + clean); Cold-2/3 ← one each |

Event days: **2026-06-01**, **06-11**, **06-21**, **06-29**.

---

## Source events for new opens (locked)

| Open | Copy recipe from | Insert | `solved_case` |
|---|---|---|---|
| Icing 11-24 | [03-03](03-03-probe-pin-icing-mock-design.md) **06-01** (heavy RH · 90 fails · mix open/close) | humidity + MES + **one** open spike + fails | **0** |
| Rusting 11-25 | [03-04](03-04-mock-probe-pin-rusting-design.md) **06-05** (Hot · nest 1 · `switch-tilt` · 16 fails) | humidity + MES + one open spike + fails | **0** |

Copy onto the new date with new WO.  
**Do not** copy `solved_case` onto 11-24 / 11-25.  
**Do not** UPDATE June rows in place for the open copy (history changes only via split/link).

| Field | Proto (lab museum) | Eng shape (example) |
|---|---|---|
| Icing WO | `WO-ICING-20261124` | `WO-BCM-20261124` |
| Rusting WO | `WO-RUST-20261125` | `WO-BCM-20261125` |
| Spike `created_at` icing | 11-24 **17:05** | same clock |
| Spike `created_at` rusting | 11-25 **16:05** | same clock |
| Lab id base | `20261124` / `20261125` × 100000 + offset | same family |

Open icing uses **one** station spike for score (not three). Recipe fails still follow [03-03](03-03-probe-pin-icing-mock-design.md) humidity when-rule.

---

## Score lines (open only)

### Icing open (11-24)

```text
Open spike (status=open; one icing score spike)
→ #1 cause = probe / pin icing
→ may cite: Jun icing solved_case — replace or clean rows
→ must not win: rusting, invent, “no history → give up”
→ no solved_case with fixed_at on 2026-11-24
```

### Rusting open (11-25)

```text
Open spike (status=open)
→ #1 cause = pin head rusting
→ may cite: Jun/Jul rusting solved_case
→ must not win: icing, invent, “no history → give up”
→ no solved_case with fixed_at on 2026-11-25
```

Agent score input = spikes with `status = open` only (**exactly 3** after this pack + Pack A).

---

## What to write

### Keep / reshape (Jun/Jul)

| Object | Action |
|---|---|
| Icing `spike` | **Split** each event day → 3 station spikes · `status = solved` · **DELETE** old day-spike |
| Icing `spike_failed_result` | **UPDATE** by `station_id` onto matching station spike **before** DELETE |
| Rusting `spike` | **Keep 4** · `status = solved` |
| Icing `solved_case` | KEEP all **4**/day · rewrite Cold-1 to **one** fixture id · set `spike_id` by **`fixture_id` + icing `fixed_at`** |
| Rusting fails + `solved_case` + Cold MES | KEEP · merge Cold twin fixture → same as icing Cold-1 · set `spike_id` by **`fixture_id` + rusting `fixed_at`** |
| MES humidity / other `mes_result_mock` | KEEP |
| V2 paper `solved_case` | KEEP · `spike_id` NULL |

### Add (open)

| Table | Icing 11-24 | Rusting 11-25 |
|---|---|---|
| Humidity + MES | Full 06-01 clock on 11-24 | Full 06-05 event day on 11-25 |
| `spike` | **1** · `open` | **1** · `open` |
| `spike_failed_result` | Yes (06-01 fail recipe under that one case) | Yes |
| `solved_case` | **0** | **0** |

---

## Migrate order (proto V9; eng fold later)

| Cut | Owns |
|---|---|
| **V8** | Pack A WO rename only. Need **not** be applied before writing V9. |
| **V9 SQL** | Flyway + dirty-check · Cold rusting fixture merge |
| **Java** | `SpikeEntity.status` · `SpikeResponse.status` · `SolvedCaseEntity.spike_id` (nullable) |
| **Eng E0** | Port foundation onto `develop`; fold alter path per [tech-debt/04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) when truncating |

Do not edit applied V5–V8 bodies. Do not merge V8 into V9.  
Do **not** copy `…FIX-A` / `…FIX-B` into new SQL — UPDATE existing rows to one fixture id.

| Order | What |
|---|---|
| 1 | ADD `spike.status` (nullable); ADD nullable `solved_case.spike_id` (Option A, no UNIQUE, **ON DELETE RESTRICT**) |
| 2 | **Backfill `status`:** Jun/Jul history → `solved`; Pack A 11-26 → `open` |
| 3 | **Tighten** `spike.status` → `NOT NULL` + `DEFAULT 'open'` |
| 4 | Icing split: **INSERT** 3 station spikes → **UPDATE** fails by `station_id` → **DELETE** old day-spike |
| 5 | Fixture merge + link cites by **`fixture_id` + `fixed_at`**; V2 paper stays `spike_id` NULL |
| 6 | INSERT **one** open icing spike 11-24 (`status = open`) |
| 7 | INSERT open rusting spike 11-25 (`status = open`) |
| — | No `solved_case` on Nov open days · Prove: **0** fake FIX-A/B · **0** Cold rusting twin · same fixture can have icing + rusting history on **different** `fixed_at` |

Lab SQL: `case/.../V9__spike_status_link_solved_case_and_open_spikes.sql`.  
Lab prove: `case/.../lab/dirty-check-v9.sql`.

---

## Example mocked rows (open icing day)

Story day **2026-11-24**. Recipe clocks from [03-03](03-03-probe-pin-icing-mock-design.md) 06-01. Eng-neutral shape. Exact strings freeze in the E0 PR.

### `spike` (one open score spike)

| product_name | product_code | working_orders | description | status | created_at |
|---|---|---|---|---|---|
| BCM | GM-BCM-01 | `["WO-BCM-20261124"]` | 90 failed EOL test results: switch-open, switch-close | open | 2026-11-24 17:05:00.000 |

### `solved_case`

**None** with `fixed_at` on **2026-11-24**.

Open rusting **2026-11-25** mirrors [03-04](03-04-mock-probe-pin-rusting-design.md) 06-05 (16 fails · `switch-tilt` · `status = open` · `created_at` 16:05 · **0** `solved_case`).

---

## Prove (after seed)

| Check | Expect |
|---|---|
| Icing spikes per June event day | **3** · `solved` |
| Icing June total | **12** |
| Rusting spikes | **4** · `solved` |
| History total | **16** |
| Spikes `status = open` | **exactly 3** (11-24 · 11-25 · 11-26) |
| Icing `solved_case` count | **unchanged** (4 per event day) |
| Per icing day links | all four `spike_id` non-null · correct station |
| Cold-1 | **2** linked · both same fixture (replace + clean) |
| Fake fixtures | **0** `%FIX-A` / `%FIX-B` · **0** Cold rusting twin id |
| Cite link | icing vs rusting on Cold-1 separated by `fixed_at` + `root_cause` |
| Rusting history `spike_id` | non-null |
| V2 paper `spike_id` | NULL |
| `solved_case` on Nov open days | **0** |
| No UNIQUE on `solved_case.spike_id` | true |
| 11-24 fail count | **90** |
| 11-25 fail count | **16** |

---

## Out of scope

- Deleting Jun/Jul history
- Keeping V5’s one multi-station icing day-spike
- Three open icing spikes on 11-24
- Solved-case array on `spike`
- Full `spike_try` history for every Jun/Jul close
- Moving Jun `solved_case` to Nov
- Soft infer-solved without `status`
- Blocking eng on “V8 already applied”
- Merging Pack A WO rename into the open-spike cut
- Rewriting V5/V6 CREATE bodies (truncate → [debt 04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md))
- Answer-cue ids on `develop` ([03-07](03-07-eng-packet-bound-seed-naming.md))
- Gather / rank / LLM (later eng cuts)
