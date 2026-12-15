# Build the rank packet from a spike

Issue: [05-case-builds-the-rank-packet-from-a-spike.md](../issues/05-case-builds-the-rank-packet-from-a-spike.md)  
**Eng cut:** E2  
**Draft author:** Jonathan · Vector draft pass 2026-12-13  
**Status:** **Jonathan approved** · **Kai design approved** (2026-12-15). Work Center id in the humidity heading comes from `humidity_sensor.work_center_id`. Issue checks 1–5 stay Jonathan approved · Kai AC approved (2026-12-14). Implement against the issue AC; use this file for engineering proof detail.  
**AC approve:** Kai before build (issue — done 2026-12-14)  
**Prototype source:** `case` branch `feature/03-prototype-solved-case` · `com.case_api.packet`  
**Prototype notes:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B · [`16`](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)  
**Split plan:** [`22`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Naming:** [03-07](03-07-eng-packet-bound-seed-naming.md)  
**Consumer contracts:** [03-01](03-01-solved-case-table-design.md) cite shape · [03-02](03-02-line-humidity-log-design.md) humidity section  
**Prior cut:** [04-01](04-01-rent-one-model-generate-call.md) lands `packet/*.txt` and rents `LlmClient`. This cut does not call `generate`.

CASE owns the packet. Spike id goes in. One packet string comes out from store facts and owned instruction files. This cut stops there.

---

## Axioms

1. Section order is part of the owned packet contract. Match 4a: preamble → open spike → humidity → candidates → cites → task ([note 16](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)).
2. Spike id in → `RankPacketBuilder.build` → one packet string out. Facts come from the database and the humidity stand-in. Facts do not come from `lab/4a-icing-20261124-packet.txt`.
3. The three `packet/` files are owned instruction text. E1 copies them onto the tree. E2 loads them and places store sections between them.
4. Open status and non-empty fails are hard gates. Refuse before any fake empty packet.
5. Humidity lines are clock + `RH=<n>` only. Empty window → heading only. No invented RH. No `(heavy)`.
6. Cite headers use real `solved_case.id` as `Doc <id>:`. Thin gather by `product_code` is enough on this cut to land packet shape. Product-only gather is too wide (common fixes can drown rare ones). Station-or-rack-only gather is too narrow (Pack A open equipment can have zero local cites). Fail-family and cross-station gather is E5. Do not filter on `root_cause`.
7. Soft Task text does not replace the post-generate cite gate. E4 owns that gate. E4 checks that each cite id was in this packet and that the cause is on the allowlist. E4 does not judge Reason quality.
8. This cut needs no live model call.

The irreducible contract is: open spike id in → named gather → 4a packet string out.

---

## Delete from the prototype

The prototype mixed packet build with lab rank wire, dirty lab packet files kept only as prototype artifacts, and cue-heavy fixture ids in builder tests.

| Prototype piece                                                                      | Why E2 leaves it                                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `LabLlmController` `rank-from-spike`                                                 | Spike → packet → generate is E3.                                                                              |
| Dirty `lab/*-rust-heavy*.txt` as an engineering test fixture                         | Do not use these files as engineering fixtures. Keep them as prototype lab artifacts only.                    |
| Loading `lab/4a-icing-20261124-packet.txt` for section text                          | Slice A lab packet only. Builder never opens that file for sections.                                          |
| `(heavy)` humidity tags                                                              | Locked omit ([03-02](03-02-line-humidity-log-design.md) · [03-07](03-07-eng-packet-bound-seed-naming.md)).    |
| `SC-ICE-*` / `SC-RUST-*` cite labels                                                 | Cite header = real `solved_case.id`.                                                                          |
| Do not put cause names or thermal words into ids used in engineering tests (for example `WO-ICING-*`, `EOL-COLD-*`, `FIXTURE-HOT-RUST`). | Follow the ban list in [03-07](03-07-eng-packet-bound-seed-naming.md). Prototype tests used those dirty ids. Engineering tests must not. |
| Fail-family / cross-station cite scope                                               | E5.                                                                                                           |
| Cite-or-drop after generate (cite id in this packet + allowlist; not Reason quality) | E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md).                                            |
| Abstract-facts / stats engine                                                        | Park ([note 19](../../../../project-vector/notes/casepath/19-stats-to-abstract-facts-before-llm.md)).         |
| Pack-day “no solved_case on this day” probe / bullet                                 | Other solved rows that day do not close this open spike. Agent must still rank. Drop the probe.             |

