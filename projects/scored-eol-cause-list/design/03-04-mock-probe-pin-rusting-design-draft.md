# Probe / pin head rusting mock design draft

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md)

**Status:** Draft. This file is not a migration. It does not freeze SQL types.

This draft is the **mock pack** for **pin head rusting** (near twin of icing). Discrimination plan: [notes/11-temporary-note-discrimination-mock-plan.md](../../../notes/11-temporary-note-discrimination-mock-plan.md). Icing twin: [03-03-probe-pin-icing-mock-design-draft.md](03-03-probe-pin-icing-mock-design-draft.md). Solved-case columns: [03-01-solved-case-table-design-draft.md](03-01-solved-case-table-design-draft.md).

**MES table SoT:** [`a-mes-docs/.../32-…-sot.md`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md).  
Humidity consumer: [03-02-line-humidity-log-design-draft.md](03-02-line-humidity-log-design-draft.md).

Fail / phenomena keys: **`switch-open`** / **`switch-close`** / **`switch-tilt`** 

---

## What “optional small humidity set” means

It does **not** mean “skip humidity.”

| Choice | Meaning |
|---|---|
| **Full icing-style RH clock** (7 samples / 2 hours / heavy band) | Wrong for rusting. That is the icing story. |
| **Small humidity set (this pack)** | A **few** Work Center RH rows in the **normal** band (45–55), every **2 hours**, so the packet still has humidity facts — everyday moisture, not AC-down heavy RH. |
| **No humidity rows at all** | Allowed only for the later “missing humidity” pack — not for rusting. |

So: rusting still gets humidity rows. Just **fewer**, **normal band**, enough to show “humidity was there and not crazy.”

---

## What this pack proves

Same family of switch fails as icing, but **not** icing. Cause is **pin head rusting**. Fix is **replace the probe**. Humidity stays in the **normal** band. Fail window **ramps on one probe nest**: the longer that **same** `fixture_id` + `nest_number` runs bad, the **more fails per hour**. Each of the three EOL types owns **one** locked switch. Events land **every 7–10 days** across Hot / Ambient / Cold. After the fix, that **same fail does not return** for **2 calendar days**. Throughput fill matches icing: **60 DUT/hour** on the event station when it is running (fails + passes = 60).

When scoring: open case looks like rusting; lookup still has icing. Agent must not crown icing.

---

## Contrast with icing (keep this table honest)

| Fact                   | Icing (design 03-03)                      | Rusting (this pack)                                                        |
| ---------------------- | ----------------------------------------- | -------------------------------------------------------------------------- |
| Fail keys              | `switch-open` / `switch-close`            | Hot→`switch-tilt`, Ambient→`switch-open`, Cold→`switch-close`              |
| Stations               | Three **Cold** EOL only                   | Hot / Ambient / Cold — **one** station per event (seed labels below)       |
| `station_id`           | `EOL-COLD-1` / `2` / `3`                  | Lab fill-in only — **not** plant-master law; fixture nest is the hard lock |
| Probe / fixture        | fails across fixtures on the three Cold EOL | **One** `fixture_id` + **one** `nest_number` owns the whole ramp         |
| Root cause             | probe / pin icing                         | **pin head rusting**                                                       |
| Fixed measures         | replace bent probe / clean probe head     | **Replace the probe**                                                      |
| RH band                | climbs into **heavy** (76–95)             | stays **normal** (45–55)                                                   |
| Fail volume            | high (90 fails / event day on 3 Cold EOL) | **ramp** on that **same probe nest**: more fails each hour (see clock)     |
| Fail shape             | burst hours then recovery                 | **escalating** on one probe through the window (not flat; not zero at noon) |
| After fix              | icing story ends that day                 | **no same fail** for **2 days** after `fixed_at`                           |
| Event spacing          | four June days (≈10-day gaps in seed)     | **7–10 days** between rusting events                                       |
| How many event stories | 4 June days already seeded                | **4** rusting events (day-count parity; spaced 7–10 days)                  |

---

## Stations and phenomena (seed labels)

Work Center `AEL-02`. **Not** Cold-only. Each station type owns **one** switch key for this pack. Each event uses **one** `fixture_id` + **one** `nest_number`. All ramp fails that day stay on that probe nest. Do not split volume across probes.

