# Temporary: E3 design gaps and session state

**Status:** All gap rows Closed. Delete this note after Kai approves issue 06 and design 06-01.  
**Date:** 2026-12-17  
**Why this note exists:** Session bridge for E3 design gaps. Gaps 0–7 are closed. Keep only until Kai review, then delete.  
**Cut:** E3, "The API ranks a spike end to end".

## Files in this work

| File | Role |
|---|---|
| [issue 06](../issues/06-the-api-ranks-a-spike-end-to-end.md) | Business-level acceptance criteria (AC 1 to AC 13). No design content. |
| [design 06-01](../design/06-01-rank-a-spike-end-to-end.md) | Design and test cases. Jonathan edits this file by hand. |
| [note 10](10-rank-endpoint-post-not-get.md) | Why `POST`, not `GET`. |
| [note 11](11-auth-rbac-and-sessions-on-shared-plant-computers.md) | Authentication and RBAC. Not in this cut. |
| [note 12](12-endpoint-url-resource-style-vs-action-style.md) | Why the URL uses the noun `rankings`. Named builder exceptions map to fixed statuses. |
| Code | `/home/jonathan/Projects/case/services/case-api`, branch `feature/11-build-the-rank-packet-from-a-spike`. |

## Decisions already made

| Topic | Decision |
|---|---|
| Verb and URL | `POST /apis/spikes/{spikeId}/rankings`. Plural `rankings` (collection noun), not `rank`. No body. The spike id is in the path. |
| Package | Feature code in `com.case_api.rank`. Not `spikerank`. Advice class stays app-level with `basePackages = "com.case_api.rank"`. |
| Response | Two JSON fields: `status` and `model_text`. `status` is `ranked` or `skipped`. `model_text` is empty on `skipped`. Java can keep `modelText` with `@JsonProperty("model_text")`. |
| Success code | `200`, also for `skipped`. Not `201`, because E3 stores nothing. |
| `skipped` cases | The packet has no usable cites. Or the spike has no failed manufacturing results (`NoFailedManufacturingResult`). |
| Errors | `404` not found. `409` not open. `400` id not a `Long`. `422` blank `product_code` / empty `working_orders` / missing humidity `work_center_id`. `503` missing key. `504` timeout. `500` `MAX_TOKENS` (`ModelMaxTokensException`) or other model failure. Builder looks up `work_center_id`; it does not hardcode it alone. |
| Error body | Every error has a `message` field. The message names the cause. |
| Authorization | RBAC later. Not in this cut. No authentication choice yet. |
| Out of scope | No UI (E6). No processing of the model reply (E4 cite-or-drop). No API contract document. |
| Tests | Test types are "IT test" and "unit test". A stub replaces `LlmClient`. No test calls the real model. A reviewer checks AC 6 by hand. |
| Input checks | `GeminiLlmClient`, the `LlmClient` implementation, checks the API key. The service checks the packet before `generate`, on the ranked path only. The error handler has a catch-all `500` with a fixed message. |
| Error handler | One `@RestControllerAdvice` class in an app-level package (for example `com.case_api.web`). Its `basePackages` setting is `com.case_api.rank`. Another endpoint adds its package to `basePackages`. It maps `MethodArgumentTypeMismatchException` to `400`. It has a catch-all `500`. |
| Item names | Use "AC", "test case", "IT test", and "unit test". Do not add new names. |

## Work already done in the files

- Issue 06: AC 1 to AC 13 at business level. AC 2 covers "no failed results, or no cites". Auth is out of scope (note 11). Kai approves AC and design 06-01 tests together before build.
- Design 06-01: text in STE. Skip path, error table, test cases, and the files list are filled in. Out of scope has "no authorization check".
- Notes 10, 11, and 12 are written. Note 12 names the distinct builder exceptions.

## Gaps between the design and the prototype code

Close these one by one. Mark each row when done.

