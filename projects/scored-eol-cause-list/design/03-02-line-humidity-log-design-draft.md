# Line humidity log — CASE consumer note

Issue: [03-prepare-the-lookup-data.md](../issues/03-prepare-the-lookup-data.md)

**Status:** Draft. CASE-facing pointer. **Not** the MES column SoT.

**MES SoT:** [`a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md).

MES owns `humidity_sensor` and `line_humidity_log`. CASE **reads** them. CASE does not invent humidity columns here.

## What CASE needs from this log

Ambient relative humidity for the Work Center (example `AEL-02`). Not chamber. Not warehouse. Not a column on `spike` or `spike_failed_result`.

The pin / humidity rule stays off until a matching MES row exists for that Work Center and time.

Humidity home for Pack A: [`101-seed-packs-for-false-alarm-patterns.md`](../../../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md) · category in [`102-seed-table-structure-and-categories.md`](../../../../project-vector/notes/casepath/102-seed-table-structure-and-categories.md).

## Value format (consumer)

CASE expects the int percent form: `38`, not `0.38`, not `38%`. Unit is **% RH(relative humidity)** in the glossary.

## Out of scope (CASE)

- Owning or migrating the humidity tables.
- Per-station or per-rack humidity.
- Chamber temperature.
- New humidity columns on `spike` or `spike_failed_result`.
