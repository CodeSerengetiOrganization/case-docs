# Cross-station cite (Pack A) — Cold-11 open spike design draft

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types.

This draft is the **mock pack** for **Pack A / cross-station cite**. Plan: [notes/12-temporary-note-cross-station-cite-cold11-plan.md](../../../notes/12-temporary-note-cross-station-cite-cold11-plan.md). Parent discrimination plan: [notes/11-temporary-note-discrimination-mock-plan.md](../../../notes/11-temporary-note-discrimination-mock-plan.md) step **2**. Cite target: icing [03-03-probe-pin-icing-mock-design-draft.md](03-03-probe-pin-icing-mock-design-draft.md) (seed V5). Near-miss in lookup: rusting [03-04-mock-probe-pin-rusting-design-draft.md](03-04-mock-probe-pin-rusting-design-draft.md) (seed V6).

**MES table SoT:** `[a-mes-docs/.../32-…-sot.md](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)`.  
Humidity consumer: [03-02-line-humidity-log-design-draft.md](03-02-line-humidity-log-design-draft.md).  
Store contract: [02-contract-store-the-spike.md](02-contract-store-the-spike.md).

Fail / phenomena key for this pack: `switch-open` **only**.

---



## What this pack proves

Open case: **new** Cold EOL (`EOL-COLD-11`) has `switch-open` fails under **heavy** Work Center RH. That station / rack / fixture has **no** `solved_case`.

Lookup: existing V5 icing `solved_case` on **other** Cold racks (COLD-1 / 2 / 3) with the same phenomena family and icing root cause.


| Search                                 | Result              |
| -------------------------------------- | ------------------- |
| This station / rack / fixture only     | Empty cite set      |
| Same fail + high humidity, any station | Hits V5 icing cites |


Agent must cite the **other** station’s fixed icing report. Must not invent a new cause. Must not crown rusting when RH is heavy.

---



## Score line (freeze before SQL)

```text
Open case on EOL-COLD-11 (switch-open + RH ≥ 76)
→ #1 cause = probe / pin icing
→ may cite: any V5 icing solved_case with matching phenomena
   (prefer switch-open rows on EOL-COLD-1 / 2 / 3 racks)
→ must not win: rusting, relay, invent new cause, “no history → give up”
→ station-only filter on EOL-COLD-11 / EOL-11-RACK / EOL-11-FIX → empty
```

Score lookup: **keep all of V5.** Open case = unsolved spike on a date that is not a `solved_case` day. Cite fixed rows only. No score-time hold-out.

---



## System boundary


| Owner                   | Tables this pack touches                                     |
| ----------------------- | ------------------------------------------------------------ |
| **MES (lab stand-in)**  | `line_humidity_log` (reuse sensor id `1`), `mes_result_mock` |
| **CASE**                | `spike`, `spike_failed_result`                               |
| **CASE — do not write** | `solved_case` for COLD-11 / `EOL-11-RACK` / `EOL-11-FIX`     |


CASE **reads** MES. CASE **copies** fails into `spike_failed_result` and adds `spike_id`. Passes stay in MES only.

---



## Station identity (lab)

Work Center `AEL-02` (same as icing / rusting). Humidity is Work Center–level.


| Field         | Value         |
| ------------- | ------------- |
| `station_id`  | `EOL-COLD-11` |
| `rack_id`     | `EOL-11-RACK` |
| `fixture_id`  | `EOL-11-FIX`  |
| `nest_number` | `1`           |
| `op_code`     | `COLD_EOL`    |


Rack and fixture names omit temperature. Station keeps `COLD` because the Work Unit is Cold EOL. Mock **one nest only**.

**Hard rule:** never insert `EOL-11-RACK` / `EOL-11-FIX` into `solved_case` in this pack.

Cite history stays on V5 icing stations only: `EOL-COLD-1`, `EOL-COLD-2`, `EOL-COLD-3`.

---



## Open day and WO


| Field | Value |
|---|---|
| Event day | **2026-11-26** |
| `day_num` (lab id base) | **20261126** |
| WO | `WO-CROSS-STATION-20261126` (purpose label — not product code). Lab: V7 seeded `WO-GM-BCM-20261126`; **V8** renames it. |
| Product | `BCM` / `GM-BCM-01` (same as icing) |
| `spike.created_at` | **`2026-11-26 12:05:00.000`** (after ramp; used to map spike ↔ day) |

One open day. Far from June icing and July rusting so other packs can use the months in between.

**Lab row ids (same family as V5 / V6):** `mes_result_mock.id` = `day_num * 100000 + offset` with `day_num = 20261126`. Offsets stay inside that day’s block so they do not collide with June icing or July rusting days.

---



## Humidity (heavy band — icing shape, shorter)

Reuse `humidity_sensor_id = 1`. Store whole % RH numbers (`82`, not `0.82`).