If a later add-back is under about 10 percent of this list, the delete was enough.

---

## Keep from the prototype

These ideas survived contact with the lab.

| Keep | Prototype proof |
|---|---|
| `RankPacketBuilder.build(Long spikeId)` | Slice B. Named gather + 4a append. |
| `RankPacketBuildResult(packet, usableCites)` | Empty cites → heading only; `usableCites` false. |
| Classpath load of `packet/preamble.txt`, `candidates.txt`, `task.txt` | Owned instruction files. |
| Open-status gate | Refuse non-open. |
| Empty-fails gate | Refuse empty fails. |
| Empty working orders gate | Refuse blank WO. |
| Open spike summary lines | WO, product, created_at, description, stations, racks, fixtures, phenomena keys. |
| Phenomena mix = `failed_test_items` **keys only** | Do not put pair values in the packet. |
| Humidity window = fail min/max ± 4 hours | [03-02](03-02-line-humidity-log-design.md). Lab packs use sensor id `1`. Heading Work Center id comes from `humidity_sensor.work_center_id` for that sensor. |
| Humidity format `HH:mm RH=<n>` | No `(heavy)`. |
| Thin cites by `product_code` | No `root_cause` filter on this cut. E5 owns fail-family / cross-station. |
| Cite format `Doc <id>:` + fixed_at / rack/fixture / phenomena / root_cause / fixed_measures | Nest not required for E2 shape match ([03-01](03-01-solved-case-table-design.md)). |
| Task `{wo}` substitution | Template from `packet/task.txt`. Keep the E1 Reason wording. |
| Pack zone `America/Toronto` | Prototype `PACK_ZONE`. |

---

## Reengineer for the engineering bar

### Package and types

Live under `services/case-api` package `com.case_api.packet`.

| Type | Role |
|---|---|
| `RankPacketBuilder` | Named gather + format + append in 4a order. Spring `@Service`. |
| `RankPacketBuildResult` | Record: `String packet`, `boolean usableCites`. |

Call sites on later cuts inject `RankPacketBuilder`. This cut does not add a rank controller.

### Dependencies (already on develop from E0 / E1)

| Dependency | Use |
|---|---|
| `SpikeRepository` / `SpikeFailedResultRepository` | Open spike + fails |
| `SolvedCaseRepository` | Thin cites by product |
| `LabMesStandInReader` | Humidity window read + `work_center_id` from `humidity_sensor` ([03-02](03-02-line-humidity-log-design.md)) |
| `packet/preamble.txt` · `candidates.txt` · `task.txt` | Owned instruction text from E1 |

Do not invent a second humidity SoT. Do not invent RH when the stand-in returns no rows.

### Build sequence

1. Reject null `spikeId`.
2. Load spike. Missing → refuse.
3. Require `status = open`. Else refuse. Message names not open.
4. Load fails for that spike. Empty → refuse. Message names no failed results.
5. Require a non-blank first work order. Else refuse.
6. Build fail time window (min/max `created_at` ± 4h). If every fail clock is missing, refuse (honesty path). No dedicated E2 AC or new test for that case.
7. Load Work Center id from `humidity_sensor` for the lab sensor. Missing or blank → refuse.
8. Read humidity for that sensor in the fail window.
9. Load cites by `product_code` (sort by `fixed_at`, then id).
10. Compose: preamble + open spike + humidity + candidates + cites + task(`{wo}` replaced).
11. Return `RankPacketBuildResult`. `usableCites` is true when cite rows exist.

### Section contract (4a)

```text
<preamble.txt>

## Open spike (status=open — no solved conclusion on this day)
- WO: …
- Product: …
- Spike created_at: …
- Description: …
- Stations in fails: …
- Racks include: …
- Fixtures include: …
- Phenomena mix: …

## Work Center humidity (<work_center_id from humidity_sensor>) on <heading-day>
- HH:mm RH=<n>
…

## Candidate causes (rank these; do not add new names)
… from candidates.txt …

## Lookup — fixed solved_case cites
Doc <id>:
- fixed_at: …
- rack/fixture: … / …
- phenomena: …
- root_cause: …
- fixed_measures: …

## Task
… from task.txt with {wo} replaced …
```

