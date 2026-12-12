# Rent one model generate call

Issue: [04-case-rents-one-model-generate-call.md](../issues/04-case-rents-one-model-generate-call.md)  
**Eng cut:** E1  
**Draft author:** Elon (2026-12-10)  
**AC approve:** Kai before build  
**Proto source:** `case` branch `feature/03-prototype-solved-case` · `com.case_api.llm`  
**Proto notes:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice A · [`13`](../../../../project-vector/notes/casepath/13-the-model-call-is-one-http-request.md)  
**Split plan:** [`22`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)

**Status:** Kai AC approved 2026-12-11. A pull request may implement this cut from this file.

CASE owns the generate call. The plant rents the model. One packet string goes in. One model text comes out. This cut stops there.

---

## Axioms

1. The rented model is one HTTP `POST` to Gemini `generateContent`.
2. CASE owns that call. Call sites depend on `LlmClient`.
3. The API key lives in the process environment `GEMINI_API_KEY`.
4. Git-tracked config may name the model, the base URL, and the max output tokens.
5. CI proves generate with stubbed HTTP. CI receives no `GEMINI_API_KEY`. CI runs the minimum test set in this file.
6. Packet build from the database belongs to E2. This cut loads the golden mock packet file and sends that text to `generate`.
7. Cite gather, rank-from-spike, cite gate, and UI belong to later cuts.

The irreducible contract is: packet string in → `LlmClient.generate` → model text out. On the AC / CI path the packet string is the scrubbed golden mock packet file. The lab smoke may load another `lab/*.txt` for experiments.

---

## Delete from the prototype

The prototype mixed the rent with rank wires, dirty packet experiments, and parser-only tests. E1 keeps the rent and the golden mock packet file.

| Prototype piece                                     | Why E1 leaves it                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------- |
| `LabLlmController` `rank-from-spike`                | Spike → packet → generate is E3.                                                |
| Dirty `lab/*-rust-heavy*.txt` as eng default fixture | Do not merge as the product / AC golden. Local lab may still load any `lab/*.txt` to verify ideas. |
| `lab/4a-run-gemini.sh`                              | Issue 01 shell lesson. CASE generate lives in Java.                             |
| `RankPacketBuilder`                                 | E2 builds the packet from the database and loads the three `packet/` files.     |
| Cite-or-drop after generate                         | E4.                                                                             |
| Spring AI, LangChain, LangChain4j                   | Note 13. Plain `RestClient`.                                                    |
| Parser-only `GeminiLlmClientTest` as the only proof | Issue AC 2 needs `generate` through the adapter with stubbed HTTP.              |
| `System.getenv` inside `generate` with no test seam | CI cannot set a process env key from Java. The happy path never ran under test. |

If a later add-back is under about 10 percent of this list, the delete was enough.

---

## Keep from the prototype

These ideas survived contact with the lab.

