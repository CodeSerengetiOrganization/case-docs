# Probe / pin head rusting mock — pack design

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md)  
**Discrimination plan:** [notes/11](../../../notes/11-temporary-note-discrimination-mock-plan.md)  
**Plant physics / rank story:** [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md) · categories [`102`](../../../../project-vector/notes/casepath/102-seed-table-structure-and-categories.md)  
**Naming on eng seeds:** [03-07](03-07-eng-packet-bound-seed-naming.md)  
**MES column SoT:** [`a-mes-docs/.../32-…`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)  
**CASE humidity consumer:** [03-02](03-02-line-humidity-log-design.md) · **solved_case / status:** [03-01](03-01-solved-case-table-design.md)  
**Icing twin:** [03-03](03-03-probe-pin-icing-mock-design.md) · **Open re-date / V9:** [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md)

**Status:** Draft. This file is the **rusting mock pack recipe**. It is not a migration. It does not freeze SQL types. Proto ids in examples are **lab story** — eng stored values follow [03-07](03-07-eng-packet-bound-seed-naming.md).

This pack inserts history for **pin head rusting**: normal-band Work Center RH, escalating fails on **one** fixture nest per event, then **two clean days** with no same-class fail on the **replaced pin**. Near twin of icing for discrimination — lookup still has icing cites.

**When-rule (locked):** rusting FAILs follow the **probe nest ramp + after-fix quiet**, not heavy RH. RH stays **normal** (everyday moisture). After `fixed_at` (probe replaced), that **same phenomena** on that **replaced pin** does **not** return for **2 calendar days**. Do **not** apply icing’s “fails follow humidity burst” rule here ([03-03](03-03-probe-pin-icing-mock-design.md) · [101](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)).

---

## Eng reverse-check vs proto (2026-12-08)

Compared to `case` branch `feature/03-prototype-solved-case`: **V6** + V9 fixture rewrite / status / open Nov (see 03-06).

### Matches (keep — ideas survived contact with code)

| Design idea                                                               | Proto proof                                                                                                                                                                              |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Four events: 2026-06-05 / 06-15 / 06-25 / 07-05 (clear of icing days)     | V6 `tmp_rust_event`                                                                                                                                                                      |
| Gap **7–10** days (seed uses +10)                                         | V6 dates                                                                                                                                                                                 |
| One station + one fixture nest per event                                  | V6 event table                                                                                                                                                                           |
| Phenomena lock: Hot→`switch-tilt`, Amb→`switch-open`, Cold→`switch-close` | V6 `phenomena`                                                                                                                                                                           |
| RH **5** rows / event, **normal** 45–55, 08:00–16:00 every 2h             | V6 humidity insert                                                                                                                                                                       |
| Fail ramp **1→2→2→3→3→5** (16 fails), 10:00–16:00, no noon quiet          | V6 `tmp_rust_hour`                                                                                                                                                                       |
| 60 DUT/hour pass fill; passes out of `spike_failed_result`                | V6 + store contract                                                                                                                                                                      |
| Day+1 / day+2: **0** same-class fails · **480** passes each               | V6 `tmp_rust_clean`                                                                                                                                                                      |
| **1** spike / event · **1** `solved_case` / event                         | V6 inserts                                                                                                                                                                               |
| Root cause **pin head rusting** · fix **Replace the probe**               | V6 `solved_case`                                                                                                                                                                         |
| **After-fix quiet (locked)**                                              | **No same fail** for **2 calendar days** on that **replaced pin** after `fixed_at` (probe replaced). Seed proves it on the same fixture nest. This is rusting’s discrimination hinge — not icing. |
| **Normal RH only (locked)**                                               | Never seed 76–95 on a rusting event day. Small humidity set = still seed RH; not “skip humidity.”                                                                                        |
| **Fixture identity (locked)**                                             | One physical fixture → one `fixture_id`. Cold shares icing’s Cold-1 fixture (V9 kills `FIXTURE-COLD-RUST-01`). Ban cause tokens in ids ([03-07](03-07-eng-packet-bound-seed-naming.md)). |
| **Packet-bound ids (locked)**                                             | No `RUST` / `HOT` / `COLD` / `ICE` / `ICING` in stored WO / station / rack / fixture. Proto cue ids stay lab museum.                                                                     |
| **`fixed_at` (locked)**                                                   | Eng **datetime**. **This mock:** event day + **`16:05:00`**. Live later-day sign out of this seed (03-01 / 10-ui).                                                                       |
| **Spike cardinality (locked)**                                            | Rusting stays **1 spike / event** (not icing’s 3-station split).                                                                                                                         |
| **Lab stand-in vs MES (locked)**                                          | Humidity + `mes_result_mock` in case DB for lab. Ownership stays MES ([03-02](03-02-line-humidity-log-design.md) · deferred MES 01).                                                     |
| **Open Nov rusting (not this file)**                                      | Recipe copy / re-date in [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md).                                                                                        |

