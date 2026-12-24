# The top cause must cite packet evidence

Issue: [07-the-top-cause-must-cite-packet-evidence.md](../issues/07-the-top-cause-must-cite-packet-evidence.md)  
**Eng cut:** E4  
**Draft author:** Elon (structure only, 2026-12-19)  
**Status:** Draft. Jonathan fills the content.  
**AC approve:** Kai before build  
**Prototype source:**  
**Prototype notes:** [note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md) · [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)  
**Tech notes:** [07](../tech-notes/07-cite-or-drop-model-reply.md)  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Prior cut:** [06-01](06-01-rank-a-spike-end-to-end.md)
This is an engineering level functionality, prototype code does not have it. 
## Axioms

When backend received the response from rented LLM, check the cited solved_case against the cites gathered when building request.

The irreducible contract is:model text in, packet string in, checked rank out.

## Approach

After `generate`, `RankService.rank()` checks each ranked cause.
`RankPacketBuilder` gathers the packet evidence ids for this packet.
CASE checks Matching Docs on that ranked cause against those packet evidence ids.
A fake id is an id in Matching Docs that was not in this packet.
Matching Docs none means Matching Docs has no packet evidence id from this packet.

1. If every packet evidence id in Matching Docs is in this packet, CASE keeps the ranked cause.
2. If Matching Docs has some packet evidence ids from this packet and some fake ids, CASE keeps the ranked cause.
   CASE strips the fake ids from Matching Docs.
   CASE adds a warning in that ranked cause section.
   The warning lists the fake ids.
3. If Matching Docs has no packet evidence id from this packet, CASE drops the ranked cause.
4. If `#1` drops, CASE promotes the next ranked cause that has a packet evidence id from this packet.
5. If no ranked cause remains, CASE returns unknown.
   CASE asks a senior field engineer to take the case.
6. CASE returns HTTP 200.
## Delete from the prototype

NA
## Keep from the prototype
NA

## Reengineer for the engineering bar
NA

### Package and types

| Type | Role |
|---|---|
|  |  |

### Dependencies (already on develop from E0 / E1 / E2 / E3)

| Dependency | Use                  |
| ---------- | -------------------- |
| E3         | RankService is ready |

### Lab path

### Spike path

### Model reply shape

### Gate sequence

1. 
2. 
3. 

### Packet evidence check

### Allowlist check

### Promote and unknown

### Request and response

### Error responses

| Cause | Exception | Status | `message` |
| ----- | --------- | ------ | --------- |
|       |           |        |           |

## Test cases

| Test case | Test type | Setup | Result | AC |
|---|---|---|---|---|
|  |  |  |  | AC 1 |
|  |  |  |  | AC 2 |
|  |  |  |  | AC 3 |
|  |  |  |  | AC 4 |
|  |  |  |  | AC 5 |

## Files this cut adds or edits

| Action | What |
|---|---|
|  |  |

## Out of scope

| Leave | Where |
|---|---|
|  |  |

## Closed choices

## Open choices

## Done when
``` JSON
{
    "status": "ranked",
    "model_text": "1. **probe / pin icing**\n   - **Matching Docs:** Doc 1, Doc 2, Doc 3, Doc 4, Doc 5, Doc 6, Doc 7, Doc 8, Doc 9, Doc 10, Doc 11, Doc 12, Doc 13, Doc 14, Doc 15, Doc 16\n   - **Reason:** Historical cases show that switch-open and switch-close phenomena on these fixtures are directly caused by probe / pin icing, which is further supported by the high humidity (up to 82 RH) recorded at the work center on the day of the spike.\n\n2. **pin head rusting**\n   - **Matching Docs:** Doc 32, Doc 33, Doc 34, Doc 35\n   - **Reason:** Historical cases associate pin head rusting with switch failure phenomena, though with weaker alignment to the specific switch-open and switch-close mix and high humidity conditions present in this open spike.\n\n3. **relay life / replace relay board**\n   - **Matching Docs:** (None)\n   - **Reason:** There is no supporting documentation or historical evidence in the packet linking this cause to the current spike.\n\n4. **unknown**\n   - **Matching Docs:** (None)\n   - **Reason:** Used as a fallback since evidence for other causes is not entirely exclusive or weak outside of historical matches."
}
```