| Keep                                                                                           | Proto proof                                                                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `LlmClient.generate(String packet)`                                                            | Port. Packet in. Model text out.                                                                                                               |
| `GeminiLlmClient` as the only Gemini adapter                                                   | `POST` with Spring `RestClient`.                                                                                                               |
| Properties `case.gemini.model`, `case.gemini.base-url`, `case.gemini.max-output-tokens`        | Defaults: `gemini-3.5-flash-lite`, `https://generativelanguage.googleapis.com/v1beta`, `2048`.                                                 |
| Key header `x-goog-api-key`                                                                    | Key stays off the URL.                                                                                                                         |
| Body: `contents[0].parts[0].text` = packet, `generationConfig.maxOutputTokens` from properties | One generate body.                                                                                                                             |
| URI `/models/{model}:generateContent` under the base URL                                       | One HTTP round trip.                                                                                                                           |
| Connect timeout 10 seconds. Read timeout 60 seconds.                                           | Prototype `GeminiLlmClient` constructor.                                                                                                       |
| Missing or blank key → `IllegalStateException` that names `GEMINI_API_KEY`                     | Refuse before HTTP.                                                                                                                            |
| Blank packet → `IllegalArgumentException`                                                      | Adapter hygiene.                                                                                                                               |
| Empty body, Gemini `error` object, no `candidates[0]`, no text parts → `IllegalStateException` | Fail closed.                                                                                                                                   |
| `finishReason` `MAX_TOKENS` → `IllegalStateException` that includes the partial text           | Flash-Lite cut mid-sentence is a failed generate.                                                                                              |
| Concatenate non-blank `parts[].text` from `candidates[0]`                                      | Model text is the joined parts.                                                                                                                |
| App starts when `GEMINI_API_KEY` is absent                                                     | CI and local compile do not need the key.                                                                                                      |
| Golden mock packet `lab/4a-icing-20261124-packet.txt`                                          | Slice A file packet. Keep it as a lab fixture for this cut and later regression until a later ticket removes it.                               |
| Packet reader for `lab/*.txt`                                                                  | Classpath golden default; working-directory `lab/` override for live swaps.                                                                    |
| Lab path that loads a packet file and calls `generate`                                         | Human live proof on this cut. Database packet build stays E2.                                                                                  |
| `packet/preamble.txt`, `packet/candidates.txt`, `packet/task.txt`                              | Owned instruction text from the prototype. They record packet lessons from the lab. Keep them. E2 loads them when it builds from the database. |

---

## Reengineer for the engineering bar

### Package and types

Live under `services/case-api` package `com.case_api.llm`.

| Type                  | Role                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------- |
| `LlmClient`           | Port. One method: `String generate(String packet)`.                                     |
| `GeminiLlmProperties` | `@ConfigurationProperties(prefix = "case.gemini")`. Model, base URL, max output tokens. |
| `GeminiApiKey`        | Reads `GEMINI_API_KEY` from the process environment. Production source of the key.      |
| `GeminiLlmClient`     | Adapter. Implements `LlmClient`. The only type that names Gemini on the generate path.  |
| `GeminiLlmConfig`     | Enables `GeminiLlmProperties`. Wires the production `GeminiApiKey` bean.                |

`@EnableConfigurationProperties` sits on `GeminiLlmConfig`. The adapter stays the HTTP adapter.

The Spring bean for the port is `LlmClient`. Later call sites inject `LlmClient`. They do not inject `GeminiLlmClient`.

### Key source

`GeminiLlmClient` receives a `GeminiApiKey`. Production reads `System.getenv("GEMINI_API_KEY")` at generate time.

The unit test supplies a fake key through that seam. The unit test also supplies a missing key through that seam.

The key never enters `application.properties`, `application-*.properties`, YAML, or git.

Refusal happens in `generate`, before HTTP. Construction of the bean does not require the key.

### HTTP client

`GeminiLlmClient` builds `RestClient` from `GeminiLlmProperties.getBaseUrl()`.

Tests point `case.gemini.base-url` at a local stub. The stub is the JDK `com.sun.net.httpserver.HttpServer`. E1 adds no WireMock dependency.

The adapter sends one `POST` per `generate` call.

The adapter trims a trailing slash on the base URL. A blank base URL uses the default Gemini v1beta root.

### Properties in git

Add these lines to `services/case-api/src/main/resources/application.properties`:

```properties
# Rented model. API key: GEMINI_API_KEY in the process environment only.
case.gemini.model=gemini-3.5-flash-lite
case.gemini.base-url=https://generativelanguage.googleapis.com/v1beta
case.gemini.max-output-tokens=2048
```

No `case.gemini.api-key`. No committed `.env`. E1 adds no dotenv library.

### Live-path refuse

When a caller invokes `generate` and the key is missing or blank, the adapter throws `IllegalStateException`. The message names `GEMINI_API_KEY`. The adapter sends no HTTP request.

HTTP status mapping for that refuse belongs to the lab smoke on this cut, and to the rank API on E3. The adapter itself throws.

### Golden mock packet file

Keep one golden mock packet file on this cut:

`services/case-api/src/main/resources/lab/4a-icing-20261124-packet.txt`

