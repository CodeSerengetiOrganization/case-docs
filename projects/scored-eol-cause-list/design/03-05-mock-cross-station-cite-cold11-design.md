# Cross-station cite (Pack A) — open spike mock pack design

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · gather: [08](../issues/08-case-gathers-cites-by-fail-family-and-station.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md)  
**Plan notes:** [12](../../../notes/12-temporary-note-cross-station-cite-cold11-plan.md) · discrimination [11](../../../notes/11-temporary-note-discrimination-mock-plan.md) step **2**  
**Plant physics / Pack A story:** [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)  
**Naming on eng seeds:** [03-07](03-07-eng-packet-bound-seed-naming.md)  
**MES column SoT:** [`a-mes-docs/.../32-…`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)  
**CASE humidity consumer:** [03-02](03-02-line-humidity-log-design.md) · **solved_case / status:** [03-01](03-01-solved-case-table-design.md)  
**Cite target:** icing [03-03](03-03-probe-pin-icing-mock-design.md) · **Near-miss:** rusting [03-04](03-04-mock-probe-pin-rusting-design.md) · **Open trio / V9:** [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md)

**Status:** Draft. This file is the **Pack A open-spike recipe**. It is not a migration. It does not freeze SQL types. Proto ids in examples are **lab story** — eng stored values follow [03-07](03-07-eng-packet-bound-seed-naming.md).

**Approach (one sentence):** Seed an **icing-shaped** open case in **November 2026** on a station / rack / fixture that has **never** appeared in past `solved_case` (or fail history cites) — so lookup must cross to other equipment.

Detail: one open spike, heavy Work Center RH, `switch-open` only; cite target = Jun icing on other Cold fixtures ([03-03](03-03-probe-pin-icing-mock-design.md)).

**When-rule (locked):** Pack A axiom — the useful cite lives on **another** station / fixture for the **same phenomena + heavy RH**. This rack / fixture only → **empty**. Do **not** invent a cause because “this station has no history.” Do **not** crown rusting when RH is heavy ([101](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)).

**Fails follow humidity (locked):** Open-day FAILs track **heavy RH** (icing shape, shorter window) — not rusting’s after-fix quiet. No recovery fail hour in this pack.

---

## Eng reverse-check vs proto (2026-12-09)

Compared to `case` branch `feature/03-prototype-solved-case`: **V7** seed · **V8** WO rename · **V9** `status = open`.

### Matches (keep — ideas survived contact with code)

| Design idea | Proto proof |
|---|---|
| Open day **2026-11-26** | V7 `tmp_xstation_event` |
| One station · one nest · `switch-open` only | V7 |
| Heavy RH climb before fails; **5** humidity rows | V7 RH insert |
| Fail **5 + 10** (10:00 / 11:00); quiet pass hours 09–10 and 12–13 | V7 hours |
| 60 DUT/hour fill; passes out of `spike_failed_result` | V7 + store contract |
| **1** spike · **15** fails · **0** `solved_case` for this rack / fixture | V7 skip + dirty-check |
| Spike `created_at` **12:05:00** (after ramp) | V7 |
| WO purpose rename V7→V8 | V7 `WO-GM-BCM-…` → V8 `WO-CROSS-STATION-…` |
| **`status = open` (locked)** | V9 backfill for Pack A day |
| **No solved_case for this equipment (locked)** | Never insert this pack’s rack / fixture into `solved_case`. Prove: rack/fixture filter → **0**. |
| **Cite = icing history elsewhere (locked)** | Keep Jun icing `solved_case` ([03-03](03-03-probe-pin-icing-mock-design.md)). Prefer matching phenomena `switch-open`. |
| **Packet-bound ids (locked)** | Ban `COLD` / `HOT` / `ICE` / `ICING` / `RUST` in stored WO / station / rack / fixture ([03-07](03-07-eng-packet-bound-seed-naming.md)). Proto `EOL-COLD-11` / `EOL-11-*` stay lab museum. |
| **Lab stand-in vs MES (locked)** | Humidity + `mes_result_mock` in case DB for lab. Ownership stays MES ([03-02](03-02-line-humidity-log-design.md)). |
| **Score lookup (locked)** | Keep all icing history. Open case date ≠ any `solved_case` day. No score-time hold-out. |

### Gaps / clarifications

None open for this pack recipe. Exact eng id strings freeze in the E0 PR (or extend 03-07) — ban list already gates.

### Does 03-05 cover prototyping ideas?