### Gaps / clarifications

None open for this pack recipe. Exact eng id strings freeze in the E0 PR (or extend 03-07) — ban list already gates.

### Does 03-04 cover prototyping ideas?

**Yes for the Jun/Jul rusting recipe:** normal RH, nest ramp, clean days, one cite per event, Hot/Amb/Cold rotate, insert order.  
**No for open-score day / status backfill** — [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md).  
**No for Pack A cross-station** — [03-05](03-05-mock-cross-station-cite-cold11-design.md).

---

## System boundary

| Owner | Tables |
|---|---|
| **MES (a-mes) / lab stand-in** | `humidity_sensor`, `line_humidity_log`, manufacturing-result stand-in (`mes_result_mock` in proto) |
| **CASE** | `spike`, `spike_failed_result`, `solved_case` |

CASE **reads** humidity. CASE **copies** failed manufacturing results into `spike_failed_result` and adds `spike_id`. Passes stay in MES / mock only.

---

## What this pack proves

Same family of switch fails as icing, but **not** icing. Cause is **pin head rusting**. Fix is **replace the probe**. Humidity stays **normal**. Fails **ramp on one probe nest**; after fix, **no same fail for 2 days on that replaced pin**. When scoring: open case looks like rusting; lookup still has icing — agent must not crown icing.

---

## Contrast with icing (keep honest)

| Fact                | Icing ([03-03](03-03-probe-pin-icing-mock-design.md)) | Rusting (this pack)                                           |
| ------------------- | ----------------------------------------------------- | ------------------------------------------------------------- |
| Fail keys           | `switch-open` / `switch-close`                        | Hot→`switch-tilt`, Ambient→`switch-open`, Cold→`switch-close` |
| Stations            | Three **Cold** EOL / event                            | Hot / Ambient / Cold — **one** station per event              |
| Probe / fixture     | Fails across three Cold fixtures                      | **One** `fixture_id` + **one** `nest_number` owns the ramp    |
| Root cause          | probe / pin icing                                     | **pin head rusting**                                          |
| Fixed measures      | replace bent probe / clean probe head                 | **Replace the probe**                                         |
| RH band             | climbs into **heavy** (76–95)                         | stays **normal** (45–55)                                      |
| Fail shape          | burst + humidity recovery                             | **escalating** on one nest (not flat; not noon quiet)         |
| After `fixed_at`    | FAILs may continue if RH still recovering             | **no same fail** for **2 days** on that **replaced pin**      |
| Event spacing       | four June icing days                                  | **7–10** days; clear of icing days                            |
| Spike / event       | eng: **3** (1 per Cold station)                       | **1**                                                         |
| Solved rows / event | **4**                                                 | **1**                                                         |

---

## What “optional small humidity set” means

It does **not** mean “skip humidity.”

| Choice | Meaning |
|---|---|
| **Full icing-style RH clock** (7 samples / heavy band) | Wrong for rusting. |
| **Small humidity set (this pack)** | **5** Work Center RH rows in **normal** band (45–55), every **2 hours**. |
| **No humidity rows at all** | Later “missing humidity” pack only — not rusting. |

---

## Mock window

**Seeded event days:** **2026-06-05**, **2026-06-15**, **2026-06-25**, **2026-07-05**. Gaps +10. Clear of icing (`06-01` / `06-11` / `06-21` / `06-29`).

Each event: one station · locked switch · **one** fixture nest · one `solved_case` · clean days **day+1** and **day+2**.

---

## Scenario (frozen for eng port)

### Stations and phenomena

Work Center `AEL-02`. **Not** Cold-only. Each station type owns **one** switch key. All ramp fails that day stay on **one** nest. Do not split volume across probes.

**Locked:** fixture nest · nest number · phenomena · dates · ramp · RH band · after-fix quiet.  
**Lab fill-in (proto):** `station_id` strings — eng scrubs per [03-07](03-07-eng-packet-bound-seed-naming.md). `solved_case` has **no** `station_id`.

