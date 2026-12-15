# CASE builds the rank packet from a spike

**Eng cut:** E2  
**Status:** **Jonathan approved** (2026-12-14) · **Kai AC approved** (2026-12-14), checks 1–5. Design: **Jonathan approved** · **Kai design approved** (2026-12-15).  
**AC approve:** Kai before build  
**Design:** [05-01-build-rank-packet-from-a-spike.md](../design/05-01-build-rank-packet-from-a-spike.md)  
**Depends on:** E0 (foundation + seeds + humidity stand-in). E1 lands the three `packet/` instruction files. This cut loads those files. This cut must not require a live model.  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Prototype:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B · [`16-packet-section-order-and-model-bias.md`](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)  
**Naming:** [03-07-eng-packet-bound-seed-naming.md](../design/03-07-eng-packet-bound-seed-naming.md)  
**Consumer contracts:** [03-01](../design/03-01-solved-case-table-design.md) cite shape · [03-02](../design/03-02-line-humidity-log-design.md) humidity section

## Lessons from the prototype (keep these rules)

| Lesson                                                                                                 | Apply here                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Keep the 4a section order: preamble → open spike → humidity → candidates → cites → task.               | Do not invent a new order ([note 16](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)).                                                          |
| Build the packet from a spike id using store facts and the humidity stand-in, not the golden lab file. | `RankPacketBuilder` owns that path.                                                                                                                                                  |
| Humidity lines show only the clock and `RH=<n>`, with no `(heavy)` tag.                                | Keep that format in the packet.                                                                                                                                                      |
| Cite headers use the real `solved_case.id`, not cue labels such as `SC-ICE-*`.                         | Write headers as `Doc <solved_case.id>:`.                                                                                                                                            |
| Do not put cause names or thermal words (for example `ICING`, `RUST`, `COLD`, `HOT`) in packet ids.    | Follow the ban list in [03-07](../design/03-07-eng-packet-bound-seed-naming.md).                                                                                                     |
| Asking the model in the Task section to cite Matching Docs does not prove the cites are real. | Cut E4 is Java after the model reply. It checks cite id was in this packet and cause is on the allowlist. It does not judge Reason quality. Do not count Task wording as that check. |
| Do not run statistical analysis on raw plant rows and turn the result into short abstract facts on this cut. | Put store facts straight into the 4a packet. Leave the stats → abstract-facts pipeline for later ([note 19](../../../../project-vector/notes/casepath/19-stats-to-abstract-facts-before-llm.md)). |
| Pulling every solved case for the same product is too wide: common fixes (for example rust) can drown rare ones (for example icing). Filtering only this station or rack is too narrow: Pack A open equipment can have zero local cites. | This cut can use the simple product match to land packet shape. Cut E5 owns fail-family and cross-station gather ([issue 08](08-case-gathers-cites-by-fail-family-and-station.md)). Do not filter on `root_cause`. |

## In scope

- `RankPacketBuilder` + `RankPacketBuildResult`  
- Load `packet/preamble.txt`, `packet/candidates.txt`, `packet/task.txt` (files already on the tree from E1)  
- Named gather: open spike + fails, humidity stand-in window, thin `solved_case` cites by `product_code`  
- Builder unit tests — see Check map under Acceptance criteria  

## Out of scope

| Leave | Where |
|---|---|
| Live Gemini call | E1 / E3 |
| Rank HTTP endpoint wire | E3 |
| Cite-or-drop after generate (cite id in this packet + allowlist; not Reason quality) | E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md) |
| Scoped fail-family / cross-station gather | E5 |
| Dirty `*-rust-heavy*.txt` | Prototype lab artifacts only. Do not use them as engineering fixtures. |
| Remove golden mock packet file | Later ticket |

## Acceptance criteria

Kai approves these checks before build. Each pull request maps every check to a test, or says that a reviewer does it. Proof detail lives in [05-01](../design/05-01-build-rank-packet-from-a-spike.md) Tests.

This cut needs no live model call. Checks 1–5 are the minimum automated set.

### Check map

| What the tests prove | Issue check |
|---|---|
| 4a section shape (store facts, not the golden lab file) | AC 1 |
| Scrubbed ids (ban list) | AC 2 |
| Refuse when the spike is not open | AC 3 |
| Refuse when fails are empty | AC 4 |
| Real `Doc <id>:` headers from store document ids | AC 5 |

1. **Do:** Build a packet from a seeded open spike (pack day 2026-11-24). Facts come from the store, not from the golden lab packet file.  
   **Result:** The packet has the 4a section shape. The open spike is open. Humidity lines have no `(heavy)` tag. The task has no leftover `{wo}`.

2. **Do:** Scan the built packet for banned cause names and thermal words in ids (work order, station, rack, fixture, cite headers). Do not scan the candidate-cause list lines. Ban list: [03-07](../design/03-07-eng-packet-bound-seed-naming.md).  
   **Result:** Those id fields have no banned leakage. Candidate-cause list lines can keep plant cause names.

3. **Do:** Build a packet for a spike that is not open.  
   **Result:** The build refuses. The message names that the spike is not open. No packet string comes back.

4. **Do:** Build a packet for an open spike with no fails.  
   **Result:** The build refuses. The message names that the spike has no failed results. No packet string comes back.

5. **Do:** Build a packet when fixed cite rows exist in the store.  
   **Result:** Cite headers use real store document ids as `Doc <id>:`. Cue labels such as `SC-ICE-*` do not appear.

## Done when

Checks 1–5 pass on a PR into `develop`. Next cut is E3 (wire rank API).