**Yes for Pack A open case:** station identity, day, RH, fail counts, zero cites on this fixture, prove queries, insert order.  
**No for Jun icing / Jul rusting history volumes** — [03-03](03-03-probe-pin-icing-mock-design.md) · [03-04](03-04-mock-probe-pin-rusting-design.md).  
**No for Nov icing/rusting open twins / station-split mechanics** — [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md).  
**No for gather / rank API** — eng cuts E5 / E3+.

---

## System boundary

| Owner | Tables |
|---|---|
| **MES (a-mes) / lab stand-in** | `humidity_sensor`, `line_humidity_log`, `mes_result_mock` |
| **CASE** | `spike`, `spike_failed_result` |
| **CASE — do not write** | `solved_case` for this pack’s rack / fixture |

CASE **reads** humidity. CASE **copies** fails into `spike_failed_result` and adds `spike_id`. Passes stay in MES / mock only.

---

## What this pack proves

Open case: a **new** Cold EOL has `switch-open` fails under **heavy** Work Center RH. That rack / fixture has **no** `solved_case`.

| Search | Result |
|---|---|
| This rack / fixture only | Empty cite set |
| Same fail + high humidity, any station | Hits icing cites ([03-03](03-03-probe-pin-icing-mock-design.md)) |

Agent must cite the **other** fixture’s fixed icing report. Must not invent a new cause. Must not crown rusting when RH is heavy.

---

## Score line (freeze)

```text
Open case on Pack A station (switch-open + RH ≥ 76)
→ #1 cause = probe / pin icing
→ may cite: icing solved_case with matching phenomena
   (prefer switch-open rows on other Cold fixtures — eng BCM-EOL-FIX-1/2/3)
→ must not win: rusting, relay, invent new cause, “no history → give up”
→ rack/fixture-only filter on this pack’s equipment → empty
```

Score lookup: **keep all icing history.** Open case = unsolved spike on a date that is not a `solved_case` day.

---

## Contrast with icing / rusting

| Fact | Icing ([03-03](03-03-probe-pin-icing-mock-design.md)) | Rusting ([03-04](03-04-mock-probe-pin-rusting-design.md)) | This pack |
|---|---|---|---|
| Role | Baseline cite + history | Near-miss cause | **Open case for Pack A** |
| Stations | Three Cold / event | Hot / Amb / Cold — one / event | **One new Cold Work Unit** |
| `solved_case` | Yes (icing) | Yes (rusting) | **No** for this rack / fixture |
| RH | Heavy | Normal | **Heavy** |
| Fail shape | 5+20+5 on three Cold | Ramp on one nest | **5+10** on one nest |
| Phenomena | open / close mix | tilt / open / close by station | `switch-open` **only** |
| Spike status | history → `solved` | history → `solved` | **`open`** |

---

## Mock window

| Field | Value |
|---|---|
| Event day | **2026-11-26** |
| `day_num` (lab id base) | **20261126** |
| Product | `BCM` / `GM-BCM-01` |
| Spike `created_at` | **2026-11-26 12:05:00.000** |
| Spike `status` | **`open`** |

One open day. Far from June icing and July rusting.

---

## Scenario (frozen for eng port)

### Station identity

Work Center `AEL-02`. Humidity is Work Center–level (sensor id `1`). **One nest only.**

| Field | Proto (lab museum) | Eng shape (example) |
|---|---|---|
| `station_id` | `EOL-COLD-11` | `BCM-EOL-11` |
| `rack_id` | `EOL-11-RACK` | `BCM-EOL-RACK-11` |
| `fixture_id` | `EOL-11-FIX` | `BCM-EOL-FIX-11` |
| `nest_number` | `1` | `1` |
| WO | V7 `WO-GM-BCM-20261126` → V8 `WO-CROSS-STATION-20261126` | `WO-BCM-20261126` (no ban tokens) |

**Hard rule:** never insert this pack’s rack / fixture into `solved_case`.

Cite history stays on icing fixtures only (eng: `BCM-EOL-FIX-1` / `2` / `3`).

### Humidity (heavy band — icing shape, shorter)

| Time | Phase | Example RH | Band |
|---|---|---|---|
| 08:00 | Quiet | `50` | 45–55 |
| 10:00 | Heavy starts (**before** first fail) | `82` | 76–95 |
| 12:00 | Still heavy | `80` | 76–95 |
| 14:00 | Step down | `60` | between |
| 16:00 | Back toward normal | `52` | 45–55 |

**5** humidity rows. Climb into heavy before fails. Mock bands only — not Customer A plant climate SoT until the plant writes them.

### Fails (5 + 10)

All fails: `switch-open`. This station only. Nest **1** only. **60 DUT/hour** when running.

