# Line humidity log — CASE consumer design

Issue (eng): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · pack story: [deprecated-03](../issues/deprecated-03-prepare-the-lookup-data-deprecated.md)  
**MES column SoT:** [`a-mes-docs/.../32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)  
**Packet section order:** [note 16](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md) · eng cut E2 owns the builder

**Status:** Draft. This file is the **CASE consumer** design. It is **not** the MES migration. It does not freeze MES SQL types. A pull request must not invent CASE-owned humidity columns from this draft alone.

MES owns `humidity_sensor` and `line_humidity_log`. CASE **reads** them. Until mes-api exists, eng E0 ports a **lab stand-in** (proto V4 + `lab/messtandin/`) into the case DB so the honesty path can seed and query RH.

---

## Eng reverse-check vs proto (2026-12-08)

Compared to `case` branch `feature/03-prototype-solved-case`: V4 + `lab/messtandin/` + `RankPacketBuilder` humidity section.

### Matches (keep — ideas survived contact with code)

| Design idea | Proto proof |
|---|---|
| Two tables: `humidity_sensor` + `line_humidity_log` | V4 DDL |
| Sensor keyed by Work Center (`work_center_id`), not station / rack | V4 seed `AEL-02` |
| `humidity` = int percent (`38`, not `0.38`, not `38%`) | V4 comment + entity `humidityPercent` |
| `recorded_on` = clock time | V4 `DATETIME(3)` |
| CASE reads; does not invent RH when the window is empty | `formatHumidity` → heading only |
| Packet line shape: `HH:mm RH=<n>` — **no** `(heavy)` tag | `RankPacketBuilder.formatHumidity` |
| Query window from fail times ± margin, half-open `[from, to)` | `failTimeWindow` + repository |
| Lab Work Center example `AEL-02` → sensor id `1` | V4 seed; builder constant `LAB_HUMIDITY_SENSOR_ID = 1` |

### Gaps / clarifications

| Topic | Verdict |
|---|---|
| **Who owns the tables** | MES SoT (tech note 32). Proto co-locates copies in the **case** DB as lab stand-in (D3). Eng E0 keeps that stand-in until mes-api. Do **not** treat case Flyway as the plant MES SoT. Track: MES [deferred/01](../../../../a-mes-docs/requirements/deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md) · CASE [tech-debt/07](../tech-debt/07-replace-lab-humidity-stand-in-with-mes-api.md). |
| **Hard-coded sensor id** | Proto packet builder uses sensor id `1` for lab. Eng may keep that for lab packs; product path must resolve sensor by `work_center_id` (or config) — do not freeze “always id=1” as product truth. |
| **Window margin** | Proto `PACK_MARGIN = 4 hours` around min/max fail `created_at`. Eng keeps that for E2 packet parity unless a later ticket freezes another margin. |
| **Pack day timezone** | Proto uses `America/Toronto` for packet day / clock format. Keep for eng packet parity. |
| **mes_result_mock** | Same lab package reads manufacturing-result stand-in. This file covers **humidity only**. Result mock stays with pack designs / store contract. |
| **Issue link** | Old “03-prepare-the-lookup-data” → eng issue 03 foundation. |

### Does 03-02 cover prototyping ideas?

**Yes for the CASE humidity consumer:** tables CASE reads, value format, empty-window rule, lab stand-in reader, packet line shape.  
**No for pack volumes / clocks** — those stay in [03-03](03-03-probe-pin-icing-mock-design.md) · [03-04](03-04-mock-probe-pin-rusting-design.md) · [03-05](03-05-mock-cross-station-cite-cold11-design.md) · [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md).  
**No for MES product DDL** — tech note 32 / a-mes.

---

## Meanings (locked)

| Word | Meaning |
|---|---|
| **Work Center humidity** | Ambient relative humidity for the Work Center (example `AEL-02`). Not chamber. Not warehouse. Not per station / rack / fixture. |
| **humidity_sensor** | One sensor row: id + `work_center_id` + model. MES (or lab stand-in) assigns id. |
| **line_humidity_log** | One ambient RH reading: sensor id + percent + `recorded_on`. |
| **Lab MES stand-in** | Proto/eng co-located tables + JDBC reader in CASE until mes-api. Not a public `/apis/*` MES product surface. |
| **Humidity window** | Time range derived from the open spike’s fail `created_at` values (min−margin … max+margin), queried as `[fromInclusive, toExclusive)`. |

Pack story (why humidity matters for false-alarm patterns): [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md) · category [`102`](../../../../project-vector/notes/casepath/102-seed-table-structure-and-categories.md).

---

## System boundary

| Owner | Tables / code |
|---|---|
| **MES (a-mes)** — SoT | `humidity_sensor`, `line_humidity_log` (tech note 32) |
| **CASE lab stand-in (E0)** | Same table **names** in case Flyway (V4 shape) + `lab/messtandin/` reader |
| **CASE product** | Does **not** store humidity on `spike` or `spike_failed_result`. Packet builder (E2) **reads** via stand-in or later mes-api client |

CASE does not invent humidity columns on spike tables. CASE does not invent an RH value when no log row exists.

---

## Tables CASE reads (shape)

Column meanings follow MES SoT. Lab stand-in must match this consumer shape.

### `humidity_sensor`

| Field | What it tracks |
|---|---|
| id | Sensor id. Int. Assigner = MES / lab seed. |
| work_center_id | Work Center where the sensor sits. Example: `AEL-02`. Not a Work Unit. |
| model | Sensor model. |

### `line_humidity_log`

| Field | What it tracks |
|---|---|
| id | Row id. |
| humidity_sensor_id | Points at `humidity_sensor.id`. |
| humidity | Relative humidity as a **percent number**. Example: `38`. |
| recorded_on | Clock time of the reading. |

**Value format:** Store / return `38`, not `0.38`, not `38%`. Unit is **% RH (relative humidity)**. Do not store the unit string on the row.

### Example (lab shape)

| humidity_sensor | |
|---|---|
| id | 1 |
| work_center_id | AEL-02 |
| model | RH-100 (proto V4) / HUM-WC-200 (MES SoT example — story only) |

| line_humidity_log | |
|---|---|
| humidity_sensor_id | 1 |
| humidity | 82 |
| recorded_on | 2026-11-24 10:00:00.000 |

Pack designs own how many rows and which clocks land on each event day.

---

## Lab stand-in reader (E0)

Proto package: `com.case_api.lab.messtandin`.

| API idea | Behavior |
|---|---|
| `findHumidity(sensorId, fromInclusive, toExclusive)` | Rows from `line_humidity_log` for that sensor with `recorded_on` in `[from, to)`, ordered by `recorded_on` |
| Empty result | Allowed. Caller must **not** invent RH |
| Lab HTTP (proto) | Optional lab controller — **not** product `/apis/*`. Replace with mes-api client later |

**E0 acceptance** (issue 03 check 3): through this reader, Work Center `AEL-02` for the 2026-11-24 open-spike time window returns **at least one** humidity reading. CASE does not invent RH when no row exists.

---

## How the rank packet uses humidity (E2; consumer contract)

Owned by the packet builder later. Frozen here so E0 seeds match what E2 will read.

1. Build fail time window from spike fails: `min(created_at) − 4h` … `max(created_at) + 4h` (half-open end).
2. Resolve lab sensor (proto: id `1` for `AEL-02`).
3. Read humidity in that window.
4. Packet section:

```text
## Work Center humidity (AEL-02) on <pack-day>

- HH:mm RH=<n>
- …
```

5. If no rows: emit the **heading only**. Do not invent numbers. Do not append `(heavy)`.

Pin / humidity **rules** stay off until a matching MES (or stand-in) row exists for that Work Center and time — pack story in note 101; rule productization is out of E0.

---

## What E0 ships vs later

| Item | Cut |
|---|---|
| V4-shaped tables + seed rows needed for Nov open packs | **E0** |
| Lab stand-in reader + AC check 3 | **E0** |
| Packet `formatHumidity` / fail window | **E2** (must not invent RH; no `(heavy)`) |
| mes-api client replaces stand-in | **CASE tech debt [07](../tech-debt/07-replace-lab-humidity-stand-in-with-mes-api.md)** — after MES ticket |
| MES humidity DDL + read API | **MES deferred [01](../../../../a-mes-docs/requirements/deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md)** — not E0 |
| Per-station humidity | Out of scope |

---

## Out of scope (CASE / this design)

- Owning plant MES migrations (a-mes / tech note 32) — track as MES deferred 01.
- Per-station or per-rack humidity.
- Chamber temperature.
- New humidity columns on `spike` or `spike_failed_result`.
- Inventing RH when the log window is empty.
- `(heavy)` tags in packet humidity lines.
- Pack row counts and event clocks (03-03 … 03-06).
- Rank packet builder (E2) and rank API (E3).
- Deleting the lab stand-in before MES read API exists (tech debt 07).

---

## Related

- Solved-case / spike try: [03-01](03-01-solved-case-table-design.md)
- Name scrub on packet-bound ids: [03-07](03-07-eng-packet-bound-seed-naming.md)
- Boundary plan: [notes/10](../../../notes/10-temporary-note-mes-case-boundary-icing-mock-plan.md)
- MES humidity ticket: [deferred/01](../../../../a-mes-docs/requirements/deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md)
- CASE replace stand-in: [tech-debt/07](../tech-debt/07-replace-lab-humidity-stand-in-with-mes-api.md)