**What is locked for the pack:** fixture nest · nest number · phenomena · dates · ramp · RH band.  
**What is lab fill-in only:** `station_id` (and matching rack prefix). Configurable later. Do not treat station strings as plant-master SoT — that misleads. `solved_case` has no `station_id`; rack / fixture / nest carry the equipment story.

### One switch per station (seed)

| Station | `station_id` (seed example) | Locked phenomena |
|---|---|---|
| Hot EOL | `EOL-HOT-1` | `switch-tilt` |
| Ambient EOL | `EOL-AMB-1` | `switch-open` |
| Cold EOL | `EOL-COLD-1` | `switch-close` |

Cold uses **`EOL-COLD-1`** / **`EOL-COLD-1-RACK`** / **`EOL-COLD-1-FIX`** — the **same** physical fixture as icing (harder fight = same tool, different `root_cause` / day). V6 still seeds `FIXTURE-COLD-RUST-01`; **V9 rewrites** that twin → `EOL-COLD-1-FIX`. Systematic `BCM-EOL-*` rename → [tech-debt/05](../tech-debt/05-systematic-lab-equipment-id-rename.md).

Humidity sensor: reuse Work Center sensor id `1` on `AEL-02` (RH is Work Center–level, not station-specific).

### One probe nest per event (locked)

| Event day | Station | Phenomena | `station_id` (seed) | `rack_id` | `fixture_id` | `nest_number` |
|---|---|---|---|---|---|---|
| 2026-06-05 | Hot EOL | `switch-tilt` | `EOL-HOT-1` | `EOL-HOT-1-RACK` | `FIXTURE-HOT-RUST-01` | **1** |
| 2026-06-15 | Ambient EOL | `switch-open` | `EOL-AMB-1` | `EOL-AMB-1-RACK` | `FIXTURE-AMB-RUST-01` | **2** |
| 2026-06-25 | Cold EOL | `switch-close` | `EOL-COLD-1` | `EOL-COLD-1-RACK` | `EOL-COLD-1-FIX` (V6 still has twin `FIXTURE-COLD-RUST-01` → V9 rewrite) | **1** |
| 2026-07-05 | Hot EOL | `switch-tilt` | `EOL-HOT-1` | `EOL-HOT-1-RACK` | `FIXTURE-HOT-RUST-01` | **1** |

Event 4 reuses Hot’s locked switch and the **same** fixture nest (probe was replaced on 06-05; rust returns on that nest later). Within one event day, do not change `fixture_id` or `nest_number`.

---

## Humidity (small set — normal band only)

| Rule           | Value                                                            |
| -------------- | ---------------------------------------------------------------- |
| Band           | **45–55** only. Never enter 76–95 on a rusting day.              |
| Sample count   | **5 rows** per rusting event day (08:00–16:00; not icing’s 7).   |
| Spacing        | **Regular:** every **2 hours** (same as icing; 08:00, 10:00, 12:00, 14:00, 16:00). |
| Example values | `48`, `51`, `49`, `52`, `50` (whole numbers; may jitter inside 45–55 later). |

Store `48`, not `0.48`, not `48%`. Clean days (day+1 / day+2) need **no** humidity rows for this pack (optional thin normal samples later if a join test needs them).

---

## Event spacing (calendar)

| Rule | Value |
|---|---|
| Gap between rusting event days | **7–10 calendar days** (pick once per pair; example 8 or 9). |
| Away from icing | Do **not** land on icing event days (`2026-06-01`, `06-11`, `06-21`, `06-29`). Do **not** put a rusting clean day on an icing day. First three sit in June gaps; fourth is early July (still clear of icing). |
| Recommended chain | **2026-06-05** → **2026-06-15** (+10) → **2026-06-25** (+10) → **2026-07-05** (+10). |

Each event: one station · locked switch · **one** `fixture_id` + **one** `nest_number` · one `solved_case` · two clean days after.

---

## Integrated clock — what to mock (one rusting event)

RH every **2 hours** on the event day (5 rows, 08:00–16:00). Fail window is **one continuous block** **10:00–16:00**: locked phenomena on **one** EOL station, **one** `fixture_id`, **one** `nest_number`. Fail count **climbs each hour on that same probe nest** — the longer that probe stays bad, the denser the fails. Do **not** move the ramp to a second probe or nest. Do **not** go quiet at noon. Do **not** keep a flat rate.

