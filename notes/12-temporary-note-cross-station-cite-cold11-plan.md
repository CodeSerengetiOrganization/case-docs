# Temporary note — Cross-station cite (Pack A): new Cold-11 spike

**Type:** Temporary discussion note  
**Project:** C.A.S.E. — Scored EOL cause list  
**Date:** 2026-11-29  
**For:** Jonathan + Elon (+ Kai on seed ids)  
**Status:** Pack A seed + score line wired. Dirty-check green.  
**Delete when:** Jonathan is done with this discussion thread (score line now lives in issues 03 / 05).

**Parent plan:** [11-temporary-note-discrimination-mock-plan.md](11-temporary-note-discrimination-mock-plan.md) step **2** (Cross-station cite / Pack A).  
**Related:** open-spike plan [13-temporary-note-open-spikes-new-dates-icing-rusting.md](13-temporary-note-open-spikes-new-dates-icing-rusting.md) · design [03-05-mock-cross-station-cite-cold11-design-draft.md](../projects/scored-eol-cause-list/design/03-05-mock-cross-station-cite-cold11-design-draft.md) · icing [03-03-probe-pin-icing-mock-design-draft.md](../projects/scored-eol-cause-list/design/03-03-probe-pin-icing-mock-design-draft.md) · icing seed `case` V5 · rusting seed `case` V6 · Pack A workshop [`101-seed-packs-for-false-alarm-patterns.md`](../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md)

**Renamed from:** Cold-4 draft filename — station id is now `EOL-COLD-11`.

---

## Decision so far (working)

1. Pack A axiom: the useful cite lives on **another** station for the **same fail + high humidity** — not “this station has no history, invent a cause.”
2. Reuse V5 icing `solved_case` as the cite target. Do **not** add new icing report novels for this pack.
3. Build **one** open spike on a **new** Cold EOL that never appears in `solved_case`.
4. Rejected for this cut: two new EOLs (Cold icing + Hot rusting). Pack A is one lesson; a second new EOL doubles seed without a new axiom.
5. Locked pick for step 2:

```text
New Cold spike → humidity high → #1 cite = existing icing report (other station)
```

6. New station id: **`EOL-COLD-11`** (not COLD-4).
7. **One** fail / phenomena key for the open spike: **`switch-open`**. Do not mix `switch-close` in this pack — Pack A does not need a second key. V5 icing already has `switch-open` on a cite row (COLD-1 / COLD-3). Mess mix of open/close stays note 11 step 5 later.
8. **One** nest only: `nest_number = 1`. Do not mock both nests on COLD-11 in this pack.
9. Open day locked: **`2026-11-26`** — leaves month gaps after June/July for other mock packs.
10. Fail budget locked: **5 + 10** — leading hour **5** `switch-open` fails; next (ramp) hour **10** `switch-open` fails. Not one pile of 15.
11. Score lookup: **keep all of V5.** Open case = unsolved spike on a **new** date (`2026-11-26`) — never recycle a `solved_case` day. Note 11 step 0 hold-out is **deleted** (wrong axiom).

---

## Frozen score line (write before SQL)

```text
Open case on EOL-COLD-11 (switch-open + RH ≥ 76)
→ #1 cause = probe / pin icing
→ may cite: any V5 icing solved_case with matching phenomena (prefer switch-open rows on EOL-COLD-1 / 2 / 3 racks)
→ must not win: rusting, relay, invent new cause, “no history → give up”
→ station-only filter on EOL-COLD-11 / its rack + fixture → empty
```

---

## What we reuse (delete waste)

| Reuse | Source |
|---|---|
| Cite target | V5 `solved_case` with `root_cause = probe / pin icing` (racks on COLD-1/2/3) |
| Fail key (this pack) | **`switch-open` only** |
| RH bands | Same mock bands as design 03-03 (heavy = 76–95) |
| Humidity sensor | `humidity_sensor_id = 1` (Work Center, same as V5) |

## What we do **not** add in this cut

- Second new Hot / rusting cross-station spike  
- Extra icing `solved_case` rows  
- Both `switch-open` and `switch-close` on the open spike (one key is enough)  
- Second nest on COLD-11 (nest 1 only)  
- Light mess (note 11 step 5)  
- Relay / missing-humidity packs  

---

## Station identity (lab)

| Field | Value |
|---|---|
| `station_id` | `EOL-COLD-11` |
| `rack_id` | `EOL-11-RACK` |
| `fixture_id` | `EOL-11-FIX` |
| `nest_number` | `1` (one nest only) |
| `op_code` | `COLD_EOL` |

Rack and fixture names omit temperature — a rack/fixture is not a Cold/Hot/Ambient part. Station keeps `COLD` because the Work Unit is Cold EOL.

Plant EOL may have two nests. This pack mocks **nest 1 only**. A second nest does not prove Pack A; leave it for note 11 step 5 if needed.

**Hard rule:** never insert `EOL-11-RACK` / `EOL-11-FIX` into `solved_case` in this pack.

Existing icing stations stay as cite history only: `EOL-COLD-1`, `EOL-COLD-2`, `EOL-COLD-3` (V5).

---

## Build order (thin)

| Step                    | Do                                                                                                                                | Do not                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **1. Design draft**     | `design/03-05-mock-cross-station-cite-cold11-design-draft.md` — one page: station, day, RH, fail counts, score line               | Rewrite V5 / V6                              |
| **2. Station identity** | Lock COLD-11 ids above                                                                                                            | Reuse COLD-1/2/3 fixtures for the open spike |
| **3. Open day**         | Locked: **`2026-11-26`**. Far from June icing / July rusting so other packs can use the months in between                         | Another full June icing clock                |
| **4. Humidity**         | Same Work Center sensor: climb → **heavy (≥76)** before fails → optional step-down                                                | Normal 45–55 on this day                     |
| **5. Fails (small)**    | Locked **5 + 10**: leading hour **5**, ramp hour **10**, all **`switch-open`** on **COLD-11 only**; pass-fill only if the clock needs it | Mix open/close; 90 fails × 3 stations; 5+20 icing clone |
| **6. MES + CASE rows**  | `mes_result_mock` + `spike` + `spike_failed_result` for that day / station                                                        | New `solved_case` for COLD-11                |
| **7. Flyway**           | New file only: `V7__seed_cross_station_cite_cold11.sql` (note 11: V7+)                                                            | Edit applied V5 / V6                         |
| **8. Prove Pack A**     | Query A: filter COLD-11 / its rack → **0** icing cites. Query B: same phenomena + high RH, any Cold rack → hits V5 icing rows     | Score without those two checks               |

---

## Why this shape (Elon / Algorithm)

1. **Question:** Pack A needs “station-only empty” + “cross-station find” — not a second cause pack.  
2. **Delete:** drop the second new Hot EOL; drop new icing reports; drop a second fail key on the open spike; reuse V5 cites.  
3. **Simplify:** one open day, one new station, one phenomena, small fail set.  
4. Accelerate / automate: later — after the two prove queries pass.

Falsifier: if station-only on COLD-11 still returns a cite, the seed leaked rack/fixture. If any-station search cannot find a V5 icing row with same fail + high-RH context, Pack A is not proven.

---

## Open for Jonathan

1. Delete this temp note when you no longer need the discussion trail.  
2. Next discrimination packs (relay / missing humidity) stay on note 11 — not here.

---

## Working order (short)

```text
1  Freeze score line (this note) — done
2  Design 03-05 (one page) — done
3  V7 seed: one day on EOL-COLD-11, no solved_case for COLD-11 — done
4  Prove queries A / B (migrate + check) — green
5  Wire score rule into issue 03 / 05 — done
```
