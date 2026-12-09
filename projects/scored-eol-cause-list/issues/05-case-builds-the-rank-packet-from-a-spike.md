# CASE builds the rank packet from a spike

**Eng cut:** E2  
**AC approve:** Kai before build  
**Depends on:** E0 (foundation) · E1 optional for compile-only (this cut must not require a live model)  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B · [`16-packet-section-order-and-model-bias.md`](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)  
**Naming:** [03-07-eng-packet-bound-seed-naming.md](../design/03-07-eng-packet-bound-seed-naming.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| Same **4a section shape** (preamble → open spike → humidity → candidates → cites → task) | Do not invent a new order ([note 16](../../../../project-vector/notes/casepath/16-packet-section-order-and-model-bias.md)) |
| Spike id in → packet out from **DB**, not classpath file | `RankPacketBuilder` |
| Humidity lines = clock + `RH=<n>` only | **No** `(heavy)` tag |
| Cite headers use real / opaque ids | No `SC-ICE-*` |
| Name scrub on packet-bound strings | Ban list in [03-07](../design/03-07-eng-packet-bound-seed-naming.md) |
| Soft Task text does **not** replace a cite gate | Gate stays E4 — do not pretend Task AC closes honesty |
| Abstract-facts / stats before LLM | Park ([note 19](../../../../project-vector/notes/casepath/19-stats-to-abstract-facts-before-llm.md)) |
| Naive product-wide cite dump is not final honesty | Thin gather OK here; Slice D / E5 owns fail-family / cross-station polish |

## In scope

- `RankPacketBuilder` + `packet/preamble.txt` · `candidates.txt` · `task.txt`  
- Builder unit tests: known open spike id → section shape; open-status / empty-fails gates  
- Packet text respects name scrub  

## Out of scope

| Leave | Where |
|---|---|
| Live Gemini call | E1 / E3 |
| Rank HTTP endpoint wire | E3 |
| Post-generate cite gate | E4 |
| Scoped fail-family / cross-station gather | E5 |
| Dirty `*-rust-heavy*.txt` | Proto museum |

## Acceptance criteria

1. **Do:** Build a packet from a seeded open spike id (pack day 2026-11-24) through `RankPacketBuilder`.  
   **Result:** Output has the 4a section order. Open spike is `status = open`. Humidity lines have no `(heavy)` tag.

2. **Do:** Scan the built packet text for ban substrings in [03-07](../design/03-07-eng-packet-bound-seed-naming.md) (`ICING`, `ICE`, `RUST`, `COLD`, `HOT`) outside the owned candidate-cause allowlist sentences.  
   **Result:** No banned id/label leakage in WO, equipment, or cite headers.

3. **Do:** Build for a non-open spike or a spike with no fails.  
   **Result:** Builder refuses (no empty fake packet).

## Done when

Checks 1–3 pass. Next cut is E3 (wire rank API) or E4 after E3.
