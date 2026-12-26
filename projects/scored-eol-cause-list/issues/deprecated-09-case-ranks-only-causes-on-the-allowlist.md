# CASE ranks only causes on the allowlist

**Deprecated on 2026-12-26.** [Issue 08](08-the-model-returns-a-structured-rank-reply.md) owns this check now. Do not build from this file.

**Eng cut:** after E4  
**AC approve:** Kai approves these AC before build.  
**Depends on:** E4. After E4, CASE checks packet evidence on the rank reply.  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Tech note:** [07-cite-or-drop-model-reply.md](../tech-notes/07-cite-or-drop-model-reply.md)

The allowlist is the candidate cause list in the packet. CASE ranks only causes on that list.

This check is separate from packet evidence. Packet evidence asks whether a ranked cause cites an id from this packet. The allowlist asks whether the cause name is on the candidate list.

## Lessons from the prototype (keep these rules)

| Lesson | Apply here | Status on `develop` |
|--------|------------|---------------------|
| CASE ranks only causes on the allowlist. The allowlist is the candidate cause list in the packet. | CASE rejects a cause that is not on the allowlist. CASE drops that cause. | Partial. PR #10 put the allowlist in `packet/candidates.txt`. Owned code does not drop a cause after generate. |

## In scope

- CASE rejects a cause that is not on the allowlist.
- CASE drops that cause.
- This cut keeps the lab path and the spike path.

## Out of scope

| Leave | Where |
|---|---|
| Packet evidence check, promote, and unknown | Issue 07 |
| Solved case cite gather by fail family and by station. | E5 |
| Operator screen. | E6 |

## Acceptance criteria

Kai approves these checks before build.

**AC 1**  
**Do:** Give CASE a model reply with a cause that is not on the candidate allowlist.  
**Result:** CASE drops that cause.

## Done when

Check 1 passes on `develop`. Then open E5 for solved case cite gather, or open E6 for the operator screen, or open both.
