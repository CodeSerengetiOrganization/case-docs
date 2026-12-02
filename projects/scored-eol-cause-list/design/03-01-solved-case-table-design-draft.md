# Solved-case and spike-try table design draft

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types. A pull request must not create these tables from this draft alone.

This draft is two table structures. `solved_case` is closed plant memory (root cause + fixed measures). `spike_try` is one try on an open spike. It is not the rule table. It is not the maintenance log. It is not a pack.

**Meanings (locked):**

| Word | Meaning |
|---|---|
| **spike** | “Here is the issue” — case identity + fail bundle + lifecycle (`status`: `open` \| `solved`) |
| **solved_case** | “Problem solved” — confirmed root cause + actions taken (+ cite text) |
| **Link** | `solved_case.spike_id` → `spike.id` when that report belongs to that spike (**Option A**). **Nullable** for pre-CASE paper import. **1 spike → N `solved_case`** allowed. Do not store a solved-case list on `spike`. |

A pack inserts rows into these structures for one false-alarm pattern. The import example comes from Pack A (cross-station humidity). The pack story stays in the workshop note [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md). The spike-try example is one spike with two confirmed causes.

Open-spike lab plan: [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md) · [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md).  
Tech debt (fold `spike_id` / V8–V9 into V5/V6 on truncate): [04](../tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md).

## Two writes

This file uses two names for two writes into the database.

**Import data.** CASE writes an old field-engineer report into the `solved_case` table. The report was written before CASE, on paper or as an electronic report. An empty field does not stop this write. CASE keeps the empty value. CASE does not invent a value to fill a null or an empty value. **`spike_id` stays NULL** — there was no CASE spike.

**Live close (after CASE).** Engineers may write **one or more** `solved_case` rows with **`spike_id` set** (several fix actions on one EOL case). Case done = set **`spike.status = solved`**. Score only spikes with `status = open`. Cite = `solved_case` rows (linked or import).

**Spike try.** CASE and the field engineer write one row into `spike_try` while the spike is open. The agent suggests the checks. The engineer does a physical check, then marks the root cause and the false alarm. CASE stores both marks. This write is not import data. A null or an empty value rejects this write. The try that sets `false_alarm = stopped` is the close signal; CASE then persists `solved_case` + `spike.status = solved` as above.

## Two row types

An old report and a spike try do not share one table. The facts differ.

| Shape | Table | When | What the row records |
|---|---|---|---|
| Old report | `solved_case` | Before CASE. Paper and electronic reports have the same facts. This write is import data. | Rack id, fixture id, nest number, product code when the report names it, the phenomena, the confirmed root cause, the fixed measures, and the timestamp of those measures. |
| Spike try | `spike_try` | After CASE is deployed. One row per check try on an open spike. | The cited root cause, the cause mark, the check, and the false alarm. |

The agent suggests more than one allowed check. Each suggestion has a probability percentage. The field engineer does a physical check, then marks the root cause and the false alarm. CASE stores those two marks. The agent's sentence is not the record. The percentage is not a mark.

`cause_mark` is `confirm` or `deny`. A confirm means the engineer found that cause. A deny means that cause was absent. The case stays open while `false_alarm` is `still present`. The row where `false_alarm` is `stopped` closes the case. The next spike cites every confirmed cause on that spike. A denied cause is not a cite. Both of those rows are spike tries. Import data must not add deny rows the engineer never wrote.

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

`station_id` is on the row when it is known. Import data may leave `station_id` empty. A spike try must have `product_code` and `station_id`. The spike try uses `failed_test_item` from the spike. The old report uses `phenomena` for what the engineer saw.

## Empty fields

A null or an empty value does not block a read. CASE returns the stored row and shows the empty column.

### Import data

An old report may leave any fact empty or null. Import data still writes that report into the `solved_case` table. CASE still assigns `id`. CASE must not invent a value for a null or an empty column. CASE keeps the empty or null value. An empty column does not stop import data.

### Spike try

A spike try is written only while the spike is open, after CASE is on the line. CASE and the field engineer write it together. Every column on that row is required. A null or an empty value rejects that write.

The required fields are `spike_id`, `product_code`, `station_id`, `rack_id`, `fixture_id`, `nest_number`, `failed_test_item`, `root_cause`, `cause_mark`, `check`, `false_alarm`, and `recorded_on`.

