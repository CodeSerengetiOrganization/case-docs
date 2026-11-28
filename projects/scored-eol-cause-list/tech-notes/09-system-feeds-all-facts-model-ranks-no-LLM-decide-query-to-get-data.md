# Tech note — System feeds facts; model ranks

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-11-26  
**Decided by:** Jonathan, with Vector Elon  

Do not let the LLM decide whether to fetch humidity (or other plant facts) through tools in this slice. The service builds a **complete, rule-driven packet**. The model ranks causes from that packet.

Related: [08-service-owns-the-query.md](08-service-owns-the-query.md) · [07-cite-or-drop-model-reply.md](07-cite-or-drop-model-reply.md) · humidity consumer [03-02-line-humidity-log-design-draft.md](../design/03-02-line-humidity-log-design-draft.md) · Pack A in [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md).

Issue 04 owns the model call. Issue 05 owns the score. This note freezes **who chooses the facts**.

---

## Two paths

| Path | Who decides humidity is needed | Failure mode |
|---|---|---|
| **Prefetch (chosen)** | Pack / plant rule in Java | Packet is larger. Model may ignore a fact. |
| **Tool call when the model asks** | The model | Model skips humidity → wrong cause. Extra round trips. Same spike scores differently across runs. |

---

## Why prefetch for this CASE slice

1. **Humidity is not optional trivia for Pack A.** Cross-station humidity / icing / rusting is a named plant rule. If the rule needs Work Center RH, the system supplies RH. Do not outsource “is humidity relevant?” to a model that does not own plant truth.

2. **The score needs a fixed input.** Issue 05 asks whether the held-out true cause sits at the top. If run A got humidity and run B did not because the model did not ask, you are not scoring the same agent. Prefetch keeps the packet **comparable**.

3. **Tool choice is itself a model error.** A silent skip looks smart. It is a missing join.

4. **Cost order.** One humidity query is cheap. An agent loop that may call tools wrong, retry, and still miss the fact burns debug time.

---

## Division of labor

| Layer | Job |
|---|---|
| Java / pack rule | Decide which facts belong in this packet (fails, solved cases, humidity when the rule needs it, …) |
| Packet | Complete for that rule. Scoped, not the whole store ([08](08-service-owns-the-query.md)) |
| Model | Rank / cite from the packet, or unknown |
| Cite-or-drop | Still drop invents ([07](07-cite-or-drop-model-reply.md)) |

**Short rule:** system decides the facts; model ranks causes from those facts.

---

## When tool-fetch is the right cut later

Large messy corpora. Optional expensive sources. Open investigation with **no** known pack rule.

Not this slice: Pack A already knows Work Center RH matters.

Thin the packet or add tools for unknown side paths only after the held-out ranking works with a complete, rule-driven packet.

---

## Neighbor products (public signal)

Public material only. Nobody publishes “dump every table” vs “LLM always decides.” Serious neighbors run a **hybrid**. Confidence varies.

| Neighbor | What they publicly lean on | Prefetch / system context | LLM decides to fetch (tools) | Confidence |
|---|---|---|---|---|
| **Palantir AIP** | Ontology + Chatbot/Agent Studio | **Yes — first-class.** “Retrieval context” injects Ontology objects / docs / function output **on every message**. Docs: simple, fast, recommended for most cases. System decides; model does not. | **Yes — second layer.** Object query, functions, actions when the agent needs more or must act. | **High** (docs) |
| **Starbucks Deep Brew** | Classic Deep Brew = ML platform (recsys, drive-through), not ChatGPT. Newer: GenAI **Grounding Engine** (RAG, cache, orchestration) + store-ops agents | **Yes — grounding / RAG / business-rule filters** before answer | **Yes — evolving** single-agent → multi-tool; they eval “right tool, right time” | **Medium** (talks / LinkedIn / PM interviews; not a public architecture bible) |
| **Anduril Lattice** | **Entity ontology + taskable agents** | Not an LLM product in the public SDK. Agents get **assigned tasks** and entity state from Lattice — system/tasking owns the context | “Agent” here = asset that executes tasks, **not** “LLM picks SQL.” LLM may sit in tenant apps; Lattice itself is COP + tasking | **High on Lattice; low on their LLM stack** (not public) |
| **Tesla** | Factory SI agents + enterprise-agent talks (structure / SoT hierarchy) | **Yes — context assembly / retrieval / semantic SoT first**; job posts: harness = tools + retrieval + context + guardrails | **Yes — tools** to act on manufacturing data; still stress **authoritative SoT**, not free-form fetch | **Medium** (jobs + conference talk; MOS itself is not LLM) |
| **SpaceX** | Applied AI / propulsion tooling jobs | **Yes — RAG / advanced retrieval** called out next to agents | **Yes — agentic workflows, tool use, MCP, multi-agent**; heavy **eval** for flight-critical trust | **Medium** (job postings; no public plant-LLM blueprint) |

### What “Confidence” means in that table

**Confidence** = how sure we are that the **public description is accurate**. It is **not** a score of how good their product is.

| Value | Meaning |
|---|---|
| **High** | Primary docs / SDK say it outright (example: Palantir retrieval context). |
| **Medium** | Jobs, talks, LinkedIn — direction clear; internals not fully published. |
| **High on X; low on Y** | One part is documented; another (example: Anduril’s LLM stack) is mostly opaque. |

Do not read the column as “Palantir is better than Tesla.” Read it as **evidence quality of this summary**.

### What this means for CASE

1. **Palantir is the clearest twin of this cut:** deterministic **must-have context** first; tools for **optional / large / exploratory** next. That is how their enterprise agent product is built — not anti-modern LLM.
2. **Deep Brew / Tesla / SpaceX** public GenAI work is the same shape: **grounded packet + tools**, not tools-only.
3. **Anduril** public Lattice is the wrong analogy for “LLM fetches humidity.” Steal **ontology / structured COP** discipline, not a ChatGPT tool loop.
4. Nobody serious markets “feed the whole warehouse every time.” They **scope** context. Humidity in Pack A is a **must-have scoped fact**, not a historian dump.

Neighbors are not picking open tool freedom for plant truth. They **system-feed the facts the workflow requires**, then let the model rank / act / optionally query more under governance. That is what this note locks for CASE.

---

## Out of scope

- Building an agent tool loop for humidity in issue 03 / 04 now.
- Letting the model invent SQL or pick arbitrary MES tables (see [08](08-service-owns-the-query.md)).
- Dumping the whole humidity historian into every call — scoped load still applies.
