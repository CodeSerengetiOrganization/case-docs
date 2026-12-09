# CASE rents one model generate call

**Eng cut:** E1  
**AC approve:** Kai before build  
**Split plan:** [`project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice A · [`13`](../../../../project-vector/notes/casepath/13-the-model-call-is-one-http-request.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| One HTTP generate; CASE owns the call | `LlmClient.generate(packet)` only |
| No Spring AI / LangChain4j for this path | Plain `RestClient` adapter |
| API key from env only | `GEMINI_API_KEY` — never in `application.properties` or git |
| Packet religion is not this cut | No `RankPacketBuilder`, no cite gather, no honesty gate |

## In scope

- `LlmClient` + `GeminiLlmClient` + properties (model, base URL, max tokens)  
- Unit test with stubbed HTTP (no live key required for CI)  
- Optional lab smoke that calls generate with a fixed string — not a product packet builder  

## Out of scope

| Leave | Where |
|---|---|
| Packet build from spike / DB | E2 |
| Rank API / lab rank-from-spike | E3 |
| Cite-or-drop post-generate gate | E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md) |
| UI | E6 |

## Acceptance criteria

1. **Do:** Call `LlmClient.generate` with a fixed test packet string through the Gemini adapter under test (HTTP stubbed or contract test).  
   **Result:** The client returns model text. Missing `GEMINI_API_KEY` on a live path refuses clearly. No key appears in git-tracked config.

2. **Do:** Inspect the cut for packet builder, solved-case gather, and post-generate cite gate.  
   **Result:** Those types are absent. Call sites depend on `LlmClient`, not the vendor class name outside the adapter.

## Done when

Checks pass on a PR into `develop`. Next cut is E2 (own the packet).
