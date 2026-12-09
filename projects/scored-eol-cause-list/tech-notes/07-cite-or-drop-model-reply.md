# Tech note — Backend will cite or drop the model reply

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-11-22  
**Decided by:** Jonathan, with Vector Elon  

Do not trust the LLM to stay inside plant truth. The Java service is the wall.

The model has general knowledge. It can invent a check when the store is empty. That invent must never reach the page.

Workshop background: [`07-packet-quality.md`](../../../../project-vector/notes/casepath/07-packet-quality.md) · [`06-plant-memory-and-live-checks.md`](../../../../project-vector/notes/casepath/06-plant-memory-and-live-checks.md) · empty-store pack in [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md). Packet load and SQL ownership: [08-service-owns-the-query.md](08-service-owns-the-query.md).

Eng cut **E4** owns the first ship of this wall: [07-the-top-cause-must-cite-packet-evidence.md](../issues/07-the-top-cause-must-cite-packet-evidence.md).  
Dirty-lab proof (Hard B, no-doc `#1`): [`project-vector` note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md) · decision [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md).  
Prompt text is not the wall. Java is the wall. This note freezes how the reply is checked.

## What the model may return

The model returns one of these shapes.


| Shape      | Content                                                    |
| ---------- | ---------------------------------------------------------- |
| Short list | One or more allowed checks. Each check has a cited row id. |
| Unknown    | No check. The page shows unknown. A senior takes the case. |


An allowed check is one of the six: retest the unit, swap the rack, swap the fixture, replace the pin, replace the relay board, open the wire.

The cited row is a row id that was in **this** packet. The cite can be a solved case, a rule, a maintenance log line, or another citable line the service already loaded. The model does not return every solved case in the store. It returns only the checks for the page, each with the row it used.

## What the model must not return


| Bad reply                             | Service action  |
| ------------------------------------- | --------------- |
| A check with no cite                  | Drop that check |
| A cite id that was not in this packet | Drop that check |
| A check outside the six               | Drop that check |
| General knowledge with no plant row   | Drop that check |
| A write, a delete, or a SQL string    | Drop the reply  |


If no check survives, the page shows unknown.

## Service walls

1. **Packet first.** The service loads the matching rows. The model reads that packet. An empty packet is allowed. Empty is safe.
2. **No write tools.** The model does not write the database. Marks and imports go through Spring Boot APIs.
3. **Cite or drop.** Every check on the page must point at a row id from this packet. No cite → drop.
4. **Allowlist only.** Only the six checks, or unknown.
5. **Buttons for the mark.** The engineer confirms or denies a named check. That mark is the plant record.

Prompt text can ask for unknown. Prompt text is not the wall. Java is the wall.

## Empty solved-case store

When the solved-case store has no matching row, the model must not invent a list from general knowledge.

A written rule plus a live fact can still put a check on the list. That check still needs a cite to the rule or the fact line in the packet.

When no rule and no other citable row match, the answer is unknown. The page shows unknown. A senior takes the case.

## One line

LLM proposes. Service validates. Cite or drop. No cite → unknown.