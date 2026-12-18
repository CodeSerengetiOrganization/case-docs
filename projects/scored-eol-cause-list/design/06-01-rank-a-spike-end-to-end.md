# Rank a spike end to end

Issue: [06-the-api-ranks-a-spike-end-to-end.md](../issues/06-the-api-ranks-a-spike-end-to-end.md)  
**Eng cut:** E3  
**Status:** **Jonathan approved** · **Kai design approved** (2026-12-17). Re-approved after `BlankPacketException` (named blank-packet bug path; not `IllegalArgumentException` / `IllegalStateException`).  
**AC approve:** Kai before build (issue AC 1–13 + this file Test cases — done 2026-12-17; design re-approved same day for `BlankPacketException`).  
**Prototype source:** `case` branch `feature/03-prototype-solved-case` · lab path `POST /lab/llm/rank-from-spike`  
**Prototype notes:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B  
**Tech notes:** [10](../tech-notes/10-rank-endpoint-post-not-get.md) · [12](../tech-notes/12-endpoint-url-resource-style-vs-action-style.md)  
**Split plan:** [`22`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Prior cut:** [05-01](05-01-build-rank-packet-from-a-spike.md) builds the packet. This cut calls `LlmClient.generate`.

Implement against the issue AC. This file is the engineering contract for the endpoint.

The packet builder is ready from earlier tickets. This ticket delivers one endpoint. The endpoint takes a spike id. It calls the packet builder to build the packet string. It sends the packet to the Gemini Flash model. It builds the response from the model output.

## Axioms

1. One product endpoint ranks one spike: `POST /apis/spikes/{spikeId}/rankings`. No Spring profile `lab`.
2. Spike id in → `RankPacketBuilder` → packet → `LlmClient.generate` → JSON out. No UI. No cite-or-drop (E4).
3. When cites are usable, CASE calls the model. When cites are not usable, or there are no failed results, CASE skips the model. Skip returns HTTP `200` with `status` `skipped` and empty `model_text`.
4. The call spends model money. The verb is `POST`. E3 stores nothing. Success is `200`, not `201`.
5. JSON uses snake_case (`model_text`). Named builder and model exceptions map to fixed HTTP statuses and fixed `message` values. Exception text goes to the log only.
6. CI does not call the real model. A stub replaces `LlmClient`. AC 6 is one live call by a reviewer.

The irreducible contract is: open spike id in → build or skip → optional `generate` → `{ status, model_text }` out.

## Delete from the prototype
Do not ship the product rank path as `POST /lab/llm/rank-from-spike`.
Do not put the product endpoint under Spring profile `lab`.
Do not copy the lab catch-all that puts `ex.getMessage()` into the HTTP body.

## Keep from the prototype
Keep the `LlmClient` interface. Call sites depend on `LlmClient`, not on the vendor class name.
Keep `GeminiLlmClient` as the `LlmClient` implementation.
Keep Gemini settings in `application.properties` style (`case.gemini.*`).
Keep `gemini-3.5-flash-lite` as the default model.
Keep the API key in the process environment (`GEMINI_API_KEY`).


## Reengineer for the engineering bar

This cut turns the lab rank-from-spike path into a product endpoint under `/apis/spikes`.
The main rebuild is exception handling: named types, fixed HTTP statuses, and fixed `message` values.

#### Model exceptions in the prototype (fact sheet)

The prototype is on branch `feature/03-prototype-solved-case`. It has `POST /lab/llm/rank-from-spike`. Branch `feature/11-...` is the engineered E1 client.

| Kind of failure | Thrown as | Handled how |
|---|---|---|
| Blank packet | `IllegalArgumentException` | Prototype: Spring `500`. E1: `400`. |
| Missing `GEMINI_API_KEY` | `IllegalStateException` | Prototype: Spring `500`. E1: `503`. |
| HTTP error, I/O error, or timeout (connect 10 s, read 60 s) | `RestClientException` family | Prototype and E1: `500`. No timeout class. |
| Bad reply: empty body, `error` object, no candidate, no text, `MAX_TOKENS`, or parse failure | `IllegalStateException` | Prototype and E1: `500`. |

Facts:
- No class handles a timeout on its own.
- The prototype has no `@ControllerAdvice`. The model call in `rankFromSpike` has no handler.
- On the E1 branch, the catch-all copies `ex.getMessage()` into the response. Some messages hold the raw Gemini reply.

#### Model failure handling (this cut)

**In `GeminiLlmClient`**
- Check the API key before any network call.
- Catch model failures and throw `LlmClientException` with a clear message and the original cause. The log uses the message.
- Throw these subtypes of `LlmClientException`: `ModelTimeoutException` (timeout), `GeminiApiKeyMissingException` (key missing), `ModelMaxTokensException` (reply stops at `MAX_TOKENS`).
- Keep the blank-packet check. It throws `BlankPacketException`. A blank packet is a bug in CASE. Do not wrap that error in `LlmClientException`.

**In the ranking service**
- Do not check the API key.
- After `RankPacketBuilder.build` returns, reject a null or blank packet with `BlankPacketException` ("The packet builder returned a blank packet.") before branching on `usableCites`.
- Do not catch `LlmClientException`. Let it reach the `@RestControllerAdvice` class.
- `GeminiLlmClient` also checks the packet. The caller gives valid input, and the callee checks its input.

**In `@RestControllerAdvice`**
- Add one advice class in an app-level package (for example `com.case_api.web`). Do not put it in `com.case_api.rank`. Set `basePackages` to `com.case_api.rank`.
- Return a fixed `message`. Do not copy `ex.getMessage()`. Some messages hold the raw Gemini reply.
- Map `MethodArgumentTypeMismatchException` to `400` (spike id is not a `Long`). Without this rule, the catch-all returns `500` for a bad id.
- Map `BlankPacketException` to `500` with a fixed `message`. Log the cause.
- Catch-all: every other exception → `500` with a fixed `message`. Log the cause.
- Full status map: see "Error responses" below.

### Package and types
Package: `com.case_api.rank` (controller, service, response type).
Endpoint: `POST /apis/spikes/{spikeId}/rankings` (plural `rankings`, not `rank`).

### Dependencies (already on develop from E0 / E1 / E2)
The packet builder from E2. This cut changes the exceptions that the builder throws. The list of changed files is below, in the files section.
The model client from E1.
The builder looks up `work_center_id` for the humidity sensor. It does not hardcode the work center id as the only source. If the sensor row is missing, or `work_center_id` is blank, it throws `HumidityWorkCenterMissingException`.

### Request and response
A successful call returns HTTP `200`.
The request has only the spike id in the URL path. The request has no body.
The JSON response has two fields: `status` and `model_text`. `status` is `ranked` or `skipped`.
JSON uses snake_case, like the other product APIs. Java can keep `modelText` with `@JsonProperty("model_text")`.

Example request:

```http
POST /apis/spikes/28/rankings
```

Example response (`200`):

```json
{
  "status": "ranked",
  "model_text": "1) probe / pin icing\n2) cold ambient at EOL"
}
```

### Skip path
`skipped` returns HTTP `200`.
The service skips the model in two cases: the packet has no usable cites, or the spike has no failed manufacturing results.
In both cases, `status` is `skipped`, `model_text` is empty, and the service does not call `LlmClient.generate`.

### Error responses
Every error response has a `message` field. The exception message goes to the log only.
The `@RestControllerAdvice` class maps each exception below. `NoFailedManufacturingResult` is not an error. The service turns it into `skipped` with HTTP `200`.

| Cause | Exception | Status | `message` |
|---|---|---|---|
| Spike not in the database | `SpikeNotFoundException` | `404` | The spike does not exist. |
| Spike not open | `SpikeNotOpenException` | `409` | The spike is not open. |
| Spike id is not a `Long` | `MethodArgumentTypeMismatchException` | `400` | The spike id is not valid. |
| Spike `product_code` is blank | `SpikeProductCodeBlankException` | `422` | The spike product code is blank. |
| Spike `working_orders` is empty | `SpikeWorkingOrdersEmptyException` | `422` | The spike working orders are empty. |
| Humidity sensor has no `work_center_id` | `HumidityWorkCenterMissingException` | `422` | The humidity sensor has no work center id. |
| Model API key is missing | `GeminiApiKeyMissingException` | `503` | The model API key is not configured. |
| Model timeout | `ModelTimeoutException` | `504` | The model did not reply in time. |
| Model reply stops at `MAX_TOKENS` | `ModelMaxTokensException` | `500` | The model reply stopped at the output token limit. |
| Other model failure | `LlmClientException` | `500` | CASE could not get a model reply. |
| Blank packet (CASE bug) | `BlankPacketException` | `500` | The packet is blank. |
| Any other unexpected exception | catch-all | `500` | CASE could not complete the request. |

## Test cases

Each test case maps to an AC in the issue. AC 6 has no test case. A reviewer does AC 6 by hand.

The IT tests start the app without Spring profile `lab`. They use Testcontainers MySQL and the seed pack. A stub replaces `LlmClient`. No test calls the real model. The happy-path IT needs humidity log rows and a humidity sensor row with `work_center_id`. The closed-spike IT needs a closed spike row in the seed. If the seed pack has no closed spike, add one in this cut.

| Test case | Test type | Setup | Result | AC |
|---|---|---|---|---|
| Ranks an open spike | IT test | Open spike with usable cites. The stub returns a fixed text. | HTTP `200`. `status` is `ranked`. `model_text` is the stub text. The stub ran once. | AC 1 |
| Skips a spike with no usable cites | IT test | Spike with no usable cites. The stub is ready. | HTTP `200`. `status` is `skipped`. `model_text` is empty. The stub ran zero times. | AC 2 |
| Rejects an unknown spike | IT test | A spike id that is not in the database. | HTTP `404`. The `message` says the spike does not exist. | AC 3 |
| Rejects a closed spike | IT test | A closed spike id from the seed. | HTTP `409`. The `message` says the spike is not open. The stub ran zero times. | AC 5 |
| Rejects an id that is not a number | Unit test | Spike id `abc`. | HTTP `400`. The `message` says the spike id is not valid. | AC 4 |
| Maps `SpikeNotFoundException` | Unit test | The packet builder throws `SpikeNotFoundException`. | HTTP `404`. The `message` says the spike does not exist. | AC 3 |
| Maps `SpikeNotOpenException` | Unit test | The packet builder throws `SpikeNotOpenException`. | HTTP `409`. The `message` says the spike is not open. | AC 5 |
| Maps `SpikeProductCodeBlankException` | Unit test | The packet builder throws `SpikeProductCodeBlankException`. | HTTP `422`. The `message` says the spike product code is blank. | AC 9 |
| Maps `SpikeWorkingOrdersEmptyException` | Unit test | The packet builder throws `SpikeWorkingOrdersEmptyException`. | HTTP `422`. The `message` says the spike working orders are empty. | AC 11 |
| Maps `HumidityWorkCenterMissingException` | Unit test | The packet builder throws `HumidityWorkCenterMissingException`. | HTTP `422`. The `message` says the humidity sensor has no work center id. | AC 10 |
| Skips a spike with no failed results | Unit test | The packet builder throws `NoFailedManufacturingResult`. | HTTP `200`. `status` is `skipped`. `model_text` is empty. `LlmClient.generate` has zero calls. | AC 2 |
| Never calls the model without cites | Unit test | The service gets a packet result with `usableCites` false. | `LlmClient.generate` has zero calls. The result is `skipped`. | AC 2 |
| Calls the model once with cites | Unit test | The service gets a packet result with `usableCites` true. | `LlmClient.generate` has one call with the packet text. The result is `ranked`. | AC 1 |
| Rejects a blank packet | Unit test | The builder returns `usableCites` true and a blank packet. | The service throws `BlankPacketException`. `LlmClient.generate` has zero calls. | none, contract check |
| Maps `BlankPacketException` | Unit test | The service throws `BlankPacketException`. | HTTP `500`. The `message` says the packet is blank. | none, contract check |
| Maps an unexpected exception | Unit test | The service throws a `RuntimeException` with a secret text in its message. | HTTP `500`. The `message` is "CASE could not complete the request." The response does not show the secret text. | none, contract check |
| Client turns a timeout into `ModelTimeoutException` | Unit test | The HTTP call to the model times out. | `GeminiLlmClient` throws `ModelTimeoutException`. The exception keeps the cause. | AC 7 |
| Client wraps an HTTP error | Unit test | The model returns an HTTP error. | `GeminiLlmClient` throws `LlmClientException`. The exception keeps the cause. | AC 8 |
| Client wraps a bad reply | Unit test | Run once for each case: a reply with an `error` object, a reply with no candidate, and a reply with no text. | `GeminiLlmClient` throws `LlmClientException` each time. | AC 8 |
| Client turns `MAX_TOKENS` into `ModelMaxTokensException` | Unit test | The reply stops at `MAX_TOKENS`. | `GeminiLlmClient` throws `ModelMaxTokensException`. Partial text goes to the log only. | AC 13 |
| Maps `GeminiApiKeyMissingException` | Unit test | The service throws `GeminiApiKeyMissingException`. | HTTP `503`. The `message` says the model API key is not configured. | AC 12 |
| Maps `ModelTimeoutException` | Unit test | The service throws `ModelTimeoutException`. | HTTP `504`. The `message` says the model did not reply in time. | AC 7 |
| Maps `ModelMaxTokensException` | Unit test | The service throws `ModelMaxTokensException`. | HTTP `500`. The `message` says the model reply stopped at the output token limit. | AC 13 |
| Maps `LlmClientException` | Unit test | The service throws `LlmClientException`. Its message holds a raw model reply. | HTTP `500`. The `message` is "CASE could not get a model reply." The response does not show the raw reply. | AC 8 |

The E2 tests already cover the packet builder. The E2 exception tests change in this cut, because the builder throws new exception types. Do not repeat other E2 tests here.


## Files this cut adds or edits

| Action | What |
|---|---|
| Edit | `RankPacketBuilder`, `RankPacketBuilderTest`, `GeminiLlmClient`, `LlmClient` (javadoc), `GeminiLlmClientTest` |
| Add | Rank controller, service, and response type in `com.case_api.rank` |
| Add | `@RestControllerAdvice` in an app-level package (`basePackages = com.case_api.rank`) |
| Add | Named exceptions from Error responses (`packet`, `rank`, and `llm` packages), including `BlankPacketException` |
| Add | Unit tests and IT tests from Test cases |

Rules for throws, statuses, and messages stay in Error responses and Model failure handling. Do not repeat them here.

## Out of scope
No operator UI (E6).
No authorization check (see note 11).
No cite-or-drop after `generate` (E4). CASE copies the model reply into `model_text`.
No cite gather by fail family or station (E5).
No score harness (deprecated-05).
No separate OpenAPI / consumer API doc. This design file is the contract for the endpoint.

## Closed choices
JSON field names use snake_case (`model_text`). Java field names can stay camelCase (`modelText`) with `@JsonProperty`.
Feature package is `com.case_api.rank` (not `spikerank`). URL path uses plural `rankings`.
Blank packet uses `BlankPacketException` (not `IllegalArgumentException` / `IllegalStateException`). Client and service both throw it. Advice maps it to HTTP `500` with fixed `message` "The packet is blank."

## Open choices
None. Build from Closed choices, Error responses, and the issue AC.

## Done when
Issue 06 AC 1–13 pass on a pull request into `develop`.
Each AC maps to a named test in Test cases, or a reviewer does the check (AC 6).
The product endpoint works without Spring profile `lab`.
Next cut is E4 (cite-or-drop after generate).