Start from the prototype file, then rewrite the body so it follows [03-07](03-07-eng-packet-bound-seed-naming.md). This file is lab input for generate. It is not the product packet.

The generate call sends the file contents. It does not send the file name. The name `4a-icing-20261124-packet.txt` stays. The string `icing` in that file name does not enter the packet text. The lab response may return the classpath name to the caller. That name is not part of the model input.

Packet text that reaches the model must follow 03-07. Do not send banned cue ids or humidity tags.

| Rule | This cut |
|---|---|
| Work order, station, rack, fixture, nest, cite / doc ids in the golden body | Neutral engineering shapes from the 03-07 map. Example: `WO-ICING-20261124` → `WO-BCM-20261124`. No `ICING` / `ICE` / `RUST` / `COLD` / `HOT` in those ids. |
| Humidity lines | Clock + `RH=<n>` only. No `(heavy)` tag. |
| Candidate allowlist text | Keep plant cause names (`probe / pin icing`, and the rest). 03-07 allows allowlist wording. |

Update the golden file `## Task` so the model is asked for a Reason. Use the scrubbed work order:

```text
## Task

Rank the candidate causes for open spike WO-BCM-20261124.
Put the best match first. Cite doc ids from this packet.
For each ranked cause, include Matching Docs and Reason (one short sentence that explains the root cause).
Short list only. Docs only. No Google search.
```

A later ticket may remove the file. Until then, keep it.

`LabPacketClasspathReader` reads that classpath file and returns the packet text. A missing file fails with a clear error.

### Owned packet instruction files

The prototype extracted three classpath files under `services/case-api/src/main/resources/packet/`. They hold CASE-owned instruction text. They are not store rows. They are not scraped from the golden file at runtime.

These files record packet experience from the lab. Keep the preamble and the candidate allowlist as the prototype wrote them. Align `task.txt` with the later lab Task: each ranked cause must include Matching Docs and a Reason. A later ticket may revise the text. Do not drop the files.

| File | Role in the packet | Experience it holds |
|---|---|---|
| `packet/preamble.txt` | First section. Role and evidence rule for the rented model. | Use only this packet. Do not invent causes. Weak evidence → `unknown` on the list. |
| `packet/candidates.txt` | Allowlist section. The model ranks these names and adds no new names. | Pack-owned causes for this lab: `probe / pin icing`, `pin head rusting`, `relay life / replace relay board`, `unknown`. The list is extracted plant experience. Refresh from plant experience stays [tech debt 06](../tech-debt/06-candidate-causes-from-plant-experience.md). |
| `packet/task.txt` | Last section. Rank request. Placeholder `{wo}` is the open-spike work order. | Best match first. Cite doc ids from this packet. Each ranked cause includes Matching Docs and a Reason that explains the root cause. Short list only. Docs only. No Google search. Soft Task text does not replace the cite gate on E4 ([note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)). Note 20 records that a short list with no Reason is not enough. |

Prototype text to copy:

`preamble.txt`

```text
You are a plant helper for C.A.S.E. Use only this packet. Do not invent causes. If evidence is weak, put unknown in the list.
```

`candidates.txt`

```text
## Candidate causes (rank these; do not add new names)

1) probe / pin icing
2) pin head rusting
3) relay life / replace relay board
4) unknown
```

`task.txt`

```text
## Task

Rank the candidate causes for open spike {wo}.
Put the best match first. Cite doc ids from this packet.
For each ranked cause, include Matching Docs and Reason (one short sentence that explains the root cause).
Short list only. Docs only. No Google search.
```

The golden mock packet already contains the same preamble and candidate allowlist. On this cut, scrub packet-bound ids and humidity tags per 03-07, and update `## Task` to the same Reason rule with the scrubbed work order `WO-BCM-20261124`. `generate` sends that golden file as one string. E2 loads the three files and places store facts between them in 4a section order: preamble → open spike → humidity → candidates → cites → task.

This cut copies the three files onto the eng tree so the owned instruction text is on `develop`. This cut does not add `RankPacketBuilder`.

### Lab smoke

Include a lab smoke so a human can prove one live generate with the golden mock packet.

