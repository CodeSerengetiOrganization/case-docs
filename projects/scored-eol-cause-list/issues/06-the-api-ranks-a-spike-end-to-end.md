# The API ranks a spike end to end

**Eng cut:** E3  
**AC approve:** Kai before build  
**Depends on:** E0 · E1 · E2  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B wire

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| Thin wire: spike id → build → generate → raw text | Do not grow UI or cite-or-drop into this PR |
| Lab profile OK for first merge | Plant path can wait; do not block on polish |
| `usableCites=false` → skip model | Do not call Gemini on an empty cite set |
| Live “icing `#1`” without a post-generate gate is **not** honesty closed | E4 still required before you trust the list ([note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)) |
| Do not merge dirty rust-heavy classpath packets as product | Proto museum |

## In scope

- Endpoint: spike id → `RankPacketBuilder` → `LlmClient.generate` → raw model text  
- Lab profile path acceptable for first eng merge  
- Skip generate when cites are not usable  

## Out of scope

| Leave | Where |
|---|---|
| Post-generate cite / allowlist gate | E4 |
| Slice D gather | E5 |
| Operator UI | E6 |
| Score harness | deprecated-05 |

## Acceptance criteria

1. **Do:** Call the rank endpoint with a known open spike id from the eng seeds (pack day 2026-11-24).  
   **Result:** Response carries built-packet path success and model text (or a clear skip when cites unusable). No classpath `*-rust-heavy*` dependency.

2. **Do:** Call with a spike that has no usable cites.  
   **Result:** Service does **not** call the rented model. Caller gets a defined skip / error — not a general-knowledge free rank.

## Done when

Checks pass. **Do not** close “honesty” here — open E4 next.
