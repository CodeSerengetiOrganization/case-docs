# The top cause must cite packet evidence

Issue: [07-the-top-cause-must-cite-packet-evidence.md](../issues/07-the-top-cause-must-cite-packet-evidence.md)  
**Eng cut:** E4  
**Status:** Draft. Jonathan fills the content.  
**AC approve:** Kai before build  
**Tech notes:** [07](../tech-notes/07-cite-or-drop-model-reply.md)  
**Prior cut:** [06-01](06-01-rank-a-spike-end-to-end.md)

This is a direct engineering build. There is no prototype code for this functionality.

Source draft: [deprecated-07-01-the-top-cause-must-cite-packet-evidence.md](deprecated-07-01-the-top-cause-must-cite-packet-evidence.md). That file stays.

## Axioms

1. After `generate`, CASE checks Matching Docs against the packet evidence ids from this packet.
2. Packet evidence is a solved case cite id from this packet.

The irreducible contract is: model text in → packet evidence check → checked rank out.

## Approach

After `generate`, `RankService.rank()` checks each ranked cause.
`RankPacketBuilder` gathers the packet evidence ids for this packet.
CASE reads those packet evidence ids from the same `RankPacketBuilder.build()` result.
CASE does not gather the packet evidence ids a second time.
CASE checks Matching Docs on that ranked cause against those packet evidence ids.
A fake id is an id in Matching Docs that was not in this packet.
Matching Docs none means Matching Docs has no packet evidence id from this packet.

1. If every packet evidence id in Matching Docs is in this packet, CASE keeps the ranked cause.
2. If Matching Docs has some packet evidence ids from this packet and some fake ids, CASE keeps the ranked cause.
   CASE strips the fake ids from Matching Docs.
   CASE adds this warning at the end of that ranked cause.
   The field engineer reads the warning in `model_text`.
   The warning text is `Warning: CASE removed ids that were not in this packet: <fake ids>.`
3. If Matching Docs has no packet evidence id from this packet, CASE drops the ranked cause.
4. If `#1` drops, the next ranked cause that has a packet evidence id from this packet becomes `#1` in `model_text`.
5. If no ranked cause remains, `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.`
   CASE does not list the candidate causes.
6. CASE returns HTTP 200.

The developer runs this Java check on the spike path. This cut keeps the lab path. This cut does not add the check to the lab path.

### Package and types

| Type                         | Role                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| `RankService`           | Spike path. Calls `generate`, then checks each ranked cause against the packet evidence ids from `build()`. |
| `RankPacketBuilder`     | Builds the packet and gathers the packet evidence ids for this packet.                        |
| `RankPacketBuildResult` | Holds `packet`, `usableSolvedCaseCites`, and `packetEvidenceIds` from `build()`. |
| `RankResponse`          | Returns `status` and `model_text` on the spike path.                                         |
| `LabLlmController`      | Lab path stays. This cut does not add the Java check to this path.                           |

### Dependencies (already on `develop`)

| Dependency | Use |
|------------|-----|
| E3 | RankService is ready |

### Request and response

#### Spike path

Endpoint: `POST /apis/spikes/{spikeId}/rankings`. The request has the spike id. The request has no body.
This cut does not change `RankResponse`. The reply still has `status` and `model_text`. HTTP is 200.
`status` is `ranked` or `skipped`.
If CASE keeps one or more ranked causes, `status` is `ranked`. `model_text` is the checked rank text.
If no ranked cause remains, `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.` HTTP is 200.
CASE does not list the candidate causes.
If this packet has no solved case cite, `status` is `skipped`. `model_text` is empty. CASE does not call the model.

#### Lab path

Endpoint: `POST /lab/llm/rank-from-file`. CASE ranks from a packet file. Profile `lab` enables this path.
This cut keeps this path. The lab reply stays raw model text.


 this is the example of original modelText
