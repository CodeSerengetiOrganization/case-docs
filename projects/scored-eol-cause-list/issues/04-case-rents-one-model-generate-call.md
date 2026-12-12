# CASE rents one model generate call

**Eng cut:** E1  
**AC approve:** Kai before build  
**AC status:** Kai approved 2026-12-11 (see design review notes in chat). Build may start after the AC 7 lab-profile line below is kept in the PR test.  
**Design:** [04-01-rent-one-model-generate-call.md](../design/04-01-rent-one-model-generate-call.md)  
**Split plan:** [`project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Proto:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice A · [`13`](../../../../project-vector/notes/casepath/13-the-model-call-is-one-http-request.md)

## Proto lessons (do not zigzag)

| Lesson | Apply here |
|---|---|
| One HTTP generate; CASE owns the call | `LlmClient.generate(packet)` only |
| No Spring AI / LangChain4j for this path | Plain `RestClient` adapter |
| API key from env only | `GEMINI_API_KEY` — never in `application.properties` or git |
| Packet religion is not this cut | No `RankPacketBuilder`, no cite gather, no honesty gate |
| Golden mock packet stays for this cut | Load `lab/4a-icing-20261124-packet.txt` and send that text to `generate`. Scrub packet-bound ids and humidity tags per [03-07](../design/03-07-eng-packet-bound-seed-naming.md). Database packet build stays E2. |
| Owned instruction files stay | Copy `packet/preamble.txt`, `candidates.txt`, and `task.txt`. E2 loads them later. |

## In scope

- `LlmClient` + `GeminiLlmClient` + properties (model, base URL, max tokens)  
- Unit test with stubbed HTTP. CI receives no `GEMINI_API_KEY`.  
- CI runs the minimum test set below. Live model calls stay on a developer machine.  
- Golden mock packet file `lab/4a-icing-20261124-packet.txt`  
- Owned instruction files `packet/preamble.txt`, `packet/candidates.txt`, `packet/task.txt`  
- Lab smoke `POST /lab/llm/rank-from-file` (optional `packet` query under `lab/*.txt`; default = golden) that calls `generate`  
- Automated check that returned model text contains the string `Reason`  
- Manual check on the live lab reply that the top cause Reason explains the root cause  

## Out of scope

| Leave | Where |
|---|---|
| Packet build from spike / DB | E2 |
| Rank API / lab rank-from-spike | E3 |
| Cite-or-drop post-generate gate | E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md) |
| UI | E6 |
| Dirty `*-rust-heavy*` as eng default / merged product fixture | Prototype museum. Local lab may load any `lab/*.txt` for experiments. |
| Live Gemini call in CI | Lab only. CI has no `GEMINI_API_KEY`. |
| Manual Reason review in CI | Reviewer on the live lab call |

## Acceptance criteria

Kai approves these checks before build. Each pull request maps every check to a test, or says that a reviewer does it.

CI receives no `GEMINI_API_KEY`. Checks 1–7 are the minimum CI set. Check 8 is the live lab check. CI does not run check 8.

1. **Do:** Start the app context with `GEMINI_API_KEY` unset.  
   **Result:** The context loads.

2. **Do:** Load `lab/4a-icing-20261124-packet.txt`. Call `LlmClient.generate` with that packet text through the Gemini adapter under test (HTTP stubbed). The stub returns ranked text that contains the string `Reason`.  
   **Result:** The client returns the stubbed model text. That text contains the string `Reason`. The stub receives one `POST`. The path contains the configured model and `generateContent`. The header `x-goog-api-key` carries the fake key. The body text equals the golden packet text. The body `maxOutputTokens` equals the property.

3. **Do:** Call `generate` with `GEMINI_API_KEY` missing or blank.  
   **Result:** The adapter refuses clearly. The message names `GEMINI_API_KEY`. The adapter sends no HTTP request. The lab smoke maps that refuse to HTTP 503.

4. **Do:** Inspect git-tracked config under `case-api`.  
   **Result:** No API key appears. No `case.gemini.api-key` appears.

5. **Do:** Inspect the cut for `RankPacketBuilder`, solved-case gather used as packet cites, and a post-generate cite gate.  
   **Result:** Those types are absent. Call sites depend on `LlmClient`, not the vendor class name outside the adapter.

6. **Do:** Inspect `src/main/resources/lab/` and `src/main/resources/packet/`. Check the golden packet body against the [03-07](../design/03-07-eng-packet-bound-seed-naming.md) rewrite.  
   **Result:** The golden mock packet file is present. `preamble.txt`, `candidates.txt`, and `task.txt` are present and non-blank. `task.txt` contains `{wo}` and asks for a Reason. The golden file Task asks for Matching Docs and a Reason and uses `WO-BCM-20261124`. Known-bad cue tokens are absent: `WO-ICING`, `SC-ICE-`, `SC-RUST-`, `EOL-COLD-`, `EOL-HOT-`, `FIXTURE-HOT-RUST`, `(heavy)`. Scrubbed work order `WO-BCM-20261124` is present. Candidate allowlist lines may keep plant cause names (`probe / pin icing`, and the rest).

7. **Do:** Enable Spring profile `lab`. Call the lab smoke with `LlmClient` mocked to return ranked text that contains the string `Reason`.  
   **Result:** The smoke loads the golden packet text and passes it to `generate`. Response `modelText` contains the string `Reason`. A mocked reply with no `Reason` fails this automated check. Without profile `lab`, the controller bean is absent and this check cannot run.

8. **Do:** Run the live lab call `POST /lab/llm/rank-from-file` with a real `GEMINI_API_KEY` on a developer machine. CI does not run this call. A reviewer reads the returned `modelText`.  
   **Result:** `modelText` contains the string `Reason`. The reviewer records yes or no: the top ranked cause has a Reason that explains the root cause. A live reply with no `Reason` fails this check. The lab path still returns HTTP 200 with the model text so the reviewer can read it. This manual check does not become a CI assertion. Cite-or-drop stays E4.

Parser checks for Gemini error, `MAX_TOKENS`, and empty text may run in CI. They are extra. They are not part of the minimum CI set.

## Done when

CI checks 1–7 pass on a PR into `develop`. Check 8 is recorded from the developer live call. Next cut is E2 (own the packet).
