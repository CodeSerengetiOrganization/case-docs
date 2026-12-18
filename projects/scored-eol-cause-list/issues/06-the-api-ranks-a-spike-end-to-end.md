# The API ranks a spike end to end

**Eng cut:** E3  
**AC approve:** Kai approves the AC here and the test cases in design 06-01 before build.  
**Design:** [06-01](../design/06-01-rank-a-spike-end-to-end.md)  
**Depends on:** This cut depends on E0, E1, and E2. E2 builds the packet. This cut calls the model.  
**Split plan:** [note 22](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)  
**Tech notes:** [10-rank-endpoint-post-not-get.md](../tech-notes/10-rank-endpoint-post-not-get.md), [12-endpoint-url-resource-style-vs-action-style.md](../tech-notes/12-endpoint-url-resource-style-vs-action-style.md)  
**Prototype:** [`15-04b`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) Slice B. Slice B is the lab path from a spike id to model text.

## Lessons from the prototype (keep these rules)

| Lesson | Apply here |
|---|---|
| The path is thin. A spike id goes to build, then generate, then raw text. | Do not add the operator screen in this pull request. Do not add the cite check in this pull request. |
| The prototype ran this path at `POST /lab/llm/rank-from-spike`. That URL only existed with Spring profile `lab`. | This cut ships a product URL: `POST /apis/spikes/{spikeId}/rankings`. The URL works without profile `lab`. Do not put it under `/lab`. |
| When `usableCites` is false, CASE skips the model. `usableCites` is false when the packet has no cites, or when there are no failed results. | CASE must not call Gemini when the cite set is empty or when there are no failed results. |
| A live call can rank icing as cause #1 and still be wrong. | That rank does not close honesty. Honesty means the top cause cites a document in this packet. Open E4 before you trust the list ([note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)). |
## In scope

- The rank endpoint is `POST /apis/spikes/{spikeId}/rankings`. It follows `POST /apis/spikes` and needs no Spring profile.
- CASE builds the packet with `RankPacketBuilder`.
- The verb is `POST`, not `GET`. The call spends model money. See the tech note.
- The response has two fields: `status` and `model_text` (JSON snake_case, like other product APIs).
- When cites are usable, CASE calls `LlmClient.generate`. The response has `status` `ranked` and the raw model text in `model_text`.
- When `usableCites` is false, or when there are no failed results, CASE skips `LlmClient.generate`. The response has `status` `skipped` and an empty `model_text`.

## Out of scope

| Leave | Where |
|---|---|
| The check after generate. The cite id must be in this packet. The cause must be on the allowlist. | E4 |
| Cite gather by fail family and by station (prototype Slice D) | E5 |
| Operator screen | E6 |
| Score harness. The score shows whether the true cause is at the top. | [deprecated-05](deprecated-05-the-score-shows-whether-the-true-cause-is-at-the-top.md) |
| Authorization and plant-shared session rules | Later — [note 11](../tech-notes/11-auth-rbac-and-sessions-on-shared-plant-computers.md) |

## Acceptance criteria

Kai approves these AC and the test cases in design 06-01 before build.

**AC 1**  
**Do:** Ask CASE to rank an open spike. The spike has cites in its packet.  
**Result:** CASE answers that the spike is ranked. The answer holds the model reply.

**AC 2**  
**Do:** Ask CASE to rank a spike that has no failed results, or whose packet has no cites.  
**Result:** CASE does not call the model. CASE answers that it skipped the spike. The answer holds no model text. CASE does not rank a cause from model memory.

**AC 3**  
**Do:** Ask CASE to rank a spike that does not exist.  
**Result:** CASE refuses the request and says the spike does not exist.

**AC 4**  
**Do:** Ask CASE to rank a spike with an id that is not valid.  
**Result:** CASE refuses the request and says the spike id is not valid.

**AC 5**  
**Do:** Ask CASE to rank a spike that is not open.  
**Result:** CASE refuses the request and says the spike is not open.

**AC 6**  
**Do:** A reviewer asks CASE to rank one open spike with the real model.  
**Result:** The reply is a real model reply. A reviewer does this check by hand, because the call costs money.

**AC 7**  
**Do:** Ask CASE to rank an open spike. The model does not reply in time.  
**Result:** CASE refuses the request and says the model did not reply in time.

**AC 8**  
**Do:** Ask CASE to rank an open spike. The model call fails for any other reason.  
**Result:** CASE refuses the request and says it could not get a model reply. The answer does not show the raw model reply.

**AC 9**  
**Do:** Ask CASE to rank a spike whose product code is blank.  
**Result:** CASE refuses the request and says the product code is blank.

**AC 10**  
**Do:** Ask CASE to rank a spike when the humidity sensor has no work center id.  
**Result:** CASE refuses the request and says the humidity sensor has no work center id.

**AC 11**  
**Do:** Ask CASE to rank a spike whose working orders are empty.  
**Result:** CASE refuses the request and says the working orders are empty.

**AC 12**  
**Do:** Ask CASE to rank an open spike when the model API key is not configured.  
**Result:** CASE refuses the request and says the model API key is not configured.

**AC 13**  
**Do:** Ask CASE to rank an open spike. The model reply stops at the output token limit.  
**Result:** CASE refuses the request and says the model reply stopped at the output token limit. The answer does not show partial model text.

## Done when

The checks pass on a pull request into `develop`. Do not treat this cut as the honesty gate. Honesty means the top cause cites a document in this packet. Open E4 next.
