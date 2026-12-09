# Probe / pin icing mock — pack design

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md)  
**Plant physics / rank story:** [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md) · categories [`102`](../../../../project-vector/notes/casepath/102-seed-table-structure-and-categories.md)  
**Naming on eng seeds:** [03-07](03-07-eng-packet-bound-seed-naming.md)  
**MES column SoT:** [`a-mes-docs/.../32-…`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)  
**CASE humidity consumer:** [03-02](03-02-line-humidity-log-design.md) · **solved_case / status:** [03-01](03-01-solved-case-table-design.md)  
**Open re-date / V9 split:** [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md)

**Status:** Draft. This file is the **icing mock pack recipe**. It is not a migration. It does not freeze SQL types. Proto ids in examples are **lab story** — eng stored values follow [03-07](03-07-eng-packet-bound-seed-naming.md).

This pack inserts history for **probe / pin icing**: heavy Work Center RH lined up with switch fails on Cold EOL Testers, plus closed `solved_case` cites. It inserts **more** icing events than the rusting pack ([03-04](03-04-mock-probe-pin-rusting-design.md)).

**When-rule (locked):** icing FAILs follow the **humidity condition**, not `fixed_at`. Heavy RH → burst; RH recovering → recovery FAILs; RH normal → quiet. `fixed_at` is only the cite sign clock. Do **not** apply rusting’s “no same fail after fix” rule here ([03-04](03-04-mock-probe-pin-rusting-design.md) · [101](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)).

---

## Eng reverse-check vs proto (2026-12-08)

Compared to `case` branch `feature/03-prototype-solved-case`: **V5** + dirty-check-icing-v5 · V9 rewrites status / spike split / fixture ids (see 03-06).

### Matches (keep — ideas survived contact with code)