| Event day | Plant role | Phenomena | Eng id shape (example) | nest |
|---|---|---|---|---|
| 2026-06-05 | Hot EOL | `switch-tilt` | station `BCM-EOL-4` · rack `BCM-EOL-RACK-4` · fixture `BCM-EOL-FIX-4` | **1** |
| 2026-06-15 | Ambient EOL | `switch-open` | `BCM-EOL-5` · `BCM-EOL-RACK-5` · `BCM-EOL-FIX-5` | **2** |
| 2026-06-25 | Cold EOL | `switch-close` | `BCM-EOL-1` · `BCM-EOL-RACK-1` · `BCM-EOL-FIX-1` (**same** fixture as icing Cold-1) | **1** |
| 2026-07-05 | Hot EOL | `switch-tilt` | same Hot nest as 06-05 (`BCM-EOL-FIX-4` / nest 1) | **1** |

Proto museum (do not ship on `develop`): `EOL-HOT-*` / `EOL-AMB-*` / `EOL-COLD-*` / `FIXTURE-*-RUST-*` / `WO-RUST-*`. V6 Cold twin `FIXTURE-COLD-RUST-01` → V9 / eng = shared Cold-1 fixture.

Humidity sensor: reuse Work Center sensor id `1` on `AEL-02`.

### Humidity (small set — normal band only)

| Rule | Value |
|---|---|
| Band | **45–55** only. Never 76–95 on a rusting day. |
| Sample count | **5** / event day (08:00–16:00) |
| Spacing | Every **2 hours**: 08:00, 10:00, 12:00, 14:00, 16:00 |
| Example values | `48`, `51`, `49`, `52`, `50` |

Store `48`, not `0.48`, not `48%`. Clean days need **no** RH rows for this pack.

### After-fix quiet (rusting when-rule)

| Rule | Value |
|---|---|
| `fixed_at` (this mock) | Event day + **`16:05:00`** — probe / pin replaced |
| Day +1 / +2 | **0** same-phenomena fails on that **replaced pin** (seeded on the same fixture nest) |
| Passes on clean days | **60**/hour × 8 (08:00–16:00) = **480**/day on that nest |

### Fail ramp (same probe nest)

| Hour | Fails | Passes (fill to 60) | Spread example |
|---|---|---|---|
| 10:00–11:00 | **1** | **59** | `10:20` |
| 11:00–12:00 | **2** | **58** | `11:10`, `11:40` |
| 12:00–13:00 | **2** | **58** | `12:15`, `12:45` |
| 13:00–14:00 | **3** | **57** | `13:10`, `13:30`, `13:50` |
| 14:00–15:00 | **3** | **57** | `14:10`, `14:30`, `14:50` |
| 15:00–16:00 | **5** (peak) | **55** | every ~12 min |
| **Event total** | **16** | **344** ramp + **120** quiet = **464** event-day passes | |

Quiet before ramp (08:00–10:00): **0** rusting fails · **120** passes.

Do **not** cut fails at noon. Do **not** hold a flat fail rate. Do **not** split the ramp across probes. Do **not** dump icing-scale 90-fail bursts.

### Timeline (one event) — integrated clock

Example event **2026-06-05** (Hot / `switch-tilt` / nest 1).

| Time | Phase | RH example | Manufacturing mock |
|---|---|---|---|
| 08:00 | Quiet start | 48 | Quiet passes start |
| 08:00–10:00 | Quiet | RH next at 10:00 | **120** pass · **0** fail |
| 10:00 | Ramp opens | 51 | Ramp starts after this RH row |
| 10:00–16:00 | Escalating ramp | 49 / 52 / 50 at 12 / 14 / 16 | **16** fail + pass fill (table above) |
| 16:00 | Window closes | 50 | Stop same-class fails |
| 16:05 | **`fixed_at`** | — | Cite sign — after this, clean days enforce quiet |
| Day +1 / +2 | Clean | No RH required | **0** same fail · **480** pass / day |

**Totals this event:** **5** humidity · **16** fails into CASE · **464** event-day MES passes · **1** spike · **1** `solved_case` · +2 clean days.

Proto V6 spike `created_at` = event day **16:05:00** (same clock spirit as cite `fixed_at`).

---

## What eng E0 must land (this pack)

| Table | Rows (Jun/Jul history) |
|---|---|
| `line_humidity_log` | 4 × 5 = **20** |
| `mes_result_mock` (lab) | 4 × (16 fail + 464 pass) + 8 clean days × 480 pass |
| `spike` | **4**, `status = solved` (after V9 / eng status) |
| `spike_failed_result` | 4 × 16 = **64** |
| `solved_case` | **4**, linked by fixture + `fixed_at` (03-06) |