| Item | Rule |
|---|---|
| Profile | `lab`. Without that profile the controller is absent. |
| Path | `POST /lab/llm/rank-from-file` |
| Packet query | Optional `packet` query. Default = `lab/4a-icing-20261124-packet.txt`. |
| Packet path rule | Path must stay under `lab/` and end with `.txt`. Path escape outside `lab/` → HTTP 400. No filename ban list. |
| Packet load | Resolve the requested `lab/*.txt`: prefer a file under the process working directory `lab/` when it exists; otherwise load the same relative path from the classpath. Default path stays the golden file. |
| Call | Inject `LlmClient`. Call `generate` with the loaded packet text. |
| Success | HTTP 200. Body fields `packet` (classpath or path name) and `modelText`. |
| Automated Reason check | `modelText` contains the string `Reason`. |
| Manual Reason check | On the live lab call, a reviewer reads `modelText` and records yes or no: the top ranked cause has a Reason that explains the root cause. |
| Missing or blank key | HTTP 503. Body names `GEMINI_API_KEY`. |
| Missing packet file | HTTP 404. |
| Blank packet / bad request from the reader | HTTP 400. |
| Other generate failures | HTTP 500. |
| Spike id | None. |
| Database gather | None. E2 owns that. |
| Lab experiments | Any `lab/*.txt` may be loaded to verify ideas. The file name is not model input. Packet **contents** still decide what the model sees. |

The smoke is a lab path. It is not a plant API. It is not `rank-from-spike`.

CI and AC keep the scrubbed golden as the default fixture. Lab convenience is separate: drop or point at another `lab/*.txt` without a filename ban. Do not merge dirty museum packets as the eng default product fixture; a developer may still place them under working-directory `lab/` for local experiments.

### Reason pass rule

Use both checks. Each check has one job.

| Check | Who runs it | Pass | Fail |
|---|---|---|---|
| Automated | CI on the stubbed `generate` reply and on the mocked lab smoke reply | Returned text contains the string `Reason` | Returned text has no `Reason` |
| Manual | A reviewer on the live `rank-from-file` call with a real key | Reviewer records yes: the top ranked cause has a Reason that explains the root cause | Reviewer records no, or the live text has no `Reason` |

The automated check does not judge whether the sentence explains the root cause. The manual check does not become a CI assertion.

The live path returns HTTP 200 with the model text even when `Reason` is absent, so the reviewer can read the reply. The check then fails. Cite-or-drop stays E4. A Reason with no matching docs can still fail later on E4 ([note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md)).

CI does not call the live model. A lab-smoke controller test mocks `LlmClient` with model text that contains the string `Reason`, asserts that the golden file text is the string passed to `generate`, and asserts that the returned `modelText` contains `Reason`.

### Generate sequence

1. Reject a null or blank packet with `IllegalArgumentException`.
2. Read the key. When the key is missing or blank, throw `IllegalStateException` that names `GEMINI_API_KEY`. Send no HTTP.
3. `POST` one JSON body to `/models/{model}:generateContent`.
4. Parse the reply into model text, or throw `IllegalStateException` as in the keep table.
5. Return the model text.

One `generate` call is one HTTP request.

---

## Tests

CI receives no `GEMINI_API_KEY`. The minimum CI set is issue checks 1–7.

| CI check | Proof |
|---|---|
| AC 1 | App context loads with `GEMINI_API_KEY` unset. |
| AC 2 | Stubbed `generate` with the golden packet text. Request shape matches. Returned text contains the string `Reason`. |
| AC 3 | Missing or blank key refuses. Message names `GEMINI_API_KEY`. No HTTP request. Lab smoke maps that refuse to HTTP 503. |
| AC 4 | Git-tracked config has no API key and no `case.gemini.api-key`. |
| AC 5 | `RankPacketBuilder`, solved-case gather for packet cites, and the cite gate are absent. Call sites depend on `LlmClient`. |
| AC 6 | Golden file and the three `packet/` files are present. Task text asks for a Reason. Golden body has no known-bad cue ids / `(heavy)`; scrubbed `WO-BCM-20261124` is present. |
| AC 7 | Mocked lab smoke loads the golden packet text and returns `modelText` that contains the string `Reason`. |

