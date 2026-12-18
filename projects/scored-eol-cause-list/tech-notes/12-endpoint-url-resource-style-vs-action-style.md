# Tech note — Endpoint URL style: resource style, not action style

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-16  
**Status:** Decided. Jonathan chose resource style on 2026-12-16, with Vector Elon. Kai still approves the E3 acceptance checks before build.  
**Used by:** [06-the-api-ranks-a-spike-end-to-end.md](../issues/06-the-api-ranks-a-spike-end-to-end.md) (E3)  
**Related:** [10-rank-endpoint-post-not-get.md](10-rank-endpoint-post-not-get.md)

## Decision

The rank endpoint is `POST /apis/spikes/{spikeId}/rankings`.

Reasons:

1. A spike is a thing with an id and a status. The URL names the thing first.
2. CASE already uses this style: `/apis/spikes`, `/apis/solved-cases`, and `/apis/solved-cases/imports`.
3. More actions on a spike will follow: tries, close, and a saved ranking. They group under one prefix.
4. The URL holds the spike id. The call needs no request body. The access log shows which spike.
5. Later, `GET /apis/spikes/{spikeId}/rankings` can read a saved ranking. The URL stays the same. Only the verb changes.

The path ends in `rankings`, not `rank`. The word names the result as a noun. The `POST` creates a ranking.

## The two styles

| Style | Example | Idea |
|---|---|---|
| Resource style | `POST /apis/spikes/{spikeId}/rankings` | The URL names a thing. The verb says what to do with it. |
| Action style | `POST /apis/rank-spike` with body `{"spikeId": 28}` | The URL names the action. The id travels in the body. |

## Comparison

| | Resource style | Action style |
|---|---|---|
| Spike id | In the path. No request body. | In the body or in a query string. |
| Match with CASE today | Same as `POST /apis/spikes` and `/apis/solved-cases`. | New style. No other CASE endpoint puts a verb in the URL. |
| Next actions on a spike | They group under `/apis/spikes/{id}/…`. | Each action is a new top-level verb URL, for example `/apis/close-spike`. |
| Access log | The spike id is in the URL. | The id is in the body. The log does not show it. |
| Role rules (RBAC) | One rule for `/apis/spikes/**`, or one per path. | One rule for each verb URL. |
| Missing id | The route does not match. The answer is `404` or `405`. | A body check fails. The answer is `400`. |
| Malformed id | `400`. Spring cannot convert `abc` to `Long`. | `400` from a body check. |
| URL growth | Stays small. One prefix for each noun. | Grows with each new action. |
| Simplicity for one endpoint | A longer URL. | A short, flat URL. |

## What large APIs do

Examples are from memory. Verify them before you quote them.

| API | Example | Style |
|---|---|---|
| Stripe | `POST /v1/payment_intents/{id}/confirm` | Resource, then action |
| GitHub | `POST /repos/{owner}/{repo}/actions/runs/{run_id}/rerun` | Resource, then action |
| Kubernetes | `POST …/pods/{name}/eviction` | Resource, then sub-resource |
| Google API design guide (AIP-136) | `POST /v1/orders/{id}:cancel` | Resource, then custom method |
| OpenAI | `POST /v1/chat/completions` | Noun for the result |
| Slack | `chat.postMessage`, `conversations.history` | Pure action |

Most large public APIs put the thing first. They put the action or the result after the id. This hybrid is the common compromise.

Pure action style appears in Slack's Web API and in gRPC services. It works when the list of actions stays small and flat.

## When to choose each

| Choose resource style when… | Choose action style when… |
|---|---|
| The action targets one thing that has an id. | The action targets many things, or none. |
| The thing has a life cycle. A spike is open, then closed. | The operation has no owner noun. |
| More actions on the same thing will follow. | The operation is a one-off, for example `login`, `search`, or a bulk import. |
| The team wants one URL prefix for one noun. | The team wants one flat list of operations. |

## Why resource style fits CASE

- A spike has an id and a status. Later cuts add more actions on it: tries (E0.5), close, and a saved ranking.
- CASE already uses resource style. A new style for one endpoint adds a second pattern to learn.
- The naming rule from Kai and Robert is plant noun first. The URL, the class, and the table use the same noun.

## Consequences for E3

| Request | Answer | Why |
|---|---|---|
| `POST /apis/spikes/28/rankings`, spike 28 is open with usable cites | `200 OK` | Valid id. CASE builds the packet and calls the model. |
| `POST /apis/spikes/28/rankings`, spike 28 is open with no usable cites | `200 OK`, `status` `skipped` | CASE does not call the model. |
| `POST /apis/spikes/abc/rankings` | `400 Bad Request` | `abc` is not a number. Spring cannot convert it to `Long`. |
| `POST /apis/spikes/9999/rankings`, no spike 9999 | `404 Not Found` | The id is well formed. No spike has it. |
| `POST /apis/spikes/28/rankings`, spike 28 is closed | `409 Conflict` | The spike exists. It is not open. |
| `POST /apis/spikes//rankings` | `404` or `405` | The route does not match. CASE code does not run. |

Three points follow from the table:

1. **No test for a missing id returning `400`.** With a path variable, the route does not match. Test a malformed id instead.
2. **`200`, not `201`.** E3 saves nothing. `201 Created` means a new stored item. When CASE saves rankings later, `POST` returns `201` and `GET` reads the saved item.
3. **The builder uses distinct exceptions.** `RankPacketBuilder` throws named types such as `SpikeNotFoundException`, `SpikeNotOpenException`, and `NoFailedManufacturingResult`. The advice class maps each type to a fixed status. Design 06-01 owns the map.

## Limits of this choice

- No standard says resource style is the one correct way. It is a strong convention.
- Teams that call it a rule often break it for actions such as `login`.
- Action style is acceptable for a small API. The cost appears when more actions arrive.
- A purist can argue for `rankings` because it is a noun, and against `rank` because it is a verb. This is why the path ends in `rankings`.

## One line

Use resource style: `POST /apis/spikes/{spikeId}/rankings`. The spike is the thing. The ranking is the result.
