# CASE — Scored EOL cause list

**Metric:** The held-out true cause sits at the top of the list.

The GitHub Project holds the status. These files hold the issue, the design, and the tech notes. Equipment words are in [GLOSSARY.md](../../GLOSSARY.md).

Finish issue 01 before you open model/rank eng cuts. Finish eng **E0** (issue 03) before E2 packet build. Finish **E4** (cite gate) before E6 UI.

| Issue | File |
|---|---|
| Learn the model call | [01-learn-the-model-call.md](issues/01-learn-the-model-call.md) |
| The operator submits the product and the EOL stations | [02-the-operator-submits-the-product-and-the-eol-stations.md](issues/02-the-operator-submits-the-product-and-the-eol-stations.md) |
| Bring the lookup foundation onto develop from prototype (E0) | [03-bring-the-lookup-foundation-onto-develop-from-prototype.md](issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) |
| CASE rents one model generate call (E1) | [04-case-rents-one-model-generate-call.md](issues/04-case-rents-one-model-generate-call.md) |
| CASE builds the rank packet from a spike (E2) | [05-case-builds-the-rank-packet-from-a-spike.md](issues/05-case-builds-the-rank-packet-from-a-spike.md) |
| The API ranks a spike end to end (E3) | [06-the-api-ranks-a-spike-end-to-end.md](issues/06-the-api-ranks-a-spike-end-to-end.md) |
| The top cause must cite packet evidence (E4) | [07-the-top-cause-must-cite-packet-evidence.md](issues/07-the-top-cause-must-cite-packet-evidence.md) |
| The model returns a structured rank reply, and CASE checks the allowlist (next cut after E4) | [08-the-model-returns-a-structured-rank-reply.md](issues/08-the-model-returns-a-structured-rank-reply.md) |
| The operator ranks a spike from the UI (E6) | [10-the-operator-ranks-a-spike-from-the-ui.md](issues/10-the-operator-ranks-a-spike-from-the-ui.md) |
| CASE gathers cites by fail family and station (E5) | [11-case-gathers-cites-by-fail-family-and-station.md](issues/11-case-gathers-cites-by-fail-family-and-station.md) |
| CASE closes a spike from confirmed tries (E0.5) | [12-case-closes-a-spike-from-confirmed-tries.md](issues/12-case-closes-a-spike-from-confirmed-tries.md) |
| CASE puts pack rules in the rank packet | [13-case-puts-pack-rules-in-the-rank-packet.md](issues/13-case-puts-pack-rules-in-the-rank-packet.md) |

Deprecated (pack / score story — not eng cut SoT): [deprecated-03](issues/deprecated-03-prepare-the-lookup-data-deprecated.md) · [deprecated-04](issues/deprecated-04-the-agent-returns-a-ranked-cause-list.md) · [deprecated-05](issues/deprecated-05-the-score-shows-whether-the-true-cause-is-at-the-top.md) · [deprecated-09](issues/deprecated-09-case-ranks-only-causes-on-the-allowlist.md) (moved to 08).

Eng split draft: [`project-vector` note 22](../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md).

Design files live in `design/`. Issue **03** designs use `03-NN-…` order:

| File | Role |
|---|---|
| [03-01-solved-case-table-design.md](design/03-01-solved-case-table-design.md) | Solved-case / spike-try tables |
| [03-02-line-humidity-log-design.md](design/03-02-line-humidity-log-design.md) | Humidity consumer + lab stand-in (CASE reads; MES SoT elsewhere) |
| [03-03-probe-pin-icing-mock-design.md](design/03-03-probe-pin-icing-mock-design.md) | Probe / pin icing mock |
| [03-04-mock-probe-pin-rusting-design.md](design/03-04-mock-probe-pin-rusting-design.md) | Probe / pin rusting mock |
| [03-05-mock-cross-station-cite-cold11-design.md](design/03-05-mock-cross-station-cite-cold11-design.md) | Cross-station Pack A |
| [03-06-mock-open-spikes-icing-rusting-new-dates-design.md](design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md) | Open spikes re-date |
| [03-07-eng-packet-bound-seed-naming.md](design/03-07-eng-packet-bound-seed-naming.md) | Eng name scrub (no answer-cue ids) |
| [04-01-rent-one-model-generate-call.md](design/04-01-rent-one-model-generate-call.md) | E1 rent generate |
| [05-01-build-rank-packet-from-a-spike.md](design/05-01-build-rank-packet-from-a-spike.md) | E2 packet builder (draft) |

Tech notes live in `tech-notes/`. Open follow-ups live in [`tech-debt/`](tech-debt/README.md).

| Tech note | File |
|---|---|
| The stored spike waits | [01-the-stored-spike-waits.md](tech-notes/01-the-stored-spike-waits.md) |
| MySQL in Docker for store tests | [02-mysql-in-docker-for-store-tests.md](tech-notes/02-mysql-in-docker-for-store-tests.md) |
| DB lock: same process vs two instances | [06-db-lock-same-process-vs-two-instances.md](tech-notes/06-db-lock-same-process-vs-two-instances.md) |
| Cite or drop the model reply | [07-cite-or-drop-model-reply.md](tech-notes/07-cite-or-drop-model-reply.md) |
| Service owns the query | [08-service-owns-the-query.md](tech-notes/08-service-owns-the-query.md) |
| System feeds facts; model ranks | [09-system-feeds-all-facts-model-ranks-no-LLM-decide-query-to-get-data.md](tech-notes/09-system-feeds-all-facts-model-ranks-no-LLM-decide-query-to-get-data.md) |

| Tech debt | File |
|---|---|
| `product_name` MySQL collation | [01-product-name-mysql-collation.md](tech-debt/01-product-name-mysql-collation.md) |
| `created_at` DATETIME vs Instant / UTC | [02-created-at-datetime-vs-instant-utc.md](tech-debt/02-created-at-datetime-vs-instant-utc.md) |
| Repeat check scales with spike history | [03-repeat-check-scales-with-spike-history.md](tech-debt/03-repeat-check-scales-with-spike-history.md) |
| Fold V8/V9 schema into V5/V6 mock seed | [04-fold-v8-v9-schema-into-v5-v6-mock-seed.md](tech-debt/04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) |
