# Tech debt — Systematic lab equipment id rename

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-02  
**Logged by:** Jonathan (Elon lane)  
**Status:** Open — **not** a V9 merge blocker  
**Close when:** After truncate / rebuild (with [04](04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) or right after), lab `station_id` / `rack_id` / `fixture_id` follow one map; designs + dirty-checks match; no cause words in fixture ids.

Design today: [03-04](../design/03-04-mock-probe-pin-rusting-design.md) · [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md)  
V9 (forward): merge Cold rusting twin id → `EOL-COLD-1-FIX` (same physical fixture as icing). Systematic rename waits here.

## Debt

Lab ids today mix:

- Zone in the string (`EOL-COLD-1`, `EOL-HOT-1-RACK`)
- Cause in the string (`FIXTURE-*-RUST-*`) — **lie**; cause belongs in `root_cause`
- Twin ids for one fixture (Cold icing `EOL-COLD-1-FIX` vs Cold rusting `FIXTURE-COLD-RUST-01`) — V9 kills the twin; fold must not bring it back

Equipment ids should name **what the asset is** (product / EOL family / ordinal), not the false-alarm pattern.

## Target shape (draft — lock on pay day)

Example direction (not frozen SQL yet):

| Role | Example id |
|---|---|
| Station | `BCM-EOL-1`, `BCM-EOL-2`, … (product + EOL + ordinal) |
| Rack | `BCM-EOL-RACK-1`, `BCM-EOL-RACK-2`, … |
| Fixture | `BCM-EOL-FIX-1`, `BCM-EOL-FIX-2`, … (one physical fixture → one id) |

Zone (Cold / Hot / Ambient) can stay on plant context / op / seed recipe commentary — or a separate attribute later — **not** encoded as a second fixture name for the same tool.

Hot / Amb rusting fixtures that are **other** physical tools get their own `BCM-EOL-*` ids; they must not reuse Cold-1’s fixture id.

## Pay by

**Trigger:** same truncate / rebuild as debt 04 (or an agreed lab wipe).

1. Publish a **rename map** (old → new) in this file or a linked design table before editing seeds.
2. Rewrite V5/V6/V7 (and folded V9) seeds to the new ids in one shot.
3. Update designs 03-03 / 03-04 / 03-05 / 03-06 and all `lab/dirty-check-*.sql` prove strings.
4. Rules to keep:
   - **One physical fixture → one `fixture_id`**
   - No cause tokens (`RUST`, `ICING`, …) in equipment ids
   - Cite / link still uses `fixture_id` + event day (`fixed_at`) when the same fixture has more than one history row

## Out of scope for this debt file

- V9 forward merge of Cold rusting → `EOL-COLD-1-FIX` (that is **03-06 / V9**, not this debt).
- Choosing final plant-master ids from the real line (Jonathan locks the map on pay day).
- Collation / UTC / repeat-scale (01–03).

## Links

- Fold schema/seed: [04](04-fold-v8-v9-schema-into-v5-v6-mock-seed.md)
- Issues: [03](../issues/03-prepare-the-lookup-data.md)