Empty humidity readings → humidity heading only.  
Empty cites → lookup heading only; `usableCites = false`.

### Name scrub

Packet-bound ids in store fixtures and in built packet text follow [03-07](03-07-eng-packet-bound-seed-naming.md).

Ban substrings in work order, station, rack, fixture, and cite headers: `ICING`, `ICE`, `RUST`, `COLD`, `HOT` (any case).

Candidate allowlist sentences can keep plant cause names. That allowlist is not an id field.

Engineering builder tests use scrubbed fixtures (for example `WO-BCM-20261124`, `BCM-EOL-*`). Do not copy prototype test ids that fail the ban list.

### Thin gather (this cut only)

| Gather | Rule |
|---|---|
| Spike | By id. Status must be open. |
| Fails | All `spike_failed_result` for that spike. |
| Humidity | Stand-in sensor `1`. Work Center id from `humidity_sensor.work_center_id`. Fail window ± 4h. |
| Cites | `solved_case` where `product_code` matches the spike. No `root_cause` filter. |

E5 replaces the cite query with fail-family / cross-station scope. E2 keeps the simple product match so the builder and section shape land first. See issue 05 lesson on too-wide vs too-narrow gather.

---

## Tests

This cut needs no live model call. The minimum automated set is issue checks 1–5. The issue Check map names what each check proves. The issue AC names the outcome. This table holds the engineering proof detail.

| CI check | Proof |
|---|---|
| AC 1 | Unit test (stub repos + humidity stand-in, or E0 seeds). Open pack-day spike. Assert heading order by index: preamble → `## Open spike` → `## Work Center humidity` → `## Candidate causes` → `## Lookup — fixed solved_case cites` → `## Task`. Open heading shows `status=open`. Humidity lines match `HH:mm RH=<n>`. Humidity lines have no `(heavy)`. Task has no leftover `{wo}`. Builder does not read `lab/4a-icing-20261124-packet.txt` for section text. |
| AC 2 | Scan built packet for ban substrings `ICING`, `ICE`, `RUST`, `COLD`, `HOT` outside candidate allowlist sentences. Assert none in WO / station / rack / fixture / cite headers. Allowlist can keep plant cause names. |
| AC 3 | Non-open spike → `IllegalArgumentException`; message names not open; no packet returned. |
| AC 4 | Open spike, empty fails → `IllegalArgumentException`; message names no failed results; no packet returned. |
| AC 5 | With cite rows → headers `Doc <solved_case.id>:`; no `SC-ICE-` / `SC-RUST-` labels. |

`RankPacketBuilderTest` is a unit test. It stubs repositories and the humidity stand-in. It starts no live Gemini call. Engineering fixtures use scrubbed ids per [03-07](03-07-eng-packet-bound-seed-naming.md).

Extra checks can run in CI. They are not part of the minimum set. Examples: empty working orders refuse; empty humidity heading-only; empty cites → `usableCites` false; humidity window margin ± 4h. Do not add a dedicated E2 test for “all fail clocks null” on this cut.

---

## Out of scope

| Leave | Where |
|---|---|
| `LlmClient.generate` / live Gemini | E1 already owns rent; E3 wires rank |
| Rank HTTP / lab `rank-from-spike` | E3 |
| Cite-or-drop after generate (cite id in this packet + allowlist; not Reason quality) | E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md) |
| Fail-family / cross-station gather (not product-only dump; not this-rack-only) | E5 · [issue 08](../issues/08-case-gathers-cites-by-fail-family-and-station.md) |
| UI | E6 |
| Remove golden mock packet file | Later ticket |
| Replace humidity stand-in with mes-api | [tech debt 07](../tech-debt/07-replace-lab-humidity-stand-in-with-mes-api.md) |
| Nest number in cite lines | Later; not required for E2 shape match |
| Sensor resolve by `work_center_id` as product truth | Lab keeps sensor id `1` for now ([03-02](03-02-line-humidity-log-design.md)) |

---

## Done when

Issue checks 1–5 pass on a PR into `develop`. Next cut is E3 (wire rank API).
