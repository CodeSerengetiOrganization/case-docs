# Solved-case and spike-try table design draft

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md)  
**Naming on eng seeds:** [03-07](03-07-eng-packet-bound-seed-naming.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types. A pull request must not create these tables from this draft alone.

This draft is two table structures. `solved_case` is closed plant memory (root cause + fixed measures). `spike_try` is one try on an open spike. It is not the rule table. It is not the maintenance log. It is not a pack.

---

## Eng reverse-check vs proto (2026-12-08)

Compared to `case` branch `feature/03-prototype-solved-case`: V2/V3/V9 + `SolvedCaseEntity` / `SpikeTryEntity` / `SpikeStatus` + `RankPacketBuilder` cite format.

### Matches (keep — ideas survived contact with code)

| Design idea | Proto proof |
|---|---|
| `solved_case` nullable import columns + CASE `id` | V2; import allows nulls |
| `spike_id` nullable FK; 1 spike → N `solved_case` (Option A) | V9 `ALTER` + link backfill |
| `spike.status` `open` \| `solved`; score/rank open only | V9 + `SpikeStatus` + builder refuses non-open |
| Equipment as `rack_id` / `fixture_id` / `nest_number` (no equipment name column) | V2 + `RackFixtureNest` |
| Cite label = real `solved_case.id` (`Doc <id>:`) | `RankPacketBuilder.formatCites` |
| No `root_cause` filter on thin gather | `loadCitesByProductCode` |
| Packet cite lines: `fixed_at`, rack/fixture, phenomena, root_cause, fixed_measures | Builder format (nest **not** printed yet) |
| `spike_try` separate table; PK `(spike_id, root_cause)`; required columns | V3 + entity |
| Close path: confirm tries + `spike_condition = stopped` → then `solved_case` + `status = solved` | Design + seed examples; live close API thin in proto (`false_alarm` column — **rename on eng**) |

### Gaps / clarifications (design was fuzzy or ahead of proto)

| Topic                             | Verdict                                                                                                                                                                                                                                                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`station_id` on `solved_case`** | Design prose says “on the row when known.” **Proto has no `station_id` on `solved_case`.** Station lives on fails / `spike_try` / mes stand-in. Do **not** add `station_id` to `solved_case` on eng port unless a new ticket freezes it. Cross-station Pack A filters on **rack/fixture**, not a solved_case station column. |
| **`nest_number` in packet**       | Stored on `solved_case`. Builder cite block does **not** emit nest yet. Eng may add later; not required for E0/E2 shape match.                                                                                                                                                                                               |
| **`spike_try` on eng E0**         | Proto built it. Eng cut **E0 parks `spike_try`** (honesty path does not need it first). Design stays; ship later.                                                                                                                                                                                                            |
| **`false_alarm` column name**     | Proto column is `false_alarm`. **Eng renames to `spike_condition`** (`still present` \| `stopped`). Same meaning: unexpected-fail condition on this spike, not MES EOL pass/fail. Pack story may still say “false-alarm pattern” (seed family) — that is not this column.                                                    |
| **`fixed_at` type + source**      | Proto is `DATE` + `LocalDate`. **Eng freezes clock time** (`DATETIME` / `LocalDateTime`). **Live close:** field engineers enter `fixed_at` after they monitor manufacturing results (experience); when new fails stop, they set the clock. The **calendar day may be later than the storm / fail day** — fix + sign can take more than one day. Do **not** copy `spike_try.recorded_on`. Known seed / Pack A spirit: `… 16:05:00`. Paper import without a known clock may store that report day’s `00:00:00` (or leave null) — do not invent a fake hour. Proto V9 rust link used `TIMESTAMP(CONCAT(fixed_at, ' 16:05:00'))` — eng drops that hack when seeds carry real clock. |
| **Name scrub**                    | Proto seeds still use `WO-ICING-*` / `EOL-COLD-*` / `*-RUST-*`. Eng must rename per [03-07](03-07-eng-packet-bound-seed-naming.md) — design examples below are story text, not eng SoT ids.                                                                                                                                  |
| **Filter by `spike_id`**          | Repository filter record has no `spike_id` param yet. Link column exists; query-by-spike is a small eng add if needed.                                                                                                                                                                                                       |
| **Issue link**                    | Old “issue 03 prepare lookup” → eng issue 03 foundation + deprecated pack note.                                                                                                                                                                                                                                              |

### Does 03-01 cover prototyping ideas?

**Yes for the closed-memory + link + status model** that the rank path used.  
**No as a complete mirror of every proto file** — humidity / mes stand-in are [03-02](03-02-line-humidity-log-design.md); open-spike packs are [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md); gather scope is eng E5.  
**Fix the `station_id`-on-`solved_case` wording** below so eng does not invent a column proto never shipped.

---

**Meanings (locked):**

| Word | Meaning |
|---|---|
| **spike** | “Here is the issue” — case identity + fail bundle + lifecycle (`status`: `open` \| `solved`) |
| **solved_case** | “Problem solved” — confirmed root cause + actions taken (+ cite text) |
| **Link** | `solved_case.spike_id` → `spike.id` when that report belongs to that spike (**Option A**). **Nullable** for pre-CASE paper import. **1 spike → N `solved_case`** allowed. Do not store a solved-case list on `spike`. |

A pack inserts rows into these structures for one false-alarm pattern (seed-family name in note 101 — not the try column). The import example comes from Pack A (cross-station humidity). The pack story stays in the workshop note [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md). The spike-try example shows one open spike with several tries. **A case does not need deny records.** The first ranked cause can be the real root cause: one `confirm` with `spike_condition = stopped` is enough to close.

Open-spike lab plan: [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md) · [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md).  
Tech debt (fold `spike_id` / V8–V9 into V5/V6 on truncate): [04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md).

## Two writes

This file uses two names for two writes into the database.

**Import data.** CASE writes an old field-engineer report into the `solved_case` table. The report was written before CASE, on paper or as an electronic report. An empty field does not stop this write. CASE keeps the empty value. CASE does not invent a value to fill a null or an empty value. **`spike_id` stays NULL** — there was no CASE spike.

**Live close (after CASE).** Engineers may write **one or more** `solved_case` rows with **`spike_id` set** (several fix actions on one EOL case). Case done = set **`spike.status = solved`**. Score only spikes with `status = open`. Cite = `solved_case` rows (linked or import).

**Spike try.** CASE and the field engineer write one row into `spike_try` while the spike is open. The agent suggests the checks. The engineer does a physical check, then records two marks on that try: **`cause_mark`** (is this named root cause present?) and **`spike_condition`** (has the spike’s unexpected-fail condition on the line stopped?). See [Two marks on one try](#two-marks-on-one-try-not-duplicates) — they are not the same question. This write is not import data. A null or an empty value rejects this write. `spike_condition` is a column on `spike_try` (proto named it `false_alarm`; eng renames). The try that sets `spike_condition = stopped` is the close signal. On that close, CASE writes **one `solved_case` per `cause_mark = confirm`** on that spike (copy rack / fixture / nest / product / phenomena family from the try; `fixed_measures` from the check text or engineer entry; `spike_id` set; **`fixed_at` from the engineer — not from `recorded_on`**), then sets **`spike.status = solved`**. Denied tries do not become `solved_case` rows. Full loop: [Field engineer try loop](#field-engineer-try-loop) below.

**Close path (not E0):** Proto only saves the try. Live close = on `spike_condition = stopped`, one dedicated step writes **one `solved_case` per current confirm** (copy rack / fixture / nest / product / phenomena from the try; `spike_id` set) and sets `spike.status = solved`. **`fixed_at` is engineer-entered** after the team watches manufacturing results for a while (by experience); when new fails stop, they enter the clock time. Do **not** copy try `recorded_on` into `fixed_at`. Not paper import. Not the packet builder. Build + AC: [`10`](../issues/10-case-closes-a-spike-from-confirmed-tries.md). UI entry control: [`10-ui-close-spike-enter-fixed-at`](10-ui-close-spike-enter-fixed-at.md).

## Two row types

An old report and a spike try do not share one table. The facts differ.

| Shape | Table | When | What the row records |
|---|---|---|---|
| Old report | `solved_case` | Before CASE. Paper and electronic reports have the same facts. This write is import data. | Rack id, fixture id, nest number, product code when the report names it, the phenomena, the confirmed root cause, the fixed measures, and the clock time of those measures (`fixed_at`). |
| Spike try | `spike_try` | After CASE is deployed. One row per check try on an open spike. | The cited root cause, the cause mark, the check, and the spike condition. |

The agent suggests more than one allowed check. Each suggestion has a probability percentage. The field engineer does a physical check, then marks the root cause and the spike condition. CASE stores those two marks. The agent's sentence is not the record. The percentage is not a mark.

`cause_mark` is `confirm` or `deny` on the **named root cause for that try**. Confirm = that cause was present. Deny = that cause was **absent** after the check (not “the agent was wrong” as free text — the engineer ruled that cause out). The case stays open while `spike_condition` is `still present`. The row where `spike_condition` is `stopped` closes the case. The next spike cites every confirmed cause on that spike. A denied cause is not a cite. Both of those rows are spike tries. Import data must not add deny rows the engineer never wrote.

## Why these columns

`station_id` alone is not enough. A station label can change in a week. The row also stores `rack_id`, `fixture_id`, and `nest_number`. Those are the same ids as `spike_failed_result`. The equipment master owns the names. This row does not store an equipment name. Import data must not invent an id for a null or an empty value.

The same rack, fixture, and nest can test several products. Those products can share one housing and one pin definition. A search on the fixture alone can cite the wrong product. The row stores `product_code` so the search can tell the products apart.

A **paper import** old report has no CASE spike. `spike_id` is NULL. The report still holds the tracking facts: rack id, fixture id, nest number, optional `product_code`, phenomena, confirmed root cause, fixed measures, and when those measures were taken.

A **lab or live** fix report that belongs to a CASE spike **must** set `spike_id`. Several reports may share one spike. Case closed is `spike.status = solved`, not “exactly one `solved_case`.”

The report may also name the product. When it does, import data stores `product_code`. When it does not, that field stays empty. A spike try reads `product_code` from the spike. `product_name` is only the label.

The DUT serial is one unit. The search does not use it. A shared pin-family id waits until Jonathan names where that definition lives.

## Shared fields

| Field | What it tracks |
|---|---|
| id | The id CASE assigns. The packet cites this id on a `solved_case` row. |
| rack_id | The rack. Same word as `spike_failed_result.rack_id`. |
| fixture_id | The fixture. |
| nest_number | The nest. |
| product_code | The product. Same word as `spike.product_code`. Import data may leave this empty. |

**`solved_case` does not store `station_id` in the proto schema** (V2/V9). Station for cites is inferred from rack/fixture (equipment master) or from the open spike’s fails. Do not add `station_id` to `solved_case` without a new freeze. A **spike try** must have `product_code` and `station_id`. The spike try uses `failed_test_item` from the spike. The old report uses `phenomena` for what the engineer saw.

## Empty fields

A null or an empty value does not block a read. CASE returns the stored row and shows the empty column.

### Import data

An old report may leave any fact empty or null. Import data still writes that report into the `solved_case` table. CASE still assigns `id`. CASE must not invent a value for a null or an empty column. CASE keeps the empty or null value. An empty column does not stop import data.

### Spike try

A spike try is written only while the spike is open, after CASE is on the line. CASE and the field engineer write it together. Every column on that row is required. A null or an empty value rejects that write.

The required fields are `spike_id`, `product_code`, `station_id`, `rack_id`, `fixture_id`, `nest_number`, `failed_test_item`, `root_cause`, `cause_mark`, `check`, `spike_condition`, and `recorded_on`.

Equipment and nest on the try come from the **fail bundle / operator entry**, not from a nest column on `spike` (the spike row has no nest). CASE must not invent the nest. The try stays unwritten until every required field has a value.

## Old report / closure — `solved_case`

The field engineer records the phenomena. They retest several DUTs. They write the confirmed root cause and the fixed measures they took. They write **when** the storm stopped from their view (`fixed_at` — **datetime**), so fails after that moment can be compared to the fix. That clock may fall on a **later calendar day** than the first fails — engineers may need more time to fix and sign. The report does not list each check try. Any column in the table below may be empty on **import**. A real import of an old report may store a null or an empty value in a column.

| Field | What it tracks |
|---|---|
| **spike_id** | The spike this fix report belongs to. **NULL** on paper import. **Required (non-null)** when the report is for a live/lab CASE spike. Many rows may share one spike. |
| product_code | The product on the report. Empty when the report does not name it. |
| phenomena | What the engineer saw. |
| root_cause | The cause the engineer confirmed. |
| fixed_measures | The fixed measures the engineer wrote. These words are not the six checks. |
| fixed_at | The **datetime** the field engineers enter as “machine fixed / storm stopped from this moment.” Needed to judge fails after the fix. **Live close:** engineer entry after they monitor manufacturing results for a period (experience-based); not auto-copied from `spike_try.recorded_on`. **Day may lag the storm day.** **Paper import:** from the old report (or null / that report day’s `00:00:00` if clock unknown). Known lab seeds often use `16:05:00`. Proto was date-only; **eng uses datetime**. |

### Example — Pack A import data (no spike)

This import leaves `product_code` and `spike_id` null. Eng rename of equipment ids still follows [03-07](03-07-eng-packet-bound-seed-naming.md) when porting packs. Proto V2 seeded date-only `2025-07-15`; eng example carries clock time.

| spike_id | rack_id | fixture_id | nest_number | product_code | phenomena | root_cause | fixed_measures | fixed_at |
|---|---|---|---|---|---|---|---|---|
| NULL | EOL-1-RACK | EOL-1-FIX | 1 | NULL | switch-open | pin head rusting | Replace the pin | 2025-07-15 16:05:00.000 |

`fixed_at` is datetime. This example uses `2025-07-15 16:05:00.000` (Pack A spirit). Live close may use a later calendar day than the storm. Paper import with no known clock may use `00:00:00` that report day or leave null — do not invent a fake hour.

## Spike try — `spike_try`

Every column on a spike try is required. `product_code` comes from the open spike. `station_id`, `rack_id`, `fixture_id`, `nest_number`, and `failed_test_item` come from the **fail bundle / operator entry**. `spike_id` ties the tries to that spike.

| Field | What it tracks |
|---|---|
| spike_id | The spike these tries belong to. An old report has no spike id. |
| root_cause | The named cause for this try. Same word as the old report. A blank cause rejects the write. |
| cause_mark | `confirm` or `deny` on **this try’s** `root_cause`. Confirm = that cause was present. Deny = that cause was absent after the check (ruled out). |
| check | The action the engineer performed. The check has no mark of its own. Retest the unit. Swap the rack. Swap the fixture. Replace the pin. Replace the relay board. Open the wire. |
| spike_condition | `still present` or `stopped`. Answers: **is the spike’s unexpected-fail condition on the line still happening?** Not MES pass/fail SoT. Not “is this root cause wrong?” Still present → case stays open. Stopped → close. Proto column name was `false_alarm`. |
| recorded_on | The clock time of this try. A calendar date alone is not enough. |

Primary key in proto: **`(spike_id, root_cause)`**. Rules for that key: see [Try identity and re-try](#try-identity-and-re-try) below.

### Two marks on one try (not duplicates)

| Field | Question it answers | Not this |
|---|---|---|
| **`cause_mark`** | After this check, is **this named root cause** present or absent? | Whether the whole spike/case is done |
| **`spike_condition`** | After this check, has the **open spike’s unexpected-fail condition** on the line **stopped**? | Whether one allowlist cause was correct; not MES manufacturing-result pass/fail; not a product EOL `overall_result` |

They are **not** business duplicates. Same try can be:

| `cause_mark` | `spike_condition` | Meaning |
|---|---|---|
| `confirm` | `stopped` | First (or final) cause found; case closes — **happy path, zero denies** |
| `confirm` | `still present` | This cause found; something else still drives unexpected fails |
| `deny` | `still present` | This cause ruled out; case still open |
| `deny` | `stopped` | Rare / odd — cause absent but engineer says the condition stopped; freeze later if needed. Default UI: deny implies still present |

`spike_condition` means “the unexpected-fail pattern on this spike.” It is not a separate entity table. It is not MES product-test SoT. Seed-pack language “false-alarm pattern” (note 101) names a **family of plant stories**, not this column.

#### Why both fields (they look redundant)

**Objection:** If the engineer **denies** a recommendation, they have already shown the unexpected-fail condition is still there. Why keep `spike_condition`?

**Answer:** Deny answers only “this named cause was **absent**.” It does **not** answer “has the spike’s unexpected-fail condition **stopped**?” Those feel the same on a **deny** row. On the floor, deny almost always pairs with `still present`. The UI can default that. That correlation does **not** make the column useless.

The column exists for the **confirm** fork:

| If we drop `spike_condition` | What breaks |
|---|---|
| Treat every `confirm` as close | Wrong when one spike has **two** causes — first confirm, storm still runs |
| Treat `confirm` as never close | Then CASE still needs a close signal somewhere else |

Non-redundant cases:

- `confirm` + `still present` → cause found; case stays open  
- `confirm` + `stopped` → close  

**Close is not “cause present.” Close is “condition stopped.”** Deny does not carry that fork.

**Delete rule:** If a later design drops this column from `spike_try`, it must add a **separate close action** (explicit status write). The same fact still lives somewhere — just not on every try row.

### Field engineer try loop

This is the live path after CASE is on the line. It is not paper import.

```text
open spike (status = open)
  → agent ranks allowlist checks (cite-or-drop gated elsewhere)
  → engineer picks one named cause + check
  → physical check
  → write spike_try (cause_mark + spike_condition)
  → if spike_condition = still present: case stays open; may try another cause
  → if spike_condition = stopped: close after engineer enters fixed_at
       (solved_case from confirms + fixed_at engineer-entered + status = solved)
```

| Step | What the engineer does | What CASE stores |
|---|---|---|
| Confirm + stop (zero denies OK) | First (or only) recommendation is right; condition cleared | `cause_mark = confirm`, `spike_condition = stopped` → close |
| Deny (any count) | Marks a suggested cause **absent** after the check | `cause_mark = deny`, usually `spike_condition = still present` |
| Confirm (case still open) | Marks a cause **found**; unexpected fails may still continue | `cause_mark = confirm`, `spike_condition = still present` |
| Confirm + stop | Marks a cause found and the unexpected-fail condition **stopped** | `cause_mark = confirm`, `spike_condition = stopped` → close |

**Deny records are not required on a case.** One spike can close with zero deny rows (first confirm + `spike_condition = stopped`). The engineer may also deny cause A, deny cause B, … on **different** `root_cause` values, then confirm cause C. The next spike’s cites use **confirm** rows only.

**Deny does not close.** Only `spike_condition = stopped` closes. A deny never writes `solved_case`.

**Related product notes (loop intent, not table SoT):** [`07-packet-quality.md`](../../../../project-vector/notes/casepath/07-packet-quality.md) · [`06-plant-memory-and-live-checks.md`](../../../../project-vector/notes/casepath/06-plant-memory-and-live-checks.md).

### Try identity and re-try

Proto PK is `(spike_id, root_cause)` — **one row per named cause per spike**.

| Situation | Rule |
|---|---|
| Deny cause A, then deny cause B | OK — different `root_cause` |
| Confirm cause A, then confirm cause B | OK — different `root_cause` |
| Second try on the **same** `root_cause` | **Not** a second insert under this PK. Proto keeps **one row per cause per spike**, so CASE **updates** that row (new `cause_mark`, `check`, `spike_condition`, `recorded_on`) or refuses until a later ticket adds versioned tries. Do not invent a silent second row. **Typical plant case:** the engineer changes judgment on that cause — e.g. denied icing, later confirms it (or the reverse). Same rule for a new check text or a later `spike_condition` on that cause. This is **not** “try a different recommendation” (that is a different `root_cause` → new row). |

Default for eng when `spike_try` ships: **update-in-place on the same `(spike_id, root_cause)`** if the engineer revisits that cause. Keep an audit of prior marks only if a later ticket freezes append-only history.

#### Why update-in-place, not a new line for every re-try

**Question the table must answer for rank/close:** For this spike, what is the **current** mark on each named cause? Cite uses **confirm** only. Close uses confirms + `spike_condition = stopped`. Those consumers need **one truth per cause**, not a diary.

**Why not append a new row every time:**

| Append-every-try | Cost / risk |
|---|---|
| Second row same `root_cause` | Breaks proto PK `(spike_id, root_cause)`, or forces a new key (`try_id` / sequence) and “which row is current?” on every read |
| Keep deny + later confirm as two rows | Easy to cite the wrong mark, double-count, or teach the model a dead deny |
| Full try history | Useful for audit / training later — **not** required for E0 honesty path or closed `solved_case` memory |

**First cut:** store the **latest judgment** on that cause. Delete the history until a plant ticket proves the diary is needed. If that ticket comes, switch to append-only (or versioned tries) and make **current mark** an explicit query (max `recorded_on`, or `is_current`). Do not invent silent second rows under the current PK.

### Example — confirms, deny, then close on one spike

One spike. The engineer does not know all causes at the start. This write is a spike try, not import data. Mocked values match proto V3 shape (plus one deny row). **Happy path without deny:** a single row `confirm` + `spike_condition = stopped` is also valid (not shown).

| spike_id | station_id | rack_id | fixture_id | nest_number | product_code | failed_test_item | root_cause | cause_mark | check | spike_condition | recorded_on |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1001 | EOL-2 | EOL-2-RACK | EOL-2-FIX | 1 | BCM | switch-open | pin head rusting | confirm | Replace the pin | still present | 2026-11-24 14:00:00.000 |
| 1001 | EOL-2 | EOL-2-RACK | EOL-2-FIX | 1 | BCM | switch-open | probe / pin icing | deny | Retest the unit | still present | 2026-11-24 14:10:00.000 |
| 1001 | EOL-2 | EOL-2-RACK | EOL-2-FIX | 1 | BCM | switch-open | relay life | confirm | Replace the relay board | stopped | 2026-11-24 14:20:00.000 |

The first row confirms `pin head rusting`. The spike condition is still present. The case stays open. The second row **denies** `probe / pin icing` — that cause was absent; the next spike does **not** cite it. The third row confirms `relay life` and stops the spike condition. That close writes **two** `solved_case` rows (rusting + relay) with `spike_id = 1001`, sets `spike.status = solved`, and does **not** write a solved row for icing.

## Lab Jun/Jul (V5/V6)

**1 spike per station.** V5 icing today is 1 day-spike for three Colds — V9 **splits** each icing day into **3** spikes (COLD-1/2/3) and moves fails by `station_id`. V9 **backfills** Jun/Jul history to `status = solved`, then tightens the column (`NOT NULL` + `DEFAULT 'open'`). **Option A** link: COLD-1 ← **two** `solved_case` rows, both `EOL-COLD-1-FIX` (replace + clean; same fixture as fails); COLD-2/3 ← one row each. Link icing cites by **`fixture_id` + `fixed_at`**, not rack alone. **Ban** fake `…FIX-A` / `…FIX-B`. Rusting stays 1 spike/event. Details: [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md) · [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md).

## Out of scope

- The rule table.
- The maintenance log.
- Part life.
- A DUT serial column on this row.
- Equipment names on this row.
- A housing or pin-family id.
- **`station_id` on `solved_case`** (not in proto; do not sneak it in on E0).
- SQL types and the migration body (V9 owns `spike.status` + `solved_case.spike_id`).
- Inventing paper-import `spike_id` values.
- Shipping `spike_try` in eng E0 (parked; design kept).
- Answer-cue ids in seeds (`ICING` / `RUST` / `COLD` / `HOT`) — [03-07](03-07-eng-packet-bound-seed-naming.md).
