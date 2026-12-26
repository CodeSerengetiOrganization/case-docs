# Tech debt — Scored EOL cause list

Open follow-ups that are not merge blockers for the current issue.  
Decided learning stays in [tech-notes/](../tech-notes/).

| # | Debt | Status |
|---|------|--------|
| 01 | [`product_name` MySQL collation vs identity](01-product-name-mysql-collation.md) | Open |
| 02 | [`created_at` DATETIME vs Instant / UTC](02-created-at-datetime-vs-instant-utc.md) | Open |
| 03 | [Repeat check scales with spike history](03-repeat-check-scales-with-spike-history.md) | Open |
| 04 | [Fold V8/V9 schema into V5/V6 mock seed](04-fold-v8-v9-schema-into-v5-v6-mock-seed.md) | Open |
| 05 | [Systematic lab equipment id rename (`BCM-EOL-*`)](05-systematic-lab-equipment-id-rename.md) | Open |
| 06 | [Candidate causes from plant experience](06-candidate-causes-from-plant-experience.md) | Open |
| 07 | [Replace lab humidity stand-in with mes-api](07-replace-lab-humidity-stand-in-with-mes-api.md) | Open — after MES deferred humidity ticket |
| 08 | [Plant id scrub for the model, remap for the UI](08-plant-id-scrub-for-model-remap-for-ui.md) | Open — Option B locked; not an E2 blocker |
| 09 | [Hardcoded database credentials in `application.properties`](09-hardcoded-db-credentials-in-application-properties.md) | Open — not an E3 blocker |
| 10 | [Checkstyle hygiene and style gate](10-checkstyle-hygiene-and-pr-reviewer-style-gate.md) | Open — after `07-01`; separate hygiene PR |