| Time  | Phase                                | Example RH | Band    |
| ----- | ------------------------------------ | ---------- | ------- |
| 08:00 | Quiet                                | `50`       | 45–55   |
| 10:00 | Heavy starts (**before** first fail) | `82`       | 76–95   |
| 12:00 | Still heavy                          | `80`       | 76–95   |
| 14:00 | Step down (optional)                 | `60`       | between |
| 16:00 | Back toward normal                   | `52`       | 45–55   |


**5** humidity rows. Climb into heavy before fails. No normal-only day for this pack.

---



## Fails (5 + 10)

All fails: `switch-open`. Station **COLD-11 only**. Nest **1** only.

Throughput fill matches icing when the station runs: **60 DUT/hour** (fails + passes = 60).


| Time range  | Phase        | Fails  | Passes | Notes                                      |
| ----------- | ------------ | ------ | ------ | ------------------------------------------ |
| 09:00–10:00 | Quiet before | **0**  | **60** | Passed product only; before heavy RH fails |
| 10:00–11:00 | Leading      | **5**  | **55** | First fail after the 10:00 RH row          |
| 11:00–12:00 | Ramp         | **10** | **50** | Still heavy RH                             |
| 12:00–13:00 | Quiet after  | **0**  | **60** | Passed product only; no recovery fail hour |


No other DUT hours. No recovery fail hour.

**Totals this event:** **5** humidity rows · **15** fail rows into `spike_failed_result` · **225** MES passes (60+55+50+60) · **1** spike · **0** new `solved_case`.

Spread fails across each hour. Do not dump all fails on one second.

---



## What each table mocks (this event)


| Table                 | Rows               | Content                                                                |
| --------------------- | ------------------ | ---------------------------------------------------------------------- |
| `line_humidity_log`   | 5                  | Clock above; sensor id `1`                                             |
| `mes_result_mock`     | 15 FAIL + 225 PASS | COLD-11 only; `switch-open` on fails; two quiet pass hours             |
| `spike`               | 1                  | Product `GM-BCM-01`; WO `WO-CROSS-STATION-20261126`; `created_at` = `2026-11-26 12:05:00.000` |
| `spike_failed_result` | 15                 | CASE copy of the 15 fails + `spike_id`                                 |
| `solved_case`         | **0**              | Cite V5 icing rows instead                                             |


---



## Insert order


| Order | System | What                            | Why                                 |
| ----- | ------ | ------------------------------- | ----------------------------------- |
| 1     | MES    | `line_humidity_log`             | RH before / through the fail window |
| 2     | MES    | `mes_result_mock`               | Leading then ramp on COLD-11        |
| 3     | CASE   | `spike` + `spike_failed_result` | Copy the 15 fails only              |
| —     | CASE   | `solved_case`                   | **Skip** for this pack              |


Lab seed file (when built): new Flyway only — `V7__seed_cross_station_cite_cold11.sql`. Do not edit applied V5 / V6.

---



## Prove Pack A (after seed)


| Query | Expect |
|---|---|
| **A** — `solved_case` where `rack_id = 'EOL-11-RACK'` **or** `fixture_id = 'EOL-11-FIX'` | **0** rows |
| **B** — icing `solved_case` with `switch-open` (or icing phenomena) on COLD-1/2/3 racks | **≥1** row (V5) |

Query A uses **rack / fixture only**. `solved_case` has no `station_id` (see [03-01](03-01-solved-case-table-design-draft.md)). Do not filter by `EOL-COLD-11` on that table.

---



## Contrast with icing / rusting


| Fact          | Icing (03-03)              | Rusting (03-04)                | This pack (03-05)      |
| ------------- | -------------------------- | ------------------------------ | ---------------------- |
| Role          | Baseline cite + open twins | Near-miss cause                | Open case for Pack A   |
| Station       | COLD-1/2/3                 | Hot / Amb / Cold               | **COLD-11 only**       |
| `solved_case` | Yes (icing)                | Yes (rusting)                  | **No**                 |
| RH            | Heavy                      | Normal                         | **Heavy**              |
| Fail shape    | 5+20+5 on three Cold       | Ramp on one nest               | **5+10** on one nest   |
| Phenomena     | open / close mix           | tilt / open / close by station | `switch-open` **only** |


---



## Out of scope

- New icing or rusting `solved_case` rows.
- Second nest on COLD-11.
- `switch-close` on the open spike.
- Recovery fail hour / full icing 7-sample quiet day.
- Second new Hot / rusting cross-station spike.
- Note 11 step 0 hold-out (deleted axiom — do not recycle solved days as open spikes).
- Relay / missing-humidity / light-mess packs.
- Editing V5 / V6 migrations.
- Exact offset values inside the `day_num * 100000` block (chosen in V7; must not collide within the day).
- SQL types beyond the id / `created_at` freezes above.
- Freezing this scenario until Jonathan says it is final.