AC 8 stays off CI. A developer runs the live call with a real key. A reviewer records the manual Reason check.

Parser checks for Gemini error, `MAX_TOKENS`, and empty text may run in CI. They are extra. They are not part of the minimum CI set.

`GeminiLlmClientTest` is a unit test. It starts no Spring context. It starts no MySQL.

The test constructs `GeminiLlmClient` with `GeminiLlmProperties` whose `baseUrl` points at the local stub, a Jackson `ObjectMapper`, and a key source.

The test holds `LlmClient` as the call type, or calls `generate` on the adapter through the port type.

| Check                                                                                                                                      | Result                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Load the golden mock packet file. Stub returns ranked model text that contains the string `Reason`. Call `generate` with that packet text. | `generate` returns that text. The returned text contains the string `Reason`.                                                                                                                                                                                                                                                                                            |
| The stub records the request.                                                                                                              | Method is `POST`. Path contains the configured model and `generateContent`. Header `x-goog-api-key` carries the fake key. Body text equals the golden packet text. Body `maxOutputTokens` equals the property.                                                                                                                                                           |
| Key source returns null or blank. Call `generate`.                                                                                         | `IllegalStateException` names `GEMINI_API_KEY`. The stub records no request.                                                                                                                                                                                                                                                                                             |
| Stub returns a Gemini `error` object.                                                                                                      | `IllegalStateException` names the Gemini error.                                                                                                                                                                                                                                                                                                                          |
| Stub returns `finishReason` `MAX_TOKENS` with partial text.                                                                                | `IllegalStateException` names `MAX_TOKENS`.                                                                                                                                                                                                                                                                                                                              |
| Stub returns an empty body, or a body with no text parts.                                                                                  | `IllegalStateException`.                                                                                                                                                                                                                                                                                                                                                 |
| Read `application.properties` (and any other git-tracked config under `case-api`).                                                         | No API key value. No `case.gemini.api-key`.                                                                                                                                                                                                                                                                                                                              |
| Search `src/main` for `RankPacketBuilder`, solved-case gather types used as packet cites, and a cite-or-drop gate.                         | Those types are absent on this cut.                                                                                                                                                                                                                                                                                                                                      |
| Search call sites outside `com.case_api.llm`.                                                                                              | They depend on `LlmClient`. The lab smoke is the only E1 call site.                                                                                                                                                                                                                                                                                                      |
| Golden file is present under `src/main/resources/lab/`.                                                                                    | `LabPacketClasspathReader` returns non-blank packet text from `4a-icing-20261124-packet.txt`.                                                                                                                                                                                                                                                                            |
| Golden packet body follows [03-07](03-07-eng-packet-bound-seed-naming.md).                                                                 | Prototype cue ids and humidity tags are gone from the file. Assert known-bad tokens are absent: `WO-ICING`, `SC-ICE-`, `SC-RUST-`, `EOL-COLD-`, `EOL-HOT-`, `FIXTURE-HOT-RUST`, `(heavy)`. Assert scrubbed work order `WO-BCM-20261124` is present. Do not ban the candidate allowlist lines (`probe / pin icing`, and the rest) — those are plant cause names, not ids. |
| The three owned instruction files are present under `src/main/resources/packet/`.                                                          | `preamble.txt`, `candidates.txt`, and `task.txt` exist and are non-blank. `task.txt` contains `{wo}` and asks for a Reason that explains the root cause.                                                                                                                                                                                                                 |
| Golden file Task asks for a Reason.                                                                                                        | `4a-icing-20261124-packet.txt` Task text includes Matching Docs and Reason. Task work order is the scrubbed id (`WO-BCM-20261124`).                                                                                                                                                                                                                                      |
| Lab smoke mock returns text with a Reason.                                                                                                 | Response `modelText` contains the string `Reason`.                                                                                                                                                                                                                                                                                                                       |
| Live lab call with a real key (developer machine, not CI).                                                                                 | `modelText` contains the string `Reason`. A reviewer records yes or no: the top ranked cause has a Reason that explains the root cause.                                                                                                                                                                                                                                  |

