# The top cause must cite packet evidence

**Eng cut:** E4  
**AC approve:** Kai approves these AC before build.  
**Depends on:** E3. After E3, CASE returns the raw rank text.  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Prototype decision:** [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md) · dirty lab [note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md)  
**Tech note:** [07-cite-or-drop-model-reply.md](../tech-notes/07-cite-or-drop-model-reply.md)

A solved case cite is a `solved_case` row that CASE put in this packet. Packet evidence is a solved case cite id from this packet. Matching Docs is the packet evidence list under a ranked cause. A fake id is an id in Matching Docs that was not in this packet.

A wet day with zero icing cites is the dirty lab case in [note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md). The packet still has rust solved case cites. The model still ranked icing as `#1` with Matching Docs none.

## Lessons from the prototype (keep these rules)

Checked against `develop` after [PR #14](https://github.com/CodeSerengetiOrganization/case/pull/14) (E3, merged 2026-12-18). `RankService` calls `generate` and returns the raw model text.

| Lesson                                                                                                                                                                                             | Apply here                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Status on `develop`                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| A wet day with zero icing cites still has rust solved case cites in the packet. The model still ranked icing as `#1`. Matching Docs was none. Matching Docs is the packet evidence list under a ranked cause. | CASE runs a Java check on the model text after generate. This cut gates the spike path. The spike path ranks from a spike id. This cut keeps the lab path. This cut does not add the Java check to the lab path. The Task text does not replace that check. | Open. PR #14 returns the raw model text. A wet-day packet with zero icing cites still has rust solved case cites, so CASE still calls the model. |
| The Task asked for docs only. The model still ranked a cause with no docs.                                                                                                                         | Keep the Task. CASE enforces the packet evidence rule in owned code after generate on the spike path. This cut keeps the lab path and does not add the check there.                                                                                                                                                                                                                                                              | Partial. PR #10 put `packet/task.txt` with Docs only. Owned code still returns the raw text.                              |
| Name scrub removed cause names from packet ids. The model still wrote some rows with no docs.                                                                                                      | CASE still runs the Java check after the scrub on the spike path. This cut keeps the lab path and does not add the check there.                                                                                                                                                                                                                                                                                                  | Partial. PR #12 writes scrubbed solved case cite headers as `Doc <id>:`. Owned code still returns the raw text.           |
| Option 1: `#1` uses packet evidence only. The model must not use general knowledge as the reason for `#1`. Packet evidence is a solved case cite id that CASE put in this packet.     | `#1` must cite at least one packet evidence id from this packet. See [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md).                                                                                                                                                                                                                                                                                          | Open. PR #14 ships the model reply as plant output.                                                                       |
| A packet evidence id must exist in this packet.                                                                                                                                                    | `#1` must cite at least one packet evidence id from this packet. If the packet evidence id is not in this packet, CASE drops that ranked cause. If `#1` has no packet evidence and `#2` has packet evidence, CASE promotes that next ranked cause. If no ranked cause has packet evidence, CASE returns unknown and asks a senior field engineer to take the case. CASE does not list the candidate causes on that unknown reply. See [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md). | Open. No Java class reads Matching Docs after generate.                                                                   |
| CASE ranks only causes on the allowlist. The allowlist is the candidate cause list in the packet.                                                                                                  | Issue 08 owns this check. CASE rejects a cause that is not on the allowlist. CASE drops that cause.                                                                                                                                                                                                                                                                                                                                                                    | Partial. PR #10 put the allowlist in `packet/candidates.txt`. Owned code does not drop a cause after generate.            |
| If CASE ships the operator screen before this check, the screen shows an unchecked list.                                                                                                           | E6 waits until this cut is on `develop`. This cut has no operator-screen work.                                                                                                                                                                                                                                                                                                                                                                                          | Held. `case-ui` has no rank call. This check is still open, so E6 still waits.                                            |

## In scope

- CASE runs a Java check on the model text after generate. This cut gates the spike path. The spike path is `POST /apis/spikes/{spikeId}/rankings`. CASE ranks from a spike id.
- This cut keeps the lab path. The lab path is `POST /lab/llm/rank-from-file`. CASE ranks from a packet file. This cut does not add the Java check to the lab path. The lab reply is not plant output.
- `#1` must cite at least one packet evidence id from this packet.
- If `#1` has no packet evidence and `#2` has packet evidence, that next ranked cause becomes `#1` in `model_text`.
- If no ranked cause has packet evidence, `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.` HTTP is 200.
- CASE does not list the candidate causes on that unknown reply. The candidate list stays in the packet.

## Out of scope

| Leave | Where |
|---|---|
| CASE does not put pack rules in this packet. | [Issue 13](13-case-puts-pack-rules-in-the-rank-packet.md) |
| CASE does not freeze the Matching Docs cite shape in the Task. | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| CASE does not protect against reply shapes that differ from the live reply. This cut assumes that the reply shape is stable. A different shape can ship a fake id. See [note 14](../tech-notes/14-temporary-reply-shapes-that-pass-the-packet-evidence-check.md). | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| CASE does not ask the model for a structured reply (JSON with a schema) in this cut. | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| CASE does not fine-tune the vendor model in this cut. | This project does not start with a fine-tune. |
| CASE drops a cause that is not on the allowlist. | [Issue 08](08-the-model-returns-a-structured-rank-reply.md) |
| Solved case cite gather by fail family and by station. | E5 |
| Operator screen. | E6 |
| Java packet-evidence check on the lab path. | Later cut, if the lab path must ship checked text. |
| CASE does not log the fake-id warning in this cut. | Later cut. |

## Acceptance criteria

Kai approves these checks before build.

**AC 1**  
**Do:** Give CASE a model reply where `#1` and `#2` both cite solved case cite ids from this packet.  
**Result:** `model_text` contains both `#1` and `#2`.

**AC 2**  
**Do:** Give CASE a model reply for a wet day with zero icing cites. This packet still has rust solved case cites. In that reply, `#1` has Matching Docs none. `#2` cites a packet evidence id from this packet.  
**Result:** CASE does not ship icing as `#1`. The next ranked cause becomes `#1` in `model_text`. CASE never ships `#1` with Matching Docs none.

**AC 3**  
**Do:** Give CASE a model reply where every ranked cause has Matching Docs none.  
**Result:** `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.` CASE does not list the candidate causes. HTTP is 200.

**AC 4**  
**Do:** Give CASE a model reply where `#1` cites only fake ids. `#2` cites a solved case cite id from this packet.  
**Result:** CASE drops `#1`. The next ranked cause becomes `#1` in `model_text`. CASE does not ship a fake id. CASE returns HTTP 200.

**AC 5**  
**Do:** Give CASE a model reply where `#1` cites one packet evidence id and one fake id.  
**Result:** CASE keeps `#1`. Matching Docs on `#1` keeps the packet evidence id. CASE strips the fake id. CASE adds the warning under `#1`. CASE returns HTTP 200.

## Done when

Checks 1–5 pass on `develop`. This honesty check is why CASE converts the prototype. Then open issue 08 for the structured reply and the allowlist check.
