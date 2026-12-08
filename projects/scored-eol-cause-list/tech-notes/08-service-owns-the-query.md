# Tech note — Service owns the query

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-11-23  
**Decided by:** Jonathan, with Vector Elon  

The model does not decide the SQL. The Spring Boot service owns every plant read.

This is not because the LLM is too weak. An LLM can invent SQL. That invent is unsafe on the floor. Query scope stays in Java on purpose.

Related: [07-cite-or-drop-model-reply.md](07-cite-or-drop-model-reply.md) · workshop [`07-packet-quality.md`](../../../../project-vector/notes/casepath/07-packet-quality.md) · Pack A scope in [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md).

## Cite

A **cite** is a pointer from one recommended check to one stored row id already in this packet.

Example: “Replace the pin” cites solved-case `id=42`, or rule `id=7`, or maintenance-log `id=15`. The page can show that row. Java checks the id was in this packet. No id → drop the check.

## Happy path packet

Do not feed the whole solved-case table to the model.

The service loads a thin packet: rows that match this case under a **scoped** query. The model ranks and cites from that packet, or returns unknown.

## Too tight vs too wide

| Failure | What happens |
|---|---|
| Forever-tight filter | Example: `station = current` only. Pack A shows this miss: EOL-2 empty while EOL-1 holds the humidity fix. |
| Whole-table dump | Poison. Model invents. Cite ids leave the real packet. |

Fix: **scoped load**, not one fixed tight key forever, and not the full store.

| Layer | Job |
|---|---|
| Java default | Match product / fail class / equipment identity when that is enough |
| Active rule | May widen scope (example: same fail + humidity, any EOL) |
| Packet | Only rows that survive that scoped load |
| Cite-or-drop | Still requires a row id from this packet |

A person writes or retires a rule. The service turns that rule into a controlled query. The LLM does not write the SQL.

## Empty packet (priority 1)

For the empty-store pack:

1. Create the new solved-case table(s) at minimum. Create rule and maintenance log tables when that pack needs them, or leave those query paths empty. Column draft: [03-01-solved-case-table-design-draft.md](../design/03-01-solved-case-table-design-draft.md).
2. Put no seed rows in those tables for this pack. Schema exists. Data stays empty.
3. Load the packet. Gate on **any** citable row, not solved case alone.
4. If zero citable rows → skip the model call → UI shows unknown → senior field engineer takes the case.
5. If something to cite → call the model → cite-or-drop still runs.

An open spike still hangs the case. That store already exists.

## Future chatbot — flexible query tools

Out of this release. Floor CASE v1 uses buttons and a service-built packet.

Later, a chatbot may call **allowlisted query tools**. That is not free SQL.

| Piece | Owner |
|---|---|
| Tool + SQL | Java. Fixed axes: product, station, rack, fixture, nest (one or many). |
| Which tool / which args | Chat agent may choose, inside that schema. |
| Cite-or-drop / no write | Still Java. Same walls as [07](07-cite-or-drop-model-reply.md). |

Workshop open point: [`06-plant-memory-and-live-checks.md`](../../../../project-vector/notes/casepath/06-plant-memory-and-live-checks.md) § Open — future chatbot.

Do not build that flexibility for priority 1. First prove empty packet → unknown.

## One line

Java owns SQL and scope. LLM reads the packet. Cite or drop. Chat tools later stay allowlisted.