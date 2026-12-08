# Temporary note — MES / CASE boundary and icing mock plan

**Type:** Temporary discussion note  
**Project:** C.A.S.E. — Scored EOL cause list  
**Date:** 2026-11-25  
**For:** Jonathan + Kai (+ Elon / Robert on boundary)  
**Status:** Draft plan. Not frozen. Discuss before code that moves ownership.  
**Delete when:** a-mes owns humidity + manufacturing_result seed; case-api owns only CASE tables; prototype V4/V5 MES stand-ins in case-api are retired or marked debt.

**Next (discrimination, not more icing clones):** [11-temporary-note-discrimination-mock-plan.md](11-temporary-note-discrimination-mock-plan.md).

## Links

| Doc | Path |
|---|---|
| Icing mock design | [projects/scored-eol-cause-list/design/03-03-probe-pin-icing-mock-design-draft.md](../projects/scored-eol-cause-list/design/03-03-probe-pin-icing-mock-design-draft.md) |
| MES SoT (manufacturing_result + humidity) | [`a-mes-docs/.../32-…-sot.md`](../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md) |
| Humidity consumer note (CASE pointer) | [projects/scored-eol-cause-list/design/03-02-line-humidity-log-design-draft.md](../projects/scored-eol-cause-list/design/03-02-line-humidity-log-design-draft.md) |
| Store contract (CASE copy shape) | [projects/scored-eol-cause-list/design/02-contract-store-the-spike.md](../projects/scored-eol-cause-list/design/02-contract-store-the-spike.md) |
| Solved-case draft | [projects/scored-eol-cause-list/design/03-01-solved-case-table-design-draft.md](../projects/scored-eol-cause-list/design/03-01-solved-case-table-design-draft.md) |
| Issue 03 | [projects/scored-eol-cause-list/issues/03-prepare-the-lookup-data.md](../projects/scored-eol-cause-list/issues/03-prepare-the-lookup-data.md) |

**Out of scope for SoT:** old `mes-db/baseline/01_schema.sql`. New MES lives in **a-mes**.

## Decision so far (working)

1. Respect the **MES / CASE** boundary. Do not put MES product tables into CASE as SoT.
2. **MES** owns: `humidity_sensor`, `line_humidity_log`, `manufacturing_result`.
3. **CASE** owns: `spike`, `spike_failed_result`, `solved_case` (and `spike_try` when used).
4. MES `manufacturing_result` field list = CASE `spike_failed_result` in the store contract, **without** `spike_id`.
5. Seed method: **direct create** of designed rows (not flood-then-alter).
6. Icing mock event days: **2026-06-01**, **2026-06-11**, **2026-06-21**, **2026-06-29**. Fail / phenomena keys: **`switch-open`** / **`switch-close`**.
7. case-api V4/V5 humidity + `mes_result_mock` (icing) and V6 rusting seed = **lab shortcut only**. Drop/replace in the **same cleanup PR** once a-mes DDL + seed exist (**D3**).

## Target end state

| System | Owns | Does |
|---|---|---|
| **a-mes** | `humidity_sensor`, `line_humidity_log`, `manufacturing_result` | Seed icing day; expose read for CASE |
| **case-api** | `spike`, `spike_failed_result`, `solved_case` | Read MES fails (+ humidity for rules later); copy fails; seed solved cases |

CASE **reads** MES. CASE **copies** failed manufacturing results into `spike_failed_result` and adds `spike_id`. Passes stay in MES only.

## Plan (ordered) — discuss before code

### 1. Freeze the MES table contract in docs — done (D1)

- SoT: [`a-mes-docs/.../32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md).
- `manufacturing_result` = store contract list **without** `spike_id`. Humidity in same note.
- case-docs design `03-02` / `03-03` = pointers only. No `controller_id` on the CASE-facing result shape.

### 2. Put DDL in a-mes (not case-api) — same schema (D5)

- Migrations in a-mes style into **`ames`** (same MySQL schema as today’s MES tables):
  - `humidity_sensor` + `line_humidity_log`
  - `manufacturing_result` with the agreed columns
- Do **not** create these as CASE product tables.
- Do **not** open a second humidity / result database for this cut.

### 3. Seed the icing events (lab today in case-api V5; later a-mes)

**Event days:** 2026-06-01, 2026-06-11, 2026-06-21, 2026-06-29 (**four** days). Same design `03-03` clock each day. Fail keys / phenomena: **`switch-open`** / **`switch-close`**.

Per event day (direct create):

| What | Count |
|---|---|
| RH rows | 7 (every 2 hours, 06:00–18:00) |
| PASS | 1350 (60 DUT/hour × active hours × 3 Cold EOL) |
| FAIL | 90 (leading 15 + worst 60 + recovery 15) |

Every manufacturing row uses the full MES column list (`op_code`, `rack_id`, `failed_test_items`, …).

### 4. CASE seed only CASE memory — seed SQL (D4)

- Per event day: 1 `spike` + copy **90** fails into `spike_failed_result` (add `spike_id`).
- Per event day: 4 `solved_case` on the three Cold EOL Testers (2 replace bent probe / 2 clean probe head; phenomena mix `switch-open` / `switch-close`).
- Do **not** rely on `POST /apis/spikes` for this icing mock.
- Remove CASE ownership of humidity / `mes_result_mock` in the **same cleanup PR** as a-mes DDL + seed (D3 — drop/replace V4/V5 MES stand-ins; do not park).

### 5. Read path (thin)

- CASE data-retriever: query MES `manufacturing_result` (FAIL, product/window) instead of inventing rows.
- Humidity read: query MES log by Work Center + time (rule later; seed first is enough for this slice).

### 6. Prove with counts

After seed/migrate (lab V5 icing; V6 rusting separate):

| Scope | RH | PASS | FAIL / `spike_failed_result` | `solved_case` (icing) | spikes |
|---|---|---|---|---|---|
| **Per event day** | 7 | 1350 | 90 | 4 | 1 |
| **Four days total** | 28 | 5400 | 360 | 16 | 4 |

- No PASS in `spike_failed_result`.
- No `spike_id` on MES rows.
- Fail / phenomena wording: `switch-open` / `switch-close` only (no `open-switch` / `close-switch`).

### 7. Out of this cut

- Full MES equipment hierarchy / old `controller_id` model.
- Filling 12:00–16:00 DUT gap.
- Extending DUT rates past the three Cold EOL Testers.
- Production Kafka ingest.

## Suggested PR slices

| # | Slice | Repo |
|---|---|---|
| 1 | Docs — MES column SoT in a-mes-docs tech note 32; CASE pointers only | a-mes-docs (+ case-docs pointers) |
| 2 | a-mes DDL — tables empty | a-mes |
| 3 | a-mes seed — icing days 2026-06-01 / 11 / 21 / 29 | a-mes |
| 4 | case-api — seed SQL for spike + fail copy + solved_case (D4) | case |
| 5 | Cleanup — drop/replace case-api V4/V5 MES stand-ins **with** a-mes DDL + seed (D3) | case (+ a-mes) |

## Decisions (locked)

| # | Decision |
|---|---|
| D1 | **SoT for MES column list:** **a-mes-docs** holds the SoT — [`requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md). **case-docs** (design `03-02`, `03-03`, this note) keep a **pointer** only. Do not fork a second column list in CASE. |
| D2 | **First icing seed stations:** stay on **three** Cold EOL Testers for DUT rates. **`solved_case`:** **4** rows on those three (2 replace bent probe / 2 clean probe head). Do not extend DUT rates to other EOL testers in this seed. |
| D3 | **case-api V4/V5 cleanup:** delete (or replace) in the **same cleanup PR** once a-mes DDL + seed exist. Do not park as long-lived tech-debt. CASE must stop owning MES tables in that PR. |
| D4 | **Icing spike into CASE:** use **seed SQL** (`INSERT` spike + copy fails + `solved_case`). Do **not** require `POST /apis/spikes` against MES read for this mock. |
| D5 | **a-mes storage:** `humidity_sensor`, `line_humidity_log`, and `manufacturing_result` live in the **same** MySQL schema/database (`ames`). No separate humidity DB. |
| D6 | **Tracking:** Project issue **03 — Prepare the lookup data** is the parent. a-mes / a-mes-docs / icing MES work track as a **sub-issue under 03**. Feature branches in those repos. No new GitHub Project for a-mes. |

## Open for discussion

1. ~~Where does the MES column list live as SoT?~~ → **D1** (a-mes-docs SoT; CASE pointer).
2. ~~Three vs six EOL for DUT rates / solved mix?~~ → **D2** (3 Cold EOL; 4 solved_case = 2 replace / 2 clean).
3. ~~case-api V4/V5: delete vs park?~~ → **D3** (same cleanup PR after a-mes DDL + seed; drop/replace V4/V5 so CASE no longer owns MES tables).
4. ~~Spike copy via seed SQL vs `POST /apis/spikes`?~~ → **D4** (seed SQL).
5. ~~Humidity + manufacturing_result: same vs separate schemas?~~ → **D5** (same `ames` schema).
6. ~~Tracking: Project Issue vs branches only?~~ → **D6** (sub-issue under Project issue 03; feature branches; no new Project).

*(Open discussion items 1–6 are closed. This note stays until cleanup PR lands.)*

### Board check (updated)

GitHub Project **CASE — Scored EOL cause list**:

| On the board | Role |
|---|---|
| **03 — Prepare the lookup data** | Parent for icing / humidity / manufacturing_result seed |
| **Sub-issue under 03** | a-mes / a-mes-docs / MES icing work (Jonathan created) |
| 02 / 04 / 05 | Peer issues (unchanged) |

Do **not** invent a second Project so a-mes “belongs” somewhere. Ship on feature branches; link PRs to the **03** sub-issue.

## Working agreement (short)

```text
Old mes-db schema → ignore
New MES → a-mes
CASE → spike / solved only
ManufacturingResult SoT → a-mes-docs; CASE keeps pointer only
ManufacturingResult fields → contract minus spike_id
Seed → direct create from design 03-03; four June days 01/11/21/29
Stations → 3 Cold EOL for DUT; 4 solved_case per day (2 replace / 2 clean)
Wording → switch-open / switch-close (not open-switch / close-switch)
V4/V5 → drop/replace in same cleanup PR once a-mes DDL + seed exist (D3)
Spike into CASE → seed SQL (D4), not POST /apis/spikes for this mock
a-mes tables → same ames schema (D5)
Tracking → Project issue 03 parent + sub-issue under 03 (D6);
           feature branches; not a new Project
```
