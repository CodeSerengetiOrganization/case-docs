# Probe / pin icing mock design draft

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types.

This draft is the **mock pack** for Probe / pin icing. It says which rows to insert and how humidity numbers are chosen. Plant physics and pack rank stay in [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md). Shared tables stay in [`102-seed-table-structure-and-categories.md`](../../../../project-vector/notes/casepath/102-seed-table-structure-and-categories.md). Solved-case columns: [03-01-solved-case-table-design-draft.md](03-01-solved-case-table-design-draft.md). CASE copy of fails (adds `spike_id`): [02-contract-store-the-spike.md](02-contract-store-the-spike.md).

**MES table SoT (do not fork columns here):** [`a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md).

CASE humidity consumer note: [03-02-line-humidity-log-design-draft.md](03-02-line-humidity-log-design-draft.md).  
Build / boundary plan: [notes/10-temporary-note-mes-case-boundary-icing-mock-plan.md](../../../notes/10-temporary-note-mes-case-boundary-icing-mock-plan.md).

## System boundary

| Owner | Tables |
|---|---|
| **MES (a-mes)** | `humidity_sensor`, `line_humidity_log`, `manufacturing_result` — column SoT in a-mes-docs tech note 32 |
| **CASE** | `spike`, `spike_failed_result`, `solved_case` |

CASE **reads** MES. CASE **copies** failed manufacturing results into `spike_failed_result` and adds `spike_id`. Passes stay in MES only.

## What this pack proves

High Work Center humidity lines up with switch fails on Cold EOL. Past solved cases name **probe / pin icing**. Floor actions: replace a dragged/bent probe, or clean the probe head. This pack inserts **more** icing events than the later rusting pack.

## Seed RH(relative humidity) bands (mock only)

These bands are for this mock. They are not Customer A plant truth until the plant writes them.

| Day type | % RH(relative humidity) | How the value is chosen |
|---|---|---|
| Normal | 45–55 | Pick a random whole number from 45 through 55. |
| Heavy | Over 75 (use 76–95) | Pick a random whole number from 76 through 95. |

Store the number as `72`, not `0.72`, not `72%`. The unit is % RH(relative humidity).

## Mock window

Start with **one summer month**. Prefer icing **event days** inside that month. Do not fill every calendar day with noise.

**Seeded event days (June 2026):** **2026-06-01**, **2026-06-11**, **2026-06-21**, **2026-06-29**. Four events. Same clock and counts on each day.

## Scenario draft (may change)

Jonathan’s working story for one icing event. This section is a note. It may change. When it freezes, it replaces older one-row-per-day ideas in this file.

### Stations

**Three** Cold EOL Testers are in this event on the Work Center (example `AEL-02`). DUT rates and fail/pass clock use **only** these three. Other EOL testers stay out of this seed.

**Four** `solved_case` rows land on those three Cold EOL Testers: same root cause **probe / pin icing**, same `fixed_at` day, different `fixture_id` (and station / rack when known). One of the three stations can hold two fixtures.

| Count | What the engineer found | Fixed measures |
|---|---|---|
| **2** | Probe **dragged out and bent** | Replace the fixture probe |
| **2** | Probe head iced / dirty (not bent) | Clean up the probe head |

### Humidity

| Step | What happens |
|---|---|
| Sample rate | Store RH(relative humidity) every **2 hours**. |
| Before first fail | RH moves from the **normal** band into **over 75** (heavy). |
| After AC returns | RH moves **gradually** back into the normal band. |

### Fails

Fails are a mix of **switch-open** and **switch-close** (object-then-state keys). Pick which fail at random on each result.

| Phase | Fail rate |
|---|---|
| Leading hour (heavy RH, before worst) | On **each** Cold EOL station: **5** fails in **one hour**. |
| Worst hour (heavy RH) | On **each** Cold EOL station: **20** fails in **one hour**. |
| From the time RH is back to normal | On each Cold EOL station: **5** fails in **one hour**. |
| One more hour after that | All three Cold EOL stations are **normal** (no icing-driven fail burst). |

### Timeline (one event) — detailed

Clock times below are an **example** summer day on Work Center `AEL-02`. Shift the clock; keep the gaps. Scenario may change.

**Labels:** Cold EOL-1, Cold EOL-2, Cold EOL-3 = three Cold EOL Tester stations.

#### Throughput and pass fill

Each Cold EOL station tests **60 DUT(Device Under Test)** per hour. Keep the fail counts below. Fill the rest of that hour with **passed** results. (Jonathan wrote “faild”; the fill is **passed** so fail counts stay fixed.)

| Where | Fails per station | Passes per station (fill to 60) |
|---|---|---|
| Quiet / climb (before burst) | None | **60** per hour (06:00–10:00 → **240** per station) |
| Leading fail hour | **5** | **55** |
| Worst fail hour | **20** | **40** |
| Recovery fail hour | **5** | **55** |
| Quiet after recovery | None | **60** (17:00–18:00) |

Passes stay in the **MES mock** (manufacturing results). `spike_failed_result` stores **fails only**. The burst is defined by the fail counts CASE copies.

#### Integrated clock — what to mock

RH sample every **2 hours**: one `line_humidity_log` row at that clock. Value is a random whole number in the band. Fails are **switch-open** or **switch-close** at random. Each active hour: **60 DUT** per Cold EOL station. Spread results across the hour (do not dump all at one second).

| Time range | Phase | RH mock (`line_humidity_log`) | Manufacturing-result mock (per Cold EOL = 60 DUT/hour when running) |
|---|---|---|---|
| 06:00 | Quiet | 1 row. Band 45–55. Example `48`. | Start quiet passes (see 06:00–10:00). |
| 06:00–10:00 | Quiet + climb | RH rows at 06:00 and 08:00 only. | **60 passed** / hour × 4 hours = **240** passed per station. No icing fails. Three stations: **720** passes. |
| 08:00 | Climb | 1 row. Band 45–55 (still under 75). Example `54`. | (passes counted in 06:00–10:00) |
| 10:00 | Heavy starts | 1 row. Band over 75 (76–95). Example `82`. **Before** first fail. | None at this second. |
| 10:00–11:00 | Leading fail hour | No new RH until 12:00. | **5** fails + **55** passes per station. First fail after the 10:00 RH row. Totals: **15** fails, **165** passes. |
| 11:00–12:00 | Worst fail hour | No new RH until 12:00. | **20** fails + **40** passes per station. Totals: **60** fails, **120** passes. |
| 12:00 | Still heavy / AC just back | 1 row. Still over 75, or first step down. Example `78`. | No DUT mock this hour (gap). |
| 12:00–16:00 | Between samples | RH at 14:00; none at odd hours. | No DUT mock (gap). |
| 14:00 | AC recovery | 1 row. Step toward normal. Example `62`. | (gap) |
| 16:00 | Back to normal | 1 row. Band 45–55. Example `50`. | None at this second. Recovery fail hour **starts** after this row. |
| 16:00–17:00 | Recovery fail hour | No new RH until 18:00. | **5** fails + **55** passes per station. Totals: **15** fails, **165** passes. |
| 17:00–18:00 | Quiet | No new RH until 18:00. | **60 passed** per station. No icing fails. Three stations: **180** passes. |
| 18:00 | Stable normal | 1 row. Band 45–55. Example `49`. | None new required. |

**Totals this event:** **7** humidity rows · **90** fail rows (15 leading + 60 worst + 15 recovery) into `spike_failed_result` · MES mock passes **720 + 165 + 120 + 165 + 180 = 1350**. Cap per spike store remains 100 — one spike can hold the 90 fails, or split by station when we freeze that choice.

#### What each table mocks (this event)

| Table | Rows | Content |
|---|---|---|
| `humidity_sensor` | 1 | Work Center `AEL-02`, sensor model. Reuse across events. |
| `line_humidity_log` | 7 | One row every 2 hours, 06:00–18:00, bands as in the clock table. |
| MES `ManufacturingResult` | 90 fails + **1350** passes | Full timeline at 60 DUT/hour on active hours. Shape above (no `spike_id`). |
| `spike` | TBD when freeze | One or more spikes that cover the 90 fails (by station or one Work Center report). |
| `spike_failed_result` | 90 | CASE copy of the 90 MES fails + `spike_id`. |
| `solved_case` | **4** | On the three Cold EOL Testers. Same root cause **probe / pin icing**, same `fixed_at` day, different `fixture_id`. **2** rows: replace the fixture probe (dragged and bent). **2** rows: clean up the probe head. |

Humidity stays off `spike` and `spike_failed_result`. The rule joins humidity by Work Center and time.

### Solved case

Import **four** `solved_case` rows on the three Cold EOL Testers **per event day**. Phenomena is **switch-open** or **switch-close** (mix across the four rows). Root cause **probe / pin icing**. Same `fixed_at` day. Different `fixture_id` each.

| Rows | Fixed measures |
|---|---|
| 2 | Replace the fixture probe (dragged out and bent) |
| 2 | Clean up the probe head |

Fail-item / phenomena keys: **`switch-open`** / **`switch-close`**. Do not use `open-switch` / `close-switch`. Do not collapse four fixtures into one row.

## Tables this pack writes

| Table | What the icing pack inserts |
|---|---|
| MES `humidity_sensor` | One sensor on Work Center `AEL-02` (reuse if already seeded). |
| MES `line_humidity_log` | Per event: RH every 2 hours on the detailed timeline. |
| MES `ManufacturingResult` | Per event: 60 DUT/hour per Cold EOL on active hours; fails as counted; rest passed. |
| CASE `spike` + `spike_failed_result` | Per event: copy 90 switch fails only (15 leading + 60 worst + 15 recovery). |
| CASE `solved_case` | 4 closed reports on the three Cold EOL Testers: same icing cause and day; 2 replace (bent), 2 clean probe head. |

## Insert order

| Order | System | What | Why |
|---|---|---|---|
| 1 | MES | `humidity_sensor` | Log rows need the sensor id. |
| 2 | MES | `line_humidity_log` | Write RH before / through the fail timeline. |
| 3 | MES | `ManufacturingResult` | 60 DUT/hour: quiet passes, then leading → worst → recovery. |
| 4 | CASE | `spike` + `spike_failed_result` | Copy the 90 MES fails only; add `spike_id`. |
| 5 | CASE | `solved_case` | 4 rows: icing + 2 replace / 2 clean, one fixture each. |

## Frequency vs rusting

Insert more icing solved cases and more heavy-RH fail clusters than the rusting pack. Frequency is how many rows you insert. Do not seed a rate column.

## Out of scope

- Probe / pin head rusting pack (separate mock; fewer rows; everyday moisture rule).
- Dwell or door-open as stored facts.
- Chamber temperature as the main cause.
- A rust or icing column on the humidity log.
- Filling 12:00–16:00 with DUT rows (gap unless Jonathan adds it).
- Copying passes into `spike_failed_result`.
- Putting MES humidity or manufacturing-result tables into CASE as product SoT (prototype seed may co-locate files; ownership stays MES).
- `spike_id` on the MES manufacturing-result row.
- Live rate or score columns.
- SQL types and the migration script body.
- Freezing this scenario until Jonathan says it is final.