### Throughput and pass fill (same pattern as icing)

The event station tests **60 DUT** per hour when running. Keep the fail counts below. Fill the rest of that hour with **passed** results on the **same** fixture nest. Passes stay in the MES mock only. `spike_failed_result` stores **fails only**.

| Where | Fails (same probe nest) | Passes (fill to 60) |
|---|---|---|
| Quiet before ramp (08:00–10:00) | None | **60**/hour × 2 = **120** |
| Ramp 10:00–11:00 | **1** | **59** |
| Ramp 11:00–12:00 | **2** | **58** |
| Ramp 12:00–13:00 | **2** | **58** |
| Ramp 13:00–14:00 | **3** | **57** |
| Ramp 14:00–15:00 | **3** | **57** |
| Ramp 15:00–16:00 (peak) | **5** | **55** |
| Clean day +1 / +2 (08:00–16:00) | **0** same-class | **60**/hour × 8 = **480**/day |

### Fail ramp (per hour on the **same probe**)

| Hour | Fails (same key) | Passes (fill to 60) | Spread inside the hour (example) |
|---|---|---|---|
| 10:00–11:00 | **1** | **59** | `10:20` |
| 11:00–12:00 | **2** | **58** | `11:10`, `11:40` |
| 12:00–13:00 | **2** | **58** | `12:15`, `12:45` |
| 13:00–14:00 | **3** | **57** | `13:10`, `13:30`, `13:50` |
| 14:00–15:00 | **3** | **57** | `14:10`, `14:30`, `14:50` |
| 15:00–16:00 | **5** (peak) | **55** | every ~12 min |
| **Event total** | **16** | **344** ramp passes + **120** quiet = **464** event-day passes | still far under icing’s 90 fails |

**Example labels below (event 2026-06-05):** Hot EOL seed `EOL-HOT-1` · `EOL-HOT-1-RACK` · `FIXTURE-HOT-RUST-01` · nest **1** · `switch-tilt`. Other events use the probe-nest table above. Within one event, do **not** change `fixture_id` or `nest_number`.

| Time range | Phase | RH mock (`line_humidity_log`) | Manufacturing-result mock (**same fixture + nest**, 60 DUT/hour) |
|---|---|---|---|
| **Event day** | | | |
| 08:00 | Quiet start | 1 row. Band 45–55. Example `48`. | Quiet passes start (see 08:00–10:00). |
| 08:00–10:00 | Quiet | RH next at 10:00. | **60 passed**/hour × 2 = **120**. **No** rusting fails. |
| 10:00 | Fail window opens | 1 row. Band 45–55. Example `51`. | Ramp starts **after** this RH row. Same key through 16:00. |
| 10:00–11:00 | Ramp hour 1 | No new RH until 12:00. | **1** fail + **59** passes. |
| 11:00–12:00 | Ramp hour 2 | No new RH until 12:00. | **2** fails + **58** passes. |
| 12:00 | Ramp continues | 1 row. Band 45–55. Example `49`. | **Not** quiet — fails continue. |
| 12:00–13:00 | Ramp hour 3 | No new RH until 14:00. | **2** fails + **58** passes. |
| 13:00–14:00 | Ramp hour 4 | No new RH until 14:00. | **3** fails + **57** passes. |
| 14:00 | Ramp continues | 1 row. Band 45–55. Example `52`. | Still climbing toward peak. |
| 14:00–15:00 | Ramp hour 5 | No new RH until 16:00. | **3** fails + **57** passes. |
| 15:00–16:00 | Ramp hour 6 (peak) | No new RH until 16:00. | **5** fails + **55** passes. Densest fail hour. |
| 16:00 | Fail window closes | 1 row. Band 45–55. Example `50`. | Stop same-class fails. |
| Engineer fix | `fixed_at` = event calendar day | — | `solved_case`: root cause **pin head rusting**; fixed measures **Replace the probe**. |
| **Day +1** | Clean | No RH required. | **0** same phenomena fails on that probe nest. **60 passed**/hour × 8 (08:00–16:00) = **480**. |
| **Day +2** | Clean | No RH required. | Same as day+1: **0** same fails · **480** passes. |