Parser checks for joined parts may stay as extra unit cases. They do not replace the stubbed `generate` path.

`CaseApiApplicationTests.contextLoads` must still pass with `GEMINI_API_KEY` unset.

---

## Acceptance map

| Issue check | Where it runs | Design proof |
|---|---|---|
| AC 1 — context loads without `GEMINI_API_KEY` | CI | `CaseApiApplicationTests.contextLoads` with the key unset. |
| AC 2 — stubbed `generate` with the golden mock packet | CI | Stubbed `GeminiLlmClientTest` sends the golden packet text and returns the stubbed model text. The returned text contains the string `Reason`. |
| AC 3 — missing `GEMINI_API_KEY` refuses clearly | CI | Missing-key unit test. Lab smoke maps that refuse to HTTP 503. |
| AC 4 — no key in git-tracked config | CI | Properties scan in the unit test. Review of `application.properties`. |
| AC 5 — packet builder, solved-case gather, and cite gate absent; call sites depend on `LlmClient` | CI | Search check. Lab smoke injects `LlmClient`. |
| AC 6 — golden file and the three `packet/` files | CI | File presence checks. Task text asks for a Reason. Golden body asserts known-bad cue ids / `(heavy)` absent and `WO-BCM-20261124` present. |
| AC 7 — lab smoke mocked reply contains the string `Reason` | CI | `LabLlmControllerTest` enables profile `lab`, asserts `modelText` contains the string `Reason`. |
| AC 8 — live lab reply Reason | Developer machine | CI does not run it. Presence of `Reason`, plus a reviewer yes or no on whether the top cause Reason explains the root cause. |

The pull request maps each AC number to the test that fails when that check breaks.

---

## Files this cut may add or edit

| Path | Change |
|---|---|
| `services/case-api/src/main/java/com/case_api/llm/LlmClient.java` | Add |
| `services/case-api/src/main/java/com/case_api/llm/GeminiLlmClient.java` | Add, reengineered |
| `services/case-api/src/main/java/com/case_api/llm/GeminiLlmProperties.java` | Add |
| `services/case-api/src/main/java/com/case_api/llm/GeminiApiKey.java` | Add |
| `services/case-api/src/main/java/com/case_api/llm/GeminiLlmConfig.java` | Add |
| `services/case-api/src/main/java/com/case_api/llm/package-info.java` | Add. Package owns the rented generate call. |
| `services/case-api/src/main/java/com/case_api/lab/llm/LabPacketClasspathReader.java` | Add. Loads `lab/*.txt` from working-directory `lab/` when present, else classpath. Enforces path-under-`lab/` + `.txt`. |
| `services/case-api/src/main/java/com/case_api/lab/llm/LabLlmController.java` | Add. Profile `lab`. `POST /lab/llm/rank-from-file` with optional `packet` query; calls `LlmClient.generate`. |
| `services/case-api/src/main/java/com/case_api/lab/llm/LabRankFromFileResponse.java` | Add. Returns packet path name and model text. |
| `services/case-api/src/main/java/com/case_api/lab/llm/package-info.java` | Add. Lab generate path. |
| `services/case-api/src/main/resources/lab/4a-icing-20261124-packet.txt` | Add. Golden mock packet file. Keep for later regression. |
| `services/case-api/src/main/resources/packet/preamble.txt` | Add. Owned packet preamble. Keep the prototype text. |
| `services/case-api/src/main/resources/packet/candidates.txt` | Add. Owned candidate-cause allowlist. Keep the prototype text. |
| `services/case-api/src/main/resources/packet/task.txt` | Add. Owned task text with `{wo}`. Ask for Matching Docs and a Reason that explains the root cause. |
| `services/case-api/src/test/java/com/case_api/lab/llm/LabLlmControllerTest.java` | Add. Enable profile `lab`. Mock `LlmClient` with a reply that contains the string `Reason`. Assert `modelText` contains `Reason`. |
| `services/case-api/src/main/resources/application.properties` | Add the three `case.gemini.*` lines. |
| `services/case-api/src/test/java/com/case_api/llm/GeminiLlmClientTest.java` | Add. Stubbed HTTP. |
| `services/case-api/pom.xml` | Leave as is unless compile proves a missing JSON or test dependency already on the Spring Boot web stack. |

