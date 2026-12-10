# The top cause must cite packet evidence

**Eng cut:** E4  
**AC approve:** Kai before build  
**Depends on:** E3 (raw rank text exists)  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto decision:** [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md) · dirty lab [note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md)  
**Tech note:** [07-cite-or-drop-model-reply.md](../tech-notes/07-cite-or-drop-model-reply.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| Hard B: wet today, **zero** ice cites → model still ranked icing `#1` with **Matching Docs = none** | Java gate after generate — not another prompt hope |
| Soft Task “docs only” failed | Keep Task; **enforce** in owned code |
| Name scrub reduced but did not eliminate no-doc rows | Gate still required after scrub |
| Option 1: packet evidence only — no rented general knowledge as SoT for `#1` | [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md) |
| Cite id must exist **in this packet** | Drop otherwise ([tech note 07](../tech-notes/07-cite-or-drop-model-reply.md)) |
| Allowlist only | Cause outside candidates → drop |
| UI before gate = accelerate theater | E6 waits for this cut |

## In scope

- Post-generate Java check on model text (lab path first, then spike path)  
- `#1` must cite at least one packet doc/rule id; else drop / unknown / promote-next (freeze one behavior in Approach or AC)  
- Reject causes not on the allowlist  

## Out of scope

| Leave | Where |
|---|---|
| Owned pack-rule DB productization | After honesty on `develop` |
| Fine-tuning the vendor model | Never this project’s first move |
| Slice D gather polish | E5 |
| Full UI | E6 |

## Acceptance criteria

1. **Do:** Feed a Hard-B-style reply (or live path) where `#1` is an allowlist cause with **no** Matching Docs / cite ids from the packet.  
   **Result:** CASE does **not** ship that `#1`. Result is unknown, or the next cite-backed row, per the frozen rule — never “icing with docs none.”

2. **Do:** Feed a reply where `#1` cites a doc id that **was** in the packet.  
   **Result:** That `#1` survives the gate.

3. **Do:** Feed a reply with a cause outside the candidate allowlist.  
   **Result:** That cause is dropped.

## Done when

Checks 1–3 pass on `develop`. Honesty path is why eng conversion exists. Then E5 (gather) and/or E6 (UI).