``` JSON
{
    "status": "ranked",
    "model_text": "1. **probe / pin icing**\n   - **Matching Docs:** Doc 1, Doc 2, Doc 3, Doc 4, Doc 5, Doc 6, Doc 7, Doc 8, Doc 9, Doc 10, Doc 11, Doc 12, Doc 13, Doc 14, Doc 15, Doc 16\n   - **Reason:** Historical cases show that switch-open and switch-close phenomena on these fixtures are directly caused by probe / pin icing, which is further supported by the high humidity (up to 82 RH) recorded at the work center on the day of the spike.\n\n2. **pin head rusting**\n   - **Matching Docs:** Doc 32, Doc 33, Doc 34, Doc 35\n   - **Reason:** Historical cases associate pin head rusting with switch failure phenomena, though with weaker alignment to the specific switch-open and switch-close mix and high humidity conditions present in this open spike.\n\n3. **relay life / replace relay board**\n   - **Matching Docs:** (None)\n   - **Reason:** There is no supporting documentation or historical evidence in the packet linking this cause to the current spike.\n\n4. **unknown**\n   - **Matching Docs:** (None)\n   - **Reason:** Used as a fallback since evidence for other causes is not entirely exclusive or weak outside of historical matches."
}
```

This is the ranked reply example, same shape as modelText but with no candidates without Matching Docs:
``` JSON
{
    "status": "ranked",
    "model_text": "1. **probe / pin icing**\n   - **Matching Docs:** Doc 1, Doc 2, Doc 3, Doc 4, Doc 5, Doc 6, Doc 7, Doc 8, Doc 9, Doc 10, Doc 11, Doc 12, Doc 13, Doc 14, Doc 15, Doc 16\n   - **Reason:** Historical cases show that switch-open and switch-close phenomena on these fixtures are directly caused by probe / pin icing, which is further supported by the high humidity (up to 82 RH) recorded at the work center on the day of the spike.\n\n2. **pin head rusting**\n   - **Matching Docs:** Doc 32, Doc 33, Doc 34, Doc 35\n   - **Reason:** Historical cases associate pin head rusting with switch failure phenomena, though with weaker alignment to the specific switch-open and switch-close mix and high humidity conditions present in this open spike."
}
```

### Error responses

This cut adds no new error. The E3 error map in [06-01](06-01-rank-a-spike-end-to-end.md) stays.

## Test cases

Every issue AC must appear in at least one row below. Every row has a TC ID. CI checks that each TC ID has a matching test tag.

| TC    | Test case                                                             | Test type   | Setup                                                                                                                                                                                                        | Result                                                                                                                                                                                                   | AC   |
| ----- | --------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| TC-01 | `rank_whenTopTwoCausesCitePacketIds_keepsBothCauses`                  | Unit        | Spike path. Model reply: `#1` and `#2` both cite solved case cite ids from this packet.                                                                                                                      | `model_text` contains both `#1` and `#2`.                                                                                                                                                                | AC 1 |
| TC-02 | `rank_whenTopCauseHasNoPacketEvidence_promotesNextCause`              | Unit        | Spike path. Wet day packet still has rust solved case cites. `#1` icing has Matching Docs none. `#2` cites a packet evidence id from this packet.                                                            | CASE does not ship icing as `#1`. The next ranked cause becomes `#1` in `model_text`. CASE never ships `#1` with Matching Docs none.                                                                     | AC 2 |
| TC-03 | `rank_whenEveryCauseHasMatchingDocsNone_returnsUnknown`               | Unit        | Spike path. This packet has solved case cites. Model reply: every ranked cause has Matching Docs none.                                                                                                       | `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.` CASE does not list the candidate causes.                                                                  | AC 3 |
| TC-04 | `rank_whenTopCauseCitesOnlyFakeIds_promotesNextCause`                 | Unit        | Spike path. `#1` cites only fake ids. `#2` cites a solved case cite id from this packet.                                                                                                                     | CASE drops `#1`. The next ranked cause becomes `#1` in `model_text`. CASE does not ship a fake id.                                                                                                       | AC 4 |
| TC-05 | `rank_whenCauseCitesMixedPacketAndFakeIds_keepsCauseAndStripsFakeIds` | Unit        | Spike path. `#1` cites one packet evidence id and one fake id.                                                                                                                                               | CASE keeps `#1`. Matching Docs keeps the packet evidence id. CASE strips the fake id. CASE adds this warning under `#1`: `Warning: CASE removed ids that were not in this packet: <fake ids>.`           | AC 5 |
| TC-06 | `returnsUnknown_whenEveryCauseHasMatchingDocsNone`                    | Integration | Spike path in `RankControllerIT`. Use the seeded open spike `WO-BCM-20261124`. This packet has solved case cites. The `LlmClient` stub returns a reply where every ranked cause has Matching Docs none. | HTTP is 200. `status` is `ranked`. `model_text` is `unknown. Ask a senior field engineer to take the case.` CASE calls the model one time.                                                               | AC 3 |
| TC-07 | `rank_whenTopCauseCitesOversizedDocId_promotesNextCause` | Unit | Spike path. The `LlmClient` mock returns a reply where `#1` cites only `Doc 99999999999999999999`. That id is too large for a Java `long`. `#2` cites a solved case cite id from this packet. | `RankService` throws no exception. `status` is `ranked`. CASE treats the oversized id as a fake id and drops `#1`. The next ranked cause becomes `#1` in `model_text`. CASE does not ship the oversized id. | AC 4 |

