# CASE puts pack rules in the rank packet

**Eng cut:** last in the current sequence  
**AC approve:** Kai approves these AC before build.  
**Depends on:** E4 and [Issue 08](08-the-model-returns-a-structured-rank-reply.md). After E4, CASE checks packet evidence on the rank reply. [AI] After Issue 08, the model returns a structured reply.  
**Tech note:** [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md) · [07-cite-or-drop-model-reply.md](../tech-notes/07-cite-or-drop-model-reply.md)  
**Prior cut:** [07-the-top-cause-must-cite-packet-evidence.md](07-the-top-cause-must-cite-packet-evidence.md)

A pack rule is CASE-owned plant procedure text. A rule id is the id of that pack rule.  
Example pack rule: heavy RH, prefer icing.  
Packet evidence is a solved case cite id from this packet, or a rule id from this packet.  
Matching Docs is the packet evidence list under a ranked cause.

This cut puts pack rules in the rank packet. The model can cite a rule id from this packet.  

Issue 07 does not deliver pack rules. After E4, this packet has solved case cites only.

[AI] Issue 08 owns the format of the model reply. This cut does not add a reply format rule.

## Lessons from E4 code delivery (keep these rules)

| Lesson | Apply here |
| --- | --- |
| The packet writes solved case cite headers as `Doc <id>:`. | Keep that packet header. This cut does not rename solved case cite headers. |
| Prompt text is not the wall. Java is the wall. | Keep the E4 Java check. A pack rule in the packet does not replace that check. |
| Soft Task text did not stop a no-doc `#1` in the prototype. | [AI] Do not count a pack rule in the packet as proof that cites are real. |

## In scope

- CASE puts pack rules in this rank packet. Each pack rule has a rule id.
- The model can cite a rule id from this packet. A cited rule id is packet evidence.
- CASE keeps the E4 Java packet-evidence check on the spike path.
- This cut keeps the lab path. The lab path can load the same packet files. The lab reply stays raw model text unless a later cut adds the Java check there.

## Out of scope

| Leave | Where |
| --- | --- |
| Java packet-evidence check, promote, fake-id strip, and unknown reply. | [Issue 07](07-the-top-cause-must-cite-packet-evidence.md) |
| CASE drops a cause that is not on the allowlist. | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| [AI] The format of the model reply. | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| CASE does not fine-tune the vendor model in this cut. | This project does not start with a fine-tune. |
| Solved case cite gather by fail family and by station. | E5 |
| Operator screen. | E6 |
| Java packet-evidence check on the lab path. | Later cut, if the lab path must ship checked text. |

## Open choices

Kai does not approve AC until Jonathan freezes these choices.

1. **Pack rule text and rule id.** Freeze the first pack rule sentences and the rule id form. The example `heavy RH, prefer icing` is not frozen plant text. Name who signs that plant text. [AI] The Issue 08 schema must accept the rule id form.
2. **Packet section for pack rules.** Name where pack rules sit in the 4a section order. Do not invent a new order without a written choice.

## Acceptance criteria

Kai approves these checks before build. These drafts wait on the open choices above.

**AC 1**  
**Do:** Build a rank packet for an open spike.  
**Result:** The packet contains each pack rule and each rule id that this cut owns.

**AC 2**  
**Do:** Give CASE a model reply where `#1` cites a rule id from this packet.  
**Result:** CASE keeps `#1`. The E4 Java check treats that rule id as packet evidence.

**AC 3**  
**Do:** Give CASE a model reply where Matching Docs cites an id that is not in this packet.  
**Result:** The E4 Java check still runs. CASE drops that ranked cause, or strips that fake id, under the Issue 07 rules.

**AC 4**  
**Do:** Build a rank packet and rank the spike after this cut.  
**Result:** Solved case cite headers in the packet stay `Doc <id>:`. This cut does not skip the E4 Java check on the spike path.

## Done when

[AI] Checks 1–4 pass on `develop`. This issue is the last one in the current sequence.