The spike row may still store a null `nest_number`. CASE must not write that null into the spike try. CASE must not invent the nest. The try stays unwritten until the spike has a value in every required field.

## Old report / closure — `solved_case`

The field engineer records the phenomena. They retest several DUTs. They write the confirmed root cause and the fixed measures they took. They write the timestamp when those measures were taken. The report does not list each check try. Any column in the table below may be empty on **import**. A real import of an old report may store a null or an empty value in a column.

| Field | What it tracks |
|---|---|
| **spike_id** | The spike this fix report belongs to. **NULL** on paper import. **Required (non-null)** when the report is for a live/lab CASE spike. Many rows may share one spike. |
| product_code | The product on the report. Empty when the report does not name it. |
| phenomena | What the engineer saw. |
| root_cause | The cause the engineer confirmed. |
| fixed_measures | The fixed measures the engineer wrote. These words are not the six checks. |
| fixed_at | The timestamp when the fixed measures were taken. |

### Example — Pack A import data (no spike)

The id columns in the table below are example words, not plant ids. This import example leaves `product_code` and `spike_id` empty.

| spike_id | rack_id | fixture_id | nest_number | product_code | phenomena | root_cause | fixed_measures | fixed_at |
|---|---|---|---|---|---|---|---|---|
| empty | id from the report | id from the report | number from the report | empty | switch-open | pin head rusting | Replace the pin | 2025-07-15 |

`fixed_at` is a calendar timestamp. This example uses 2025-07-15.

## Spike try — `spike_try`

Every column on a spike try is required. The rows read `product_code`, `station_id`, `rack_id`, `fixture_id`, and `nest_number` from the open spike. `spike_id` ties the tries to that spike.

| Field | What it tracks |
|---|---|
| spike_id | The spike these tries belong to. An old report has no spike id. |
| root_cause | The named cause for this try. Same word as the old report. A blank cause rejects the write. |
| cause_mark | `confirm` or `deny` on that cause. Confirm means the engineer found the cause. Deny means the cause was absent. |
| check | The action the engineer performed. The check has no mark of its own. Retest the unit. Swap the rack. Swap the fixture. Replace the pin. Replace the relay board. Open the wire. |
| false_alarm | `still present` or `stopped`. Still present leaves the case open. Stopped closes the case. |
| recorded_on | The clock time of this try. A calendar date alone is not enough. |

### Example — two causes on one spike

One spike. The engineer does not know both causes at the start. This write is a spike try, not import data.

| spike_id | station_id | rack_id | fixture_id | nest_number | product_code | failed_test_item | root_cause | cause_mark | check | false_alarm | recorded_on |
|---|---|---|---|---|---|---|---|---|---|---|---|
| id of today's spike | id on the spike | id on the spike | id on the spike | number on the spike | code on the spike | switch-open | pin head rusting | confirm | Replace the pin | still present | clock time of the try |
| id of today's spike | id on the spike | id on the spike | id on the spike | number on the spike | code on the spike | switch-open | relay life | confirm | Replace the relay board | stopped | clock time of the try |

The first row confirms `pin head rusting`. The false alarm is still present. The case stays open. The second row confirms `relay life`. The false alarm stops. That row closes the case. The next spike cites both confirmed causes. A `deny` on `cause_mark` means that cause was absent. The next spike does not cite a denied cause.

## Lab Jun/Jul (V5/V6)

**1 spike per station.** V5 icing today is 1 day-spike for three Colds — V9 **splits** each icing day into **3** spikes (COLD-1/2/3) and moves fails by `station_id`. V9 **backfills** Jun/Jul history to `status = solved`, then tightens the column (`NOT NULL` + `DEFAULT 'open'`). **Option A** link: COLD-1 ← **two** `solved_case` rows, both `EOL-COLD-1-FIX` (replace + clean; same fixture as fails); COLD-2/3 ← one row each. Link icing cites by **`fixture_id` + `fixed_at`**, not rack alone. **Ban** fake `…FIX-A` / `…FIX-B`. Rusting stays 1 spike/event. Details: [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md) · [notes/13](../../../notes/13-temporary-note-open-spikes-new-dates-icing-rusting.md).

## Out of scope

- The rule table.
- The maintenance log.
- Part life.
- A DUT serial column on this row.
- Equipment names on this row.
- A housing or pin-family id.
- SQL types and the migration body (V9 owns `spike.status` + `solved_case.spike_id`).
- Inventing paper-import `spike_id` values.
