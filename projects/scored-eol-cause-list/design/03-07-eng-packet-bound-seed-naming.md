# Engineering packet-bound seed naming (name scrub)

Issue (engineering): [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) (seeds · acceptance check 4) · later packet / rank cuts  
**Evidence:** [`project-vector` note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md) §7 · [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)  
**Equipment rename debt:** [`../tech-debt/05-systematic-lab-equipment-id-rename.md`](../tech-debt/05-systematic-lab-equipment-id-rename.md)  
**Cite gate (later):** engineering cut E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md)  
**Pack recipes:** [03-03](03-03-probe-pin-icing-mock-design.md) · [03-04](03-04-mock-probe-pin-rusting-design.md) · [03-05](03-05-mock-cross-station-cite-cold11-design.md) · [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md)

**Status:** Draft for the engineering port (cut E0 and later). Prototype ids are **not** the engineering source of truth. The ban list is the **merge gate**. Exact old→new strings freeze in the E0 pull request (the map below is the working collection from pack designs).

**Approach (one sentence):** Store **neutral** work-order and equipment ids on `develop` so the rented model cannot read the cause or zone from the id string — scrub answer cues, keep plant story in docs only.

Jump: [Ban list](#ban-list-packet-bound-stored-values) · [Working rename map](#working-rename-map-from-pack-designs) · [What must stay neutral](#what-must-stay-neutral)

---

## Engineering reverse-check vs dirty lab (2026-12-09)

### Matches (keep — ideas survived contact with code)

| Design idea | Proof |
|---|---|
| Cause words in work order / fixture inflate ranks | note 20 §7 dirty lab |
| Zone words (`COLD` / `HOT`) bias humidity / icing | note 20 · Pack A / icing |
| Soft “docs only” Task text does **not** stop leakage | note 20 / 21 |
| Ban applies to **stored** packet-bound ids, not design prose | packs 03-03…06 |
| One physical fixture → one `fixture_id` | 03-03 · 03-04 · 03-06 |
| Cold icing + Cold rusting share one fixture | 03-04 · 03-06 |
| Rack / fixture pattern `BCM-EOL-RACK-n` / `BCM-EOL-FIX-n` | Jonathan lock on icing examples |
| Work-order style `WO-BCM-YYYYMMDD` | pack examples 03-03…06 |
| **Ban list (locked)** | See below — E0 acceptance check 4 |
| **Humidity packet lines: no `(heavy)` tag (locked)** | note 15-04b · 03-02 |

### Gaps / clarifications

| Topic | Verdict |
|---|---|
| **Exact old→new freeze** | Working map below collected from 03-03…06. **Lock in the E0 pull request** (or expand this table). Until then the ban list is the gate. |
| **`AMB` in ids** | Not on the ban list today. Engineering examples still use `BCM-EOL-5` (no `AMB`). Prefer that. |
| **Plant-master final ids** | Customer A line ids may replace lab `BCM-EOL-*` later — tech debt 05 pay day. |

---

## Why this file exists

Dirty lab showed answer cues in ids inflate the rented model:

- `SC-ICE-*`, `WO-ICING-*`, `*-RUST-*` → cause leakage  
- `EOL-COLD-*` / zone words like `COLD` / `HOT` → humidity / icing bias even with thin cites  

Soft Task text (“docs only”) did **not** stop no-doc ranks. Scrub ids **and** keep the post-generate cite gate (engineering cut E4 / [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md)).

---

## Ban list (packet-bound stored values)

Do **not** store these substrings (any case) in **any** packet-bound id field — work order, station, rack, fixture, nest, cite / doc labels:

| Ban | Bad examples (must not ship on `develop`) |
|---|---|
| `ICING` / `ICE` | `WO-ICING-*`, `SC-ICE-*` |
| `RUST` | `WO-RUST-*`, `FIXTURE-*-RUST-*`, `SC-RUST-*` |
| `COLD` | `EOL-COLD-*` (station / rack / fixture) |
| `HOT` | `EOL-HOT-*` (station / rack / fixture) |

Also **ban** fake twin fixture suffixes invented for seed lies: `%FIX-A` / `%FIX-B` (03-03 · 03-06).

**Allowed in human docs / design prose:** “icing pack”, “Cold EOL Tester”, root-cause **allowlist text** (`probe / pin icing`). The ban applies to **stored ids**, not plant story wording.

---

## What must stay neutral

| Field | Rule |
|---|---|
| Work order | Date / product style — e.g. `WO-BCM-20260601` — no cause / zone word |
| Station / rack / fixture / nest ids | Zone-neutral engineering ids — see [Working rename map](#working-rename-map-from-pack-designs) · [tech debt 05](../tech-debt/05-systematic-lab-equipment-id-rename.md) |
| `solved_case` cite / doc header ids | Numeric or opaque ids — not `SC-ICE-*` |
| Packet humidity lines | Clock + `RH=<n>` only — **no** `(heavy)` tag ([15-04b](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md)) |

---

## Id shape (locked direction)

| Role | Engineering shape |
|---|---|
| Station | `BCM-EOL-<n>` |
| Rack | `BCM-EOL-RACK-<n>` |
| Fixture | `BCM-EOL-FIX-<n>` (one physical fixture → one id) |
| Work order | `WO-BCM-<YYYYMMDD>` |

Zone (Cold / Hot / Ambient) stays in plant story / operation commentary — **not** in the stored id.

---

## Working rename map (from pack designs)

Freeze exact strings in the E0 pull request. Prototype column = lab museum OK on the prototype branch only.

### Stations / racks / fixtures

| Plant role | Prototype (museum) | Engineering example |
|---|---|---|
| Cold EOL 1 | `EOL-COLD-1` / `EOL-COLD-1-RACK` / `EOL-COLD-1-FIX` | `BCM-EOL-1` / `BCM-EOL-RACK-1` / `BCM-EOL-FIX-1` |
| Cold EOL 2 | `EOL-COLD-2` / `…-RACK` / `…-FIX` | `BCM-EOL-2` / `BCM-EOL-RACK-2` / `BCM-EOL-FIX-2` |
| Cold EOL 3 | `EOL-COLD-3` / `…-RACK` / `…-FIX` | `BCM-EOL-3` / `BCM-EOL-RACK-3` / `BCM-EOL-FIX-3` |
| Hot EOL (rusting) | `EOL-HOT-1` / `EOL-HOT-1-RACK` / `FIXTURE-HOT-RUST-01` | `BCM-EOL-4` / `BCM-EOL-RACK-4` / `BCM-EOL-FIX-4` |
| Ambient EOL (rusting) | `EOL-AMB-1` / `EOL-AMB-1-RACK` / `FIXTURE-AMB-RUST-01` | `BCM-EOL-5` / `BCM-EOL-RACK-5` / `BCM-EOL-FIX-5` |
| Pack A open Cold | `EOL-COLD-11` / `EOL-11-RACK` / `EOL-11-FIX` | `BCM-EOL-11` / `BCM-EOL-RACK-11` / `BCM-EOL-FIX-11` |
| Cold rusting twin | `FIXTURE-COLD-RUST-01` | **same as** `BCM-EOL-FIX-1` (no twin) |
| Fake icing twins | `EOL-COLD-1-FIX-A` / `…-FIX-B` | **same as** `BCM-EOL-FIX-1` |

### Work orders

| Prototype (museum) | Engineering example |
|---|---|
| `WO-ICING-20260601` (and other June icing work orders) | `WO-BCM-20260601` (match event day) |
| `WO-RUST-20260605` (and other rusting work orders) | `WO-BCM-20260605` |
| `WO-ICING-20261124` | `WO-BCM-20261124` |
| `WO-RUST-20261125` | `WO-BCM-20261125` |
| `WO-GM-BCM-20261126` → V8 `WO-CROSS-STATION-20261126` | `WO-BCM-20261126` |

### Stay off `develop`

| Artifact | Rule |
|---|---|
| Dirty `*-rust-heavy*.txt` packets | Prototype museum only — do not merge as product |

---

## E0 acceptance (naming)

Issue [03](../issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) check **4**: scan packet-bound seed fields this issue ports against the ban list. **Result:** no banned substring. Prototype cue ids must be renamed before merge.

---

## Related pack designs

[03-03](03-03-probe-pin-icing-mock-design.md) · [03-04](03-04-mock-probe-pin-rusting-design.md) · [03-05](03-05-mock-cross-station-cite-cold11-design.md) · [03-06](03-06-mock-open-spikes-icing-rusting-new-dates-design.md)

Those files keep plant story language. **Stored engineering values** follow this file.

---

## Out of scope

- Choosing final Customer A plant-master ids (tech debt 05 pay day)
- Post-generate cite gate implementation (engineering cut E4)
- Packet builder humidity formatting beyond the “no `(heavy)`” rule (engineering cut E2)
- Inventing pin / ICD tables (phenomena / `failed_test_items` is enough — 03-04)