| Design idea | Proto proof |
|---|---|
| Four June event days: 2026-06-01 / 06-11 / 06-21 / 06-29 | V5 `tmp_icing_event` |
| Same clock + counts on each event day | V5 comment + inserts |
| Three Cold EOL stations · 90 fails / day into CASE | V5 spike description `90 failed…`; dirty-check |
| Fail keys `switch-open` \| `switch-close` only | V5 header + inserts |
| 7 humidity rows / day, 2-hour samples, heavy mid-day | V5 RH clocks 06→18 |
| MES mock holds fails **and** passes; CASE copies **fails only** | `mes_result_mock` + `spike_failed_result` |
| 4 `solved_case` / day: root cause **probe / pin icing**; 2 replace / 2 clean | V5 solved_case insert |
| Passes stay out of `spike_failed_result` | Store contract |
| **Spike cardinality (locked)** | Proto V5 = **1 spike / event day** (90 fails). **Eng freezes V9 / 03-06:** **3 spikes / day** (1 per station). Do not re-freeze the day-spike. Fold alter path per tech-debt 04 when truncating. |
| **Fixture identity (locked)** | V5 `…FIX-A` / `…FIX-B` was a seed lie — **ban**. Eng: Cold-1 uses **one** `fixture_id` for both replace + clean cites (same as fails). |
| **Packet-bound ids (locked)** | No answer-cue substrings in **stored** WO, **station**, **rack**, or **fixture** ids. **Ban list:** [03-07 § Ban list](03-07-eng-packet-bound-seed-naming.md#ban-list-packet-bound-stored-values). **Working map:** [03-07 § Rename map](03-07-eng-packet-bound-seed-naming.md#working-rename-map-from-pack-designs) · [`tech-debt/05`](../tech-debt/05-systematic-lab-equipment-id-rename.md). Proto cue ids stay lab museum. Design prose may still say “icing / Cold EOL Tester.” |
| **`fixed_at` (locked)** | Eng **datetime** per [03-01](03-01-solved-case-table-design.md). **This mock pack:** each icing event uses **same calendar day as the storm** + clock **`16:05:00`**. Live later-day sign is out of this seed. `fixed_at` is the engineer sign clock — **not** the gate for when FAILs may exist. |
| **Fails follow humidity (locked)** | Icing when-rule ([101](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)): **heavy RH → fail burst; RH back toward normal → recovery fails; normal → quiet.** Seed FAIL clocks from the RH timeline (proto V5), **not** from “no FAIL after `fixed_at`.” That quiet-after-fix rule is **rusting** ([03-04](03-04-mock-probe-pin-rusting-design.md)), not icing. Recovery FAILs in **16:00–17:00** (V5 spacing OK) may sit **after** `16:05:00`. |
| **Lab stand-in vs MES (locked)** | Humidity + `mes_result_mock` co-located in case DB for lab. Ownership stays MES ([03-02](03-02-line-humidity-log-design.md) · deferred MES 01). |
| **Open Nov icing (not this file)** | Recipe copy / re-date in [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md). |

### Gaps / clarifications (design was fuzzy or ahead / behind proto)

None open for this pack recipe.

### Does 03-03 cover prototyping ideas?

**Yes for the Jun icing recipe:** RH bands, clock, fail/pass counts, three stations, four `solved_case` actions, insert order.  
**No for open-score days / status backfill / station split mechanics** — [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md).  
**No for cross-station Pack A** — [03-05](03-05-mock-cross-station-cite-cold11-design.md).

---

## System boundary

| Owner | Tables |
|---|---|
| **MES (a-mes) / lab stand-in** | `humidity_sensor`, `line_humidity_log`, manufacturing-result stand-in (`mes_result_mock` in proto) |
| **CASE** | `spike`, `spike_failed_result`, `solved_case` |

CASE **reads** humidity. CASE **copies** failed manufacturing results into `spike_failed_result` and adds `spike_id`. Passes stay in MES / mock only.

---

## What this pack proves

High Work Center humidity lines up with switch fails on Cold EOL — **FAIL clocks track RH**, not the engineer’s `fixed_at`. Past solved cases name **probe / pin icing**. Floor actions: replace a dragged/bent probe, or clean the probe head.

---

## Seed RH bands (mock only)

Not Customer A plant truth until the plant writes them.

| Day type | % RH | How chosen |
|---|---|---|
| Normal | 45–55 | Whole number in band |
| Heavy | Over 75 (76–95) | Whole number in band |

Store `72`, not `0.72`, not `72%`.

---

## Mock window

**Seeded event days (June 2026):** **2026-06-01**, **2026-06-11**, **2026-06-21**, **2026-06-29**. Four events. Same clock and counts on each day.

---

## Scenario (frozen for eng port)

### Stations

**Three** Cold EOL Testers on Work Center `AEL-02`. Other EOL testers stay out of this seed.

**Four** `solved_case` rows per event day on those three stations: same root cause **probe / pin icing**, same shared `fixed_at` for that event’s cites, fixtures as below. **This mock:** `fixed_at` = **event day + `16:05:00`**. FAIL volume follows **humidity**, not that sign clock. Live later-day sign is product rules only, not this seed.

| Count | What the engineer found | Fixed measures |
|---|---|---|
| **2** | Probe dragged out and bent | Replace the fixture probe |
| **2** | Probe head iced / dirty (not bent) | Clean up the probe head |

**Fixture rule:** one physical fixture → one `fixture_id`. Cold-1 holds **two** solved rows on the **same** fixture (replace + clean). **Do not** invent `…FIX-A` / `…FIX-B`.

### Humidity (drives FAIL volume)

| Step | What happens |
|---|---|
| Sample rate | RH every **2 hours** |
| Before first fail | RH moves from normal into **over 75** (heavy) |
| After AC returns | RH moves gradually back to normal |
| Seed rule | Place FAIL / quiet hours from this RH story. **Do not** cut FAILs at `fixed_at`. |

### Fails

Mix of **switch-open** and **switch-close**. Do not use `open-switch` / `close-switch`. Recovery-hour FAILs (16:00–17:00) **may** have `created_at` after `fixed_at` (`16:05:00`) — that matches proto V5 and humidity recovery.

| Phase | Fail rate |
|---|---|
| Leading hour (heavy RH) | **5** fails / station / hour |
| Worst hour | **20** fails / station / hour |
| Recovery hour (RH back toward normal) | **5** fails / station / hour |
| Hour after that (RH normal) | Normal — no icing-driven fail burst |

### Throughput

Each Cold EOL station tests **60 DUT** per hour when running. Keep fail counts; fill the rest with **passed** results in MES mock.

| Where | Fails / station | Passes / station |
|---|---|---|
| Quiet / climb (before burst) | 0 | 60 / hour |
| Leading fail hour | 5 | 55 |
| Worst fail hour | 20 | 40 |
| Recovery fail hour (16:00–17:00) | 5 | 55 |
| Quiet after recovery (17:00–18:00) | 0 | 60 |

### Timeline (one event) — integrated clock

Proto V5 froze these example RH values (not random at seed time):

| Time | Phase | RH example | Manufacturing mock |
|---|---|---|---|
| 06:00 | Quiet | 48 (normal) | Quiet passes start |
| 06:00–10:00 | Quiet + climb | RH at 06:00, 08:00 | **240** passes / station (4×60) |
| 08:00 | Climb | 54 (normal) | (in quiet block) |
| 10:00 | Heavy starts | 82 | Before first fail |
| 10:00–11:00 | Leading | — | **5** fail + **55** pass / station |
| 11:00–12:00 | Worst | — | **20** fail + **40** pass / station |
| 12:00 | Still heavy | 78 | DUT gap |
| 14:00 | Recovery step | 62 | DUT gap |
| 16:00 | Back toward normal | 50 | Recovery fail hour starts (RH recovering) |
| 16:00–17:00 | Recovery fails | — | **5** fail + **55** pass / station (may sit after `fixed_at`) |
| 16:05 | **`fixed_at`** (cite sign) | — | Engineer sign for this mock — **does not cut FAIL seeding** |
| 17:00–18:00 | Quiet (RH normal) | — | **60** pass / station |
| 18:00 | Stable | 49 | — |

**Totals per event:** **7** humidity rows · **90** fails into CASE · **1350** MES passes. Spike store cap 100 — 90 fails fit one spike; eng history uses **3 station spikes** (03-06).

Proto V5 spike `created_at` example: event day **17:05:00**. Proto V5 recovery FAILs (`16:00` + n×720s) land after `16:05` — **keep that RH-driven shape** on eng port.

### Solved case (per event day)

| Rows | Phenomena | Root cause | Fixed measures |
|---|---|---|---|
| 2 | `switch-open` or `switch-close` (mix) | probe / pin icing | Replace the fixture probe |
| 2 | mix | probe / pin icing | Clean up the probe head |

---

## What eng E0 must land (this pack)

| Table | Rows (Jun history) |
|---|---|
| `line_humidity_log` | 4 days × 7 = **28** (+ any V4 sample policy) |
| `mes_result_mock` (lab) | 4 × (90 fail + 1350 pass) |
| `spike` | **12** after station split (3 × 4 days), `status = solved` |
| `spike_failed_result` | 4 × 90 = **360**, bound by station |
| `solved_case` | 4 × 4 = **16**, linked by fixture + `fixed_at` (03-06) |

Packet-bound WO / station / rack / fixture strings: **scrub** per [03-07](03-07-eng-packet-bound-seed-naming.md).

Exact neutral replacement strings: freeze in the E0 PR (or extend 03-07 when Jonathan picks them).

---

## Insert order

| Order | System | What |
|---|---|---|
| 1 | Lab / MES | `humidity_sensor` (reuse `AEL-02` if present) |
| 2 | Lab / MES | `line_humidity_log` |
| 3 | Lab / MES | manufacturing-result mock (fails + passes) |
| 4 | CASE | `spike` + `spike_failed_result` (fails only; station-split shape) |
| 5 | CASE | `solved_case` (4 / day; link when status model present) |

---

## Frequency vs rusting

More icing solved cases and more heavy-RH fail clusters than [03-04](03-04-mock-probe-pin-rusting-design.md). Frequency = how many rows you insert. Do not seed a rate column.

---

## Example mocked rows (one event day)

Story day **2026-06-01**. Ids below use the **eng-neutral shape** from [03-07](03-07-eng-packet-bound-seed-naming.md) (not proto `WO-ICING-*` / `EOL-COLD-*`). Exact strings freeze in the E0 PR. Counts for the full Jun pack stay in [What eng E0 must land](#what-eng-e0-must-land-this-pack).

### `humidity_sensor` (lab / MES stand-in)

| id | work_center_id | model |
|---|---|---|
| 1 | AEL-02 | RH-100 |

### `line_humidity_log` (7 / day — show all clocks)

| humidity_sensor_id | humidity | recorded_on |
|---|---|---|
| 1 | 48 | 2026-06-01 06:00:00.000 |
| 1 | 54 | 2026-06-01 08:00:00.000 |
| 1 | 82 | 2026-06-01 10:00:00.000 |
| 1 | 78 | 2026-06-01 12:00:00.000 |
| 1 | 62 | 2026-06-01 14:00:00.000 |
| 1 | 50 | 2026-06-01 16:00:00.000 |
| 1 | 49 | 2026-06-01 18:00:00.000 |

### `mes_result_mock` (lab) — leading FAIL, recovery FAIL (after `fixed_at`), pass

| Field | Leading FAIL (heavy RH) | Recovery FAIL (RH recovering) | Pass |
|---|---|---|---|
| serial_number | SN-BCM-0601-001 | SN-BCM-0601-050 | SN-BCM-0601-002 |
| product_type | BCM | BCM | BCM |
| mo_id | WO-BCM-20260601 | WO-BCM-20260601 | WO-BCM-20260601 |
| station_id | BCM-EOL-1 | BCM-EOL-1 | BCM-EOL-1 |
| rack_id | BCM-EOL-RACK-1 | BCM-EOL-RACK-1 | BCM-EOL-RACK-1 |
| fixture_id | BCM-EOL-FIX-1 | BCM-EOL-FIX-1 | BCM-EOL-FIX-1 |
| nest_number | 1 | 1 | 1 |
| overall_result | FAIL | FAIL | PASS |
| failed_test_items | `["switch-open"]` | `["switch-close"]` | null |
| created_at | 2026-06-01 10:05:00.000 | 2026-06-01 16:12:00.000 | 2026-06-01 10:06:00.000 |

Recovery FAIL at **16:12** is **after** cite `fixed_at` **16:05** — intentional (humidity when-rule). Do not delete it to “clean” the timeline.

### `spike` (eng: 1 per station per event day)

| product_name | product_code | working_orders | description | status | created_at |
|---|---|---|---|---|---|
| BCM | GM-BCM-01 | `["WO-BCM-20260601"]` | 30 failed EOL test results: switch-open, switch-close | solved | 2026-06-01 17:05:00.000 |

V5 proto used **1** day-spike / 90 fails. Eng history: **3** station spikes / day (description count = that station’s fails).

### `spike_failed_result` — one fail bound to that station spike

Same manufacturing fields as the fail `mes_result_mock` row, plus `spike_id` pointing at the `BCM-EOL-1` spike for 2026-06-01. Passes stay out.

| spike_id | station_id | fixture_id | failed_test_items | created_at |
|---|---|---|---|---|
| *(that spike’s id)* | BCM-EOL-1 | BCM-EOL-FIX-1 | `["switch-open"]` | 2026-06-01 10:05:00.000 |

### `solved_case` — four cites that day (same `fixed_at`)

| rack_id | fixture_id | nest_number | product_code | phenomena | root_cause | fixed_measures | fixed_at | spike_id |
|---|---|---|---|---|---|---|---|---|
| BCM-EOL-RACK-1 | BCM-EOL-FIX-1 | 1 | GM-BCM-01 | switch-open | probe / pin icing | Replace the fixture probe | 2026-06-01 16:05:00.000 | *(BCM-EOL-1 spike)* |
| BCM-EOL-RACK-1 | BCM-EOL-FIX-1 | 1 | GM-BCM-01 | switch-close | probe / pin icing | Clean up the probe head | 2026-06-01 16:05:00.000 | *(BCM-EOL-1 spike)* |
| BCM-EOL-RACK-2 | BCM-EOL-FIX-2 | 1 | GM-BCM-01 | switch-close | probe / pin icing | Replace the fixture probe | 2026-06-01 16:05:00.000 | *(BCM-EOL-2 spike)* |
| BCM-EOL-RACK-3 | BCM-EOL-FIX-3 | 1 | GM-BCM-01 | switch-open | probe / pin icing | Clean up the probe head | 2026-06-01 16:05:00.000 | *(BCM-EOL-3 spike)* |

Cold-1: **two** cites, **one** fixture (no `…FIX-A` / `…FIX-B`). Link by **`fixture_id` + `fixed_at`** (03-06).

---

## Out of scope

- Rusting pack ([03-04](03-04-mock-probe-pin-rusting-design.md))
- Pack A cross-station ([03-05](03-05-mock-cross-station-cite-cold11-design.md))
- Nov open re-date / status migrate mechanics ([03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md))
- Dwell / door-open as stored facts
- Chamber temperature as main cause
- Icing/rust column on humidity log
- Filling 12:00–16:00 with DUT rows
- Copying passes into `spike_failed_result`
- Gating icing FAILs on `fixed_at` (that is rusting’s after-fix quiet — [03-04](03-04-mock-probe-pin-rusting-design.md))
- CASE as plant humidity SoT ([03-02](03-02-line-humidity-log-design.md) · MES deferred 01)
- `spike_id` on MES manufacturing-result
- Live rate or score columns
- SQL types / migration body
- Answer-cue ids on `develop` ([03-07](03-07-eng-packet-bound-seed-naming.md))