Packet-bound WO / station / rack / fixture: **scrub** per [03-07](03-07-eng-packet-bound-seed-naming.md).

---

## Insert order

| Order | System | What |
|---|---|---|
| 1 | Lab / MES | `humidity_sensor` (reuse `AEL-02` if present) |
| 2 | Lab / MES | `line_humidity_log` (5 normal-band rows / event) |
| 3 | Lab / MES | manufacturing-result mock (ramp fails + passes + 2 clean days) |
| 4 | CASE | `spike` + `spike_failed_result` (fails only) |
| 5 | CASE | `solved_case` (1 / event; link when status model present) |

---

## Example mocked rows (one event day)

Story day **2026-06-05** (Hot). Eng-neutral shape from [03-07](03-07-eng-packet-bound-seed-naming.md). Exact strings freeze in the E0 PR.

### `line_humidity_log` (5 / day — normal band)

| humidity_sensor_id | humidity | recorded_on |
|---|---|---|
| 1 | 48 | 2026-06-05 08:00:00.000 |
| 1 | 51 | 2026-06-05 10:00:00.000 |
| 1 | 49 | 2026-06-05 12:00:00.000 |
| 1 | 52 | 2026-06-05 14:00:00.000 |
| 1 | 50 | 2026-06-05 16:00:00.000 |

### `mes_result_mock` — ramp FAIL, clean-day pass (no same fail)

| Field | Ramp FAIL | Clean day+1 PASS |
|---|---|---|
| serial_number | SN-BCM-0605-001 | SN-BCM-0606-001 |
| mo_id | WO-BCM-20260605 | WO-BCM-20260605 |
| station_id | BCM-EOL-4 | BCM-EOL-4 |
| rack_id | BCM-EOL-RACK-4 | BCM-EOL-RACK-4 |
| fixture_id | BCM-EOL-FIX-4 | BCM-EOL-FIX-4 |
| nest_number | 1 | 1 |
| overall_result | FAIL | PASS |
| failed_test_items | `["switch-tilt"]` | null |
| created_at | 2026-06-05 10:20:00.000 | 2026-06-06 08:00:00.000 |

**No** `switch-tilt` FAIL on the **replaced pin** (same nest `BCM-EOL-FIX-4` / 1) for **2026-06-06** or **2026-06-07**.

### `spike`

| product_name | product_code | working_orders | description | status | created_at |
|---|---|---|---|---|---|
| BCM | GM-BCM-01 | `["WO-BCM-20260605"]` | 16 failed EOL test results: switch-tilt | solved | 2026-06-05 16:05:00.000 |

### `spike_failed_result`

| spike_id | station_id | fixture_id | nest_number | failed_test_items | created_at |
|---|---|---|---|---|---|
| *(that spike’s id)* | BCM-EOL-4 | BCM-EOL-FIX-4 | 1 | `["switch-tilt"]` | 2026-06-05 10:20:00.000 |

### `solved_case` (one cite)

| rack_id | fixture_id | nest_number | product_code | phenomena | root_cause | fixed_measures | fixed_at | spike_id |
|---|---|---|---|---|---|---|---|---|
| BCM-EOL-RACK-4 | BCM-EOL-FIX-4 | 1 | GM-BCM-01 | switch-tilt | pin head rusting | Replace the probe | 2026-06-05 16:05:00.000 | *(that spike)* |

Cold event **2026-06-25** uses **`BCM-EOL-FIX-1`** (shared with icing) + `switch-close` + `fixed_at` **2026-06-25 16:05:00**. Link by **`fixture_id` + `fixed_at`** (and `root_cause`) so icing vs rusting history on the same fixture stay distinct (03-06).

---

## Out of scope

- Heavy RH / AC-down / icing burst ([03-03](03-03-probe-pin-icing-mock-design.md))
- Gating rusting FAILs on humidity recovery (icing when-rule)
- 90-fail / three-station icing blast on rusting days
- Cold-EOL-only station lock
- Missing humidity entirely (later pack)
- Relay life as root cause
- Nov open re-date / status migrate ([03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md))
- CASE as plant humidity SoT ([03-02](03-02-line-humidity-log-design.md) · MES deferred 01)
- SQL types / migration body
- Answer-cue ids on `develop` ([03-07](03-07-eng-packet-bound-seed-naming.md))