Branch from updated `develop`. Port by rewrite. Do not merge the prototype `llm` and `lab/llm` trees as they stand.

---

## Out of scope

| Leave                                                         | Cut                                                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `RankPacketBuilder` and spike-to-packet from the database     | E2. The three `packet/` files land on this cut and stay for E2 to load.                     |
| Rank API, `rank-from-spike`, `usableCites` skip               | E3                                                                                          |
| Cite-or-drop after generate                                   | E4                                                                                          |
| Fail-family cite gather                                       | E5                                                                                          |
| Operator UI                                                   | E6                                                                                          |
| Dirty `*-rust-heavy*` as eng default / merged product fixture | Prototype museum. Local lab load under working-directory `lab/` is allowed for experiments. |
| Live Gemini in CI                                             | Lab only, with a real key on a developer machine. CI receives no `GEMINI_API_KEY`.          |
| Manual Reason review in CI                                    | Reviewer on the live lab call                                                               |
| Vertex, billing, model switch UI                              | Later, if a named job needs it                                                              |

---

## Closed choices

- HTTP stub is the JDK HTTP server. No new test dependency.
- Key seam is the named type `GeminiApiKey` from the process environment in production, and a test double in the unit test. Not a bare `Supplier<String>` port.
- Keep the golden mock packet file `lab/4a-icing-20261124-packet.txt` on this cut and for later regression until a later ticket removes it.
- The golden file name is not model input. `generate` sends the file contents only. The file name may keep `icing`.
- Golden file **contents** follow [03-07](03-07-eng-packet-bound-seed-naming.md): no banned cue ids and no `(heavy)` humidity tags in the text sent to the model. Candidate allowlist wording stays.
- This cut uses that scrubbed file as the packet sent to `generate`. Database packet build stays E2.
- Keep `packet/preamble.txt` and `packet/candidates.txt` with the prototype wording. This cut copies them. E2 loads them when it builds from the database.
- `packet/task.txt` and the golden packet Task ask for Matching Docs and a Reason that explains the root cause.
- CI receives no `GEMINI_API_KEY`. The minimum CI set is issue checks 1–7.
- Automated Reason check: returned text contains the string `Reason`. CI runs this on the stubbed `generate` reply and on the mocked lab smoke reply.
- Manual Reason check: on the live lab call, a reviewer records yes or no that the top cause Reason explains the root cause. This check is AC 8. It is not a CI assertion.
- Cite-or-drop stays E4.
- Lab smoke is in this cut: `POST /lab/llm/rank-from-file` loads the golden file and calls `generate`. It is lab smoke only. Not a plant API. Not `rank-from-spike`.
- Optional `packet` query: default golden path. Paths must stay under `lab/` and end with `.txt`. Path escape → HTTP 400. No `*-rust-heavy*` filename ban — the file name never enters the packet text. Lab may load any `lab/*.txt` to verify ideas. Classpath golden is the AC default; filesystem `lab/` under the working directory supports no-restart live swaps.
- Without Spring profile `lab`, the lab controller is absent.
- Lab HTTP map: missing/blank key → 503; missing packet file → 404; blank packet / bad request → 400; other generate failures → 500.
- Live Reason owner is the reviewer on the developer live call. Missing `Reason` fails the check. The lab path still returns HTTP 200 with the model text.
- Default model stays `gemini-3.5-flash-lite`.
- `MAX_TOKENS` stays a failed generate.
- Bean creation does not read the key. `generate` reads the key.

## Open choices

None for this cut.

Database packet build waits for E2. Rank wire waits for E3. Removal of the golden mock packet file waits for a later ticket.