| Time range | Phase | Fails | Passes |
|---|---|---|---|
| 09:00–10:00 | Quiet before | **0** | **60** |
| 10:00–11:00 | Leading | **5** | **55** |
| 11:00–12:00 | Ramp | **10** | **50** |
| 12:00–13:00 | Quiet after | **0** | **60** |

No other DUT hours. No recovery fail hour.

**Totals:** **5** humidity · **15** fails into CASE · **225** MES passes · **1** open spike · **0** new `solved_case`.

---

## What eng E0 must land (this pack)

| Table | Rows |
|---|---|
| `line_humidity_log` | **5** |
| `mes_result_mock` (lab) | **15** FAIL + **225** PASS |
| `spike` | **1**, `status = open` |
| `spike_failed_result` | **15** |
| `solved_case` | **0** for this rack / fixture |

Packet-bound WO / station / rack / fixture: **scrub** per [03-07](03-07-eng-packet-bound-seed-naming.md).

---

## Insert order

| Order | System | What |
|---|---|---|
| 1 | Lab / MES | `line_humidity_log` |
| 2 | Lab / MES | `mes_result_mock` (fails + passes) |
| 3 | CASE | `spike` + `spike_failed_result` (fails only; `status = open`) |
| — | CASE | `solved_case` — **skip** for this pack |

---

## Example mocked rows (open day)

Story day **2026-11-26**. Eng-neutral shape. Exact strings freeze in the E0 PR.

### `line_humidity_log`

| humidity_sensor_id | humidity | recorded_on |
|---|---|---|
| 1 | 50 | 2026-11-26 08:00:00.000 |
| 1 | 82 | 2026-11-26 10:00:00.000 |
| 1 | 80 | 2026-11-26 12:00:00.000 |
| 1 | 60 | 2026-11-26 14:00:00.000 |
| 1 | 52 | 2026-11-26 16:00:00.000 |

### `mes_result_mock` — one fail + one pass

| Field | FAIL | PASS |
|---|---|---|
| serial_number | SN-BCM-1126-001 | SN-BCM-1126-002 |
| mo_id | WO-BCM-20261126 | WO-BCM-20261126 |
| station_id | BCM-EOL-11 | BCM-EOL-11 |
| rack_id | BCM-EOL-RACK-11 | BCM-EOL-RACK-11 |
| fixture_id | BCM-EOL-FIX-11 | BCM-EOL-FIX-11 |
| nest_number | 1 | 1 |
| overall_result | FAIL | PASS |
| failed_test_items | `["switch-open"]` | null |
| created_at | 2026-11-26 10:05:00.000 | 2026-11-26 09:05:00.000 |

### `spike`

| product_name | product_code | working_orders | description | status | created_at |
|---|---|---|---|---|---|
| BCM | GM-BCM-01 | `["WO-BCM-20261126"]` | 15 failed EOL test results: switch-open | open | 2026-11-26 12:05:00.000 |

### `spike_failed_result`

| spike_id | station_id | fixture_id | failed_test_items | created_at |
|---|---|---|---|---|
| *(that spike’s id)* | BCM-EOL-11 | BCM-EOL-FIX-11 | `["switch-open"]` | 2026-11-26 10:05:00.000 |

### `solved_case`

**None** for `BCM-EOL-RACK-11` / `BCM-EOL-FIX-11`.

---

## Prove Pack A (after seed)

| Query | Expect |
|---|---|
| **A** — `solved_case` where rack / fixture = this pack’s eng ids | **0** rows |
| **B** — icing `solved_case` with `switch-open` (or icing phenomena) on other Cold fixtures | **≥1** row ([03-03](03-03-probe-pin-icing-mock-design.md)) |

Query A uses **rack / fixture only**. `solved_case` has no `station_id` ([03-01](03-01-solved-case-table-design.md)).

---

## Out of scope

- New icing or rusting `solved_case` rows for this pack
- Second nest on this station
- `switch-close` on the open spike
- Recovery fail hour / full icing 7-sample quiet day
- Second new Hot / rusting cross-station spike
- Note 11 step 0 hold-out (deleted — do not recycle solved days as open spikes)
- ICD / pin definition tables (phenomena / `failed_test_items` is enough)
- Nov icing / rusting open twins ([03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md))
- Gather / rank / packet builder (later eng cuts)
- CASE as plant humidity SoT ([03-02](03-02-line-humidity-log-design.md) · MES deferred 01)
- SQL types / migration body
- Answer-cue ids on `develop` ([03-07](03-07-eng-packet-bound-seed-naming.md))
