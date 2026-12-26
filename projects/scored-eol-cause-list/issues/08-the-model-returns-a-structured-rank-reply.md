# The model returns a structured rank reply

**Eng cut:** the next cut after E4, before E6  
**Status:** Stub. The allowlist part came from the old Issue 09. Jonathan writes the rest of the scope and the AC.  
**AC approve:** Kai approves these AC before build.  
**Depends on:** E4. After E4, CASE checks packet evidence on the rank reply.  
**Tech note:** [14-temporary-reply-shapes-that-pass-the-packet-evidence-check.md](../tech-notes/14-temporary-reply-shapes-that-pass-the-packet-evidence-check.md)

[AI] A structured reply is a JSON reply that follows a schema. The schema is a setting in the model API request. Today the model returns free text, and Java must guess where each cause starts and which numbers are doc ids.

[AI] This cut asks the model for a structured reply. CASE reads the causes and the doc ids as data.

The allowlist is the candidate cause list in the packet. CASE ranks only causes on that list.

This check is separate from packet evidence. Packet evidence asks whether a ranked cause cites an id from this packet. The allowlist asks whether the cause name is on the candidate list.

## Lessons from E4 (keep these rules)

| Lesson | Apply here |
| --- | --- |
| [AI] The model can write the same answer in many text shapes. In the E4 test, CASE handled 1 of 12 shapes correctly. | CASE sends a schema with the request. CASE does not parse free text. |
| [AI] Task text asks for a format. The model can ignore Task text. | CASE sends the format as an API setting. The Task text still tells the model what to decide. |
| [AI] E4 assumes that the reply shape is stable. Rows 1 to 11 in [note 14](../tech-notes/14-temporary-reply-shapes-that-pass-the-packet-evidence-check.md) stay open after E4. Rows 1 to 5 can ship a fake id. | CASE does not ship any part of a reply that it cannot read. Test this rule in this cut. |
| [AI] A schema can limit doc ids to the ids in this packet (`enum`). | CASE builds that list from `packetEvidenceIds` for each packet. |
| [AI] A schema controls the form of the reply, not the truth. | CASE keeps the Java packet-evidence check from E4. |
| [AI] A schema can limit cause names to the names in `packet/candidates.txt` (`enum`). | CASE sends that list in the schema. Java still drops a cause that is not on the allowlist. |

## Lessons from the prototype (keep these rules)

| Lesson | Apply here | Status on `develop` |
|--------|------------|---------------------|
| CASE ranks only causes on the allowlist. The allowlist is the candidate cause list in the packet. | CASE rejects a cause that is not on the allowlist. CASE drops that cause. | Partial. PR #10 put the allowlist in `packet/candidates.txt`. Owned code does not drop a cause after generate. |

## First step

[AI] Make one real call with `gemini-3.5-flash-lite`, a full packet, and the schema. Gemini can reject a long `enum` list with HTTP 400. Write the design after that call.

## In scope

- CASE rejects a cause that is not on the allowlist.
- CASE drops that cause.
- This cut keeps the lab path and the spike path.

Jonathan writes the structured reply lines.

## Out of scope

| Leave | Where |
|---|---|
| Packet evidence check, promote, and unknown | [Issue 07](07-the-top-cause-must-cite-packet-evidence.md) |
| Solved case cite gather by fail family and by station. | E5 |
| Operator screen. | E6 |
| [AI] CASE does not put pack rules in this packet. | [Issue 13](13-case-puts-pack-rules-in-the-rank-packet.md) |

Jonathan reviews this table for the structured reply.

## Closed choices

Jonathan decided these choices on 2026-12-26.

1. [AI] **Allowlist:** This cut owns the allowlist check. The old Issue 09 is deprecated.
2. [AI] **Reply format:** This cut owns the format of the model reply. [Issue 13](13-case-puts-pack-rules-in-the-rank-packet.md) keeps the pack rules only.

## Open choices

Jonathan decides these choices.

1. [AI] **Reply contract:** Does the spike path return a `causes` list in place of `model_text`, or does CASE build `model_text` from the checked data?
2. [AI] **JSON that CASE cannot read:** Does CASE return the unknown reply?
3. [AI] **Dropped `#1`:** If CASE drops `#1` because its name is not on the allowlist, does CASE promote the next cause, as it does in E4?

## Acceptance criteria

Kai approves these checks before build. Jonathan writes the AC for the structured reply.

**AC 1**  
**Do:** Give CASE a model reply with a cause that is not on the candidate allowlist.  
**Result:** CASE drops that cause.