**Totals this event:** **5** humidity rows · **16** fails on **one** fixture nest (into `spike_failed_result`) · **464** event-day passes in MES · **1** spike · **1** `solved_case` · day+1 / day+2: **0** same-class fails + **480** passes each.

Do **not** cut fails at noon. Do **not** hold a flat fail rate. Do **not** split the ramp across probes. Do **not** dump icing-scale 20-fail/hour bursts on three stations. Spread results across each hour (same as icing).

### Four-event calendar (locked with station / switch / probe)

| Event day | Gap | Station | Phenomena | `fixture_id` | nest | Clean days | Clears icing? |
|---|---|---|---|---|---|---|---|
| 2026-06-05 | — | Hot EOL | `switch-tilt` | `FIXTURE-HOT-RUST-01` | 1 | 06-06, 06-07 | yes (between 06-01 and 06-11) |
| 2026-06-15 | +10 | Ambient EOL | `switch-open` | `FIXTURE-AMB-RUST-01` | 2 | 06-16, 06-17 | yes (between 06-11 and 06-21) |
| 2026-06-25 | +10 | Cold EOL | `switch-close` | `EOL-COLD-1-FIX` (V6 twin `FIXTURE-COLD-RUST-01` → V9) | 1 | 06-26, 06-27 | yes (between 06-21 and 06-29) |
| 2026-07-05 | +10 | Hot EOL | `switch-tilt` | `FIXTURE-HOT-RUST-01` | 1 | 07-06, 07-07 | yes (after last icing 06-29) |

---

## Solved case

| Field | Value |
|---|---|
| phenomena | Locked per station (Hot → `switch-tilt`, Ambient → `switch-open`, Cold → `switch-close`) |
| root_cause | **pin head rusting** |
| fixed_measures | **Replace the probe** |
| product_code | `GM-BCM-01` (or empty if testing import empty) |
| fixed_at | event day |
| rack_id / fixture_id / nest_number | From the probe-nest table (same probe nest that owned the ramp). Cold shares `EOL-COLD-1-RACK` with icing. |
| station_id | Not a `solved_case` column. MES mock rows still carry the seed `station_id` fill-in. |

One `solved_case` row per rusting event. That row names the fixture nest that was replaced.

---

## Spike / CASE copy

Seed SQL (same as icing lab rule D4): 1 spike + copy the few fails. Do not need `POST /apis/spikes`.

---

## Insert order

| Order | System | What |
|---|---|---|
| 1 | MES | `line_humidity_log` — 5 normal-band rows (event day, 08:00–16:00) |
| 2 | MES | `manufacturing_result` / mock — **escalating** fails through **10:00–16:00** (1→2→2→3→3→5) with **60 DUT/hour** pass fill (icing pattern); then **2 clean days** at 60 passed/hour, zero same fails |
| 3 | CASE | `spike` + `spike_failed_result` |
| 4 | CASE | `solved_case` |

---

## Out of scope

- Heavy RH / AC-down story (that is icing).  
- 90-fail bursts / three-station icing blast on rusting days. (60 DUT/hour fill on the **one** event station **is** in scope — same pattern as icing.)  

- Cold-EOL-only station lock.  
- Missing humidity entirely (later pack).  
- Relay life as root cause.  
- More June icing clones.  
- SQL types / Flyway body (lab seed: case-api `V6__seed_probe_pin_rusting_mock.sql`; further changes → new V7+).

---

## Open for Jonathan

1. ~~Dates~~ → **4** events: **2026-06-05 / 06-15 / 06-25 / 07-05** (none on icing days).  
2. ~~Event-day pass fill~~ → **same as icing**: **60 DUT/hour** (fails + passes = 60) on the event station.  
3. ~~Clean-day pass volume~~ → **same as icing quiet**: **60 passed/hour** for 08:00–16:00 on day+1 and day+2; **0** same-class fails.  
4. ~~Station ids~~ → seed **`EOL-HOT-1` / `EOL-AMB-1` / `EOL-COLD-1`** (fill-in; fixture nest locked). Drop `AEL-02-EOL-*`.