**Why AC 4 and AC 5 have no integration test:**

AC 4 and AC 5 also name HTTP 200. `RankController` returns every `RankResponse` through the same line, and it does not read `model_text`. TC-06 proves HTTP 200 for that line. TC-04, TC-05, and TC-07 prove the `model_text` rules in `RankService`. An integration test for AC 4 or AC 5 would repeat the same HTTP check. If `RankController` later sets the HTTP status from the reply content, add an integration test for AC 4 and for AC 5.

An exception in `RankService` is the one way to miss that line, because `RankExceptionAdvice` then returns HTTP 500. An oversized doc id can cause that exception. TC-07 calls `RankService` directly and fails if `RankService` throws.

**Tagging rule (JUnit 5):**

- Each automated test carries its TC tag and its AC tag. Example: `@Tag("TC-01")` and `@Tag("AC-01")`.
- The table writes `AC 1`. The tag writes `AC-01`. Same AC, two formats.
- Manual rows have no tag. Name the reviewer in the Result column.
- Do not rename a test without keeping its TC tag.
- Approved TC IDs never change. A new test gets a new TC ID.

## Files this cut adds or edits

| Action | What |
|--------|------|
| Edit | `services/case-api/src/main/java/com/case_api/rank/RankService.java` |
| Edit | `services/case-api/src/main/java/com/case_api/packet/RankPacketBuilder.java` |
| Edit | `services/case-api/src/main/java/com/case_api/packet/RankPacketBuildResult.java` |
| Edit | `services/case-api/src/test/java/com/case_api/rank/RankServiceTest.java` |
| Edit | `services/case-api/src/test/java/com/case_api/rank/RankControllerIT.java` |

## Out of scope

| Leave | Where |
|-------|-------|
| CASE does not log the fake-id warning in this cut. | Later cut. |
| CASE drops a cause that is not on the allowlist. | [Issue 08](../issues/08-the-model-returns-a-structured-rank-reply.md) |
| Java packet-evidence check on the lab path. | Later cut, if the lab path must ship checked text. |
| CASE does not put pack rules in this packet. | [Issue 13](../issues/13-case-puts-pack-rules-in-the-rank-packet.md) |
| CASE does not ask the model for a structured reply (JSON with a schema). | [Issue 08](../issues/08-the-model-returns-a-structured-rank-reply.md) |
| CASE does not protect against reply shapes that differ from the live reply. This cut assumes that the reply shape is stable. A different shape can ship a fake id. See [note 14](../tech-notes/14-temporary-reply-shapes-that-pass-the-packet-evidence-check.md). | [Issue 08](../issues/08-the-model-returns-a-structured-rank-reply.md) |

## Closed choices

None.

## Open choices

None.

## Done when

All test cases above pass in CI. Kai approves the PR, and the cut merges to `develop`.