| #   | Gap                                                    | What to decide or write                                                                                                                                                                                                                                                                                                                                                                                                            | Status                          |
| --- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| 0   | `409` or `422` for "spike not open".                   | Closed on 2026-12-17: `409`. The design, the test case for AC 5, and note 12 use `409`. The design lists `SpikeNotOpenException` as a new exception.                                                                                                                                                                                                                                                                               | Closed                          |
| 1   | The design has no error cases for the model call.      | Closed on 2026-12-17. `GeminiApiKeyMissingException` → `503`. `ModelTimeoutException` → `504`. `ModelMaxTokensException` → `500` (fixed message; no partial text in the body). Other model failures → `LlmClientException` → `500`. See design 06-01 and AC 7, 8, 12, 13.                                                                                                                                                            | Closed                          |
| 2   | Builder data faults beyond the first three exceptions. | Closed on 2026-12-17. `SpikeProductCodeBlankException` → `422`. `SpikeWorkingOrdersEmptyException` → `422`. `HumidityWorkCenterMissingException` → `422`. Builder looks up `work_center_id`. Null path id is not a case.                                                                                                                                                                                                          | Closed                          |
| 3   | Field names do not match the product API.              | Closed on 2026-12-17. Product JSON uses snake_case: `model_text`. Java can keep `modelText` with `@JsonProperty("model_text")`. Lab camelCase stays on the lab path only.                                                                                                                                                                                                                                                          | Closed                          |
| 4   | The `message` field needs new code.                    | Closed on 2026-12-17 (design). Add one `@RestControllerAdvice` in an app-level package; `basePackages` = rank package. Fixed `message` per error table. Exception text goes to the log only. Build delivers the class.                                                                                                                                                                                                             | Closed                          |
| 5   | Which branch is the prototype?                         | Closed on 2026-12-17. Prototype branch is `feature/03-prototype-solved-case` (`POST /lab/llm/rank-from-spike`). Delete/Keep sections stay as Jonathan wrote them. No further action.                                                                                                                                                                                                                                              | Closed                          |
| 6   | The IT test needs more seed data.                      | Closed on 2026-12-17. Design: IT tests use Testcontainers MySQL and the seed pack. Happy-path IT needs humidity log rows and a humidity sensor row with `work_center_id`. No seed SQL dump in the design.                                                                                                                                                                                                                         | Closed                          |
| 7   | The new package has no name.                           | Closed on 2026-12-17. Package is `com.case_api.rank`. URL keeps plural `rankings`. Not `spikerank` / not singular `rank` in the path.                                                                                                                                                                                                                               | Closed                          |

### Gap 1 detail: how the model call fails

The full table is in design 06-01, section "Model exceptions in the prototype code". It covers both branches. The table below is the short first version. The "Today in the lab controller" column describes branch `feature/11-...` only. On the prototype branch, no model exception is handled.

| What fails | Where in the code | Today in the lab controller |
|---|---|---|
| The Gemini key is missing | `GeminiLlmClient` throws `GeminiApiKeyMissingException`. | `503` |
| Gemini returns an HTTP error, or the call times out | The client has a 10 s connect timeout and a 60 s read timeout. The `RestClient` throws its own exceptions. | `500` |
| Gemini returns an error body, no text, or text that cannot be parsed | `IllegalStateException` | `500` |
| The reply stops at `MAX_TOKENS` (limit 2048) | `IllegalStateException`. The client throws away the partial text. | `500` |

Product decision: missing key → `503`. Timeout → `504`. `MAX_TOKENS` → `ModelMaxTokensException` → `500` with a fixed message. Other unusable replies → `LlmClientException` → `500`. Do not use `502` in this cut.

## Other open items

| Item | Detail |
|---|---|
| Design 05-01 | It still lists `rank-from-spike` as E3. Change it to the product URL. |
| Note 22 (project-vector) | Open question 2 asks "lab only or product path". Close it. |
| Builder change | This cut changes `RankPacketBuilder` to throw named types (`SpikeNotFoundException`, `SpikeNotOpenException`, `SpikeProductCodeBlankException`, `SpikeWorkingOrdersEmptyException`, `HumidityWorkCenterMissingException`, and `NoFailedManufacturingResult` for skip). It also changes `RankPacketBuilderTest`. The design files list says so. |
| Kai | Kai approves the AC in issue 06 and the test cases in design 06-01 before build. |
| `modelText` or `modelResponseText` | Closed with gap 3. Product JSON is `model_text`. Java name can stay `modelText`. |
| STE check | `ste80-check.py` flags text that Jonathan wrote by hand: the design heading "Files this cut may add or edit", and a long sentence in note 10 (the CSRF paragraph). |
| Note 11 | One sentence says Spring checks only `POST`, `PUT`, and `DELETE` for CSRF. Spring checks every method except `GET`, `HEAD`, `OPTIONS`, and `TRACE`. Fix the sentence. |

## Rules for the next chat

- Use the edit tool (`StrReplace` or `Write`) for every file change. Do not write files from the shell. A shell write skips the editor, and Cursor then shows stale text. A save of the stale text can erase the change.
- Read the file back from disk after each edit.
- Do not overwrite text that Jonathan wrote by hand.
- Use STE (80%) in chat and in documents.
- Elon answers in his own voice. He is blunt and uses first principles.
