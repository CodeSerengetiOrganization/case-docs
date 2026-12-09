# Bring the lookup foundation onto develop

**Eng cut:** E0  
**Draft author:** Elon (2026-12-07)  
**AC approve:** Kai before build  
**Continues:** [deprecated-03-prepare-the-lookup-data-deprecated.md](deprecated-03-prepare-the-lookup-data-deprecated.md) (pack rules)  
**Split plan:** [`project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md`](../../../../project-vector/notes/casepath/22-temporary-eng-cut-split-from-prototype.md)

The deprecated issue 03 defined the lookup set. The lab packs live on `feature/03-prototype-solved-case`. They are not on `origin/develop`.

This issue ports the **foundation only** onto `develop`: tables, Java access (repository / service / stand-in reader), spike status, and the seed packs the honesty path needs. No rented model. No packet builder. No rank API. No new UI.

`origin/develop` already holds the spike store (issue 02 / PR #6). Do not rebuild that store.

Close this issue when schema, access layer, and seeds are on `develop` and the checks below pass.

---

## What this issue takes from the prototype

Port by path or clean cherry-pick. Rewrite to the eng bar as you go. Branch from **updated `origin/develop`**, not from the fat proto tip.

| Take | Proto home | Design |
|---|---|---|
| `solved_case` table + Java | V2 · `solvedcase/` | [03-01](../design/03-01-solved-case-table-design.md) |
| Humidity tables + lab MES stand-in reader | V4 · `lab/messtandin/` | [03-02](../design/03-02-line-humidity-log-design.md) (CASE reads; lab stand-in until mes-api) |
| Spike `status` + open spikes + `solved_case.spike_id` link | V9 · `SpikeStatus` | [03-01](../design/03-01-solved-case-table-design.md) · [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md) |
| Icing / rusting / cross-station seed packs | V5–V8 (+ V9 status rows) | [03-03](../design/03-03-probe-pin-icing-mock-design.md) · [03-04](../design/03-04-mock-probe-pin-rusting-design.md) · [03-05](../design/03-05-mock-cross-station-cite-cold11-design.md) · pack rules [deprecated-03](deprecated-03-prepare-the-lookup-data-deprecated.md) |

After merge, Flyway on a clean MySQL must leave three open spikes queryable for pack days **2026-11-24**, **2026-11-25**, and **2026-11-26** (design [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md)). Fixed `solved_case` cite rows for those packs must exist. **Packet-bound seed naming:** follow [03-07](../design/03-07-eng-packet-bound-seed-naming.md) — ban `ICING` / `ICE` / `RUST` / `COLD` / `HOT` in ids that enter the later packet ([note 20](../../../../project-vector/notes/casepath/20-dirty-lab-rust-heavy-cite-volume.md) §7). Pack rules stay in the deprecated issue 03 note. Design prose may say “icing pack”; **stored values** must not leak.

---

## Out of scope

| Leave out | Why / where it goes |
|---|---|
| Spike store rebuild (V1, report API, basic UI) | Already on `origin/develop` |
| `spike_try` table + Java | Not on the honesty critical path; own cut later if needed |
| Live close (`confirm` + `spike_condition = stopped` → `solved_case` + `status = solved`) | Needs `spike_try`; design + AC in [03-01](../design/03-01-solved-case-table-design.md) § Close-path ownership — **not** this E0 PR |
| `LlmClient` / Gemini / API key path | Eng cut E1 |
| `RankPacketBuilder` + packet resources | Eng cut E2 |
| Rank-from-spike / lab LLM endpoints | Eng cut E3 |
| Post-generate cite gate | Eng cut E4 |
| Dirty `*-rust-heavy*.txt` lab packets | Stay on proto museum |
| Extra UI / “rank this spike” screen | Eng cut E6 after E4 |
| Pack-rule DB productization | After honesty gate |
| Scoring harness | [deprecated-05](deprecated-05-the-score-shows-whether-the-true-cause-is-at-the-top.md) |
| MES product humidity DDL + read API | [a-mes-docs deferred/01](../../../../a-mes-docs/requirements/deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md) — not this PR |
| Replace CASE lab humidity stand-in with mes-api | [tech-debt/07](../tech-debt/07-replace-lab-humidity-stand-in-with-mes-api.md) — after MES deferred 01 |

LLM, packet builder, rank API, and dirty rust-heavy packets stay out of this PR. That scope lives in Out of scope above and in the PR review — not in the checks below.

---

## Acceptance criteria

Kai approves these checks before build. Each pull request maps every check to an automated test in the PR description. Prefer tests that call the Java access layer this issue ports, not hand SQL alone.

1. **Do:** After Flyway on a clean database, load open spikes for pack days **2026-11-24**, **2026-11-25**, and **2026-11-26** through the spike access path (repository / service) with `status` support.
   **Result:** Each day has one `spike` with `status = open`, failed-result rows bound to that spike, and the station / phenomena facts in design [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md). Work-order and packet-bound equipment strings follow [03-07](../design/03-07-eng-packet-bound-seed-naming.md) (no `ICING` / `ICE` / `RUST` / `COLD` / `HOT`).

2. **Do:** Through the `solved_case` access path, load fixed cite rows for the 2026-11-24 and 2026-11-25 packs’ history (Jun/Jul cite sets). Through the same path, filter the Pack A open-case station / rack / fixture ids (neutral ids after rename; design [03-05](../design/03-05-mock-cross-station-cite-cold11-design.md) — proto used the `EOL-*-11` family).
   **Result:** Those packs return fixed cite rows. The Pack A equipment filter returns **zero** rows (cross-station rule in [deprecated-03](deprecated-03-prepare-the-lookup-data-deprecated.md)). Cite ids and other packet-bound `solved_case` strings follow [03-07](../design/03-07-eng-packet-bound-seed-naming.md).

3. **Do:** Through the lab MES humidity stand-in reader, read Work Center `AEL-02` for the 2026-11-24 open-spike time window (designs [03-02](../design/03-02-line-humidity-log-design.md), [03-03](../design/03-03-probe-pin-icing-mock-design.md)).
   **Result:** The reader returns at least one humidity reading in that window. CASE does not invent RH when no row exists.

4. **Do:** Scan packet-bound seed fields this issue ports against the ban list in [03-07](../design/03-07-eng-packet-bound-seed-naming.md).
   **Result:** No banned substring in WO, equipment, cite/doc, or fixture ids. Proto `WO-ICING-*` / `WO-RUST-*` / `SC-ICE-*` / `*-RUST-*` / `EOL-COLD-*` / `EOL-HOT-*` must be renamed on the eng port — do not copy the leak onto `develop`.

---

## Done when

- Checks 1–4 pass on a PR into `develop`.
- Tables, Java access, and the three open lab spikes exist on `develop`, not only on the proto branch.
- The next eng cut can be E1 (rent the reasoner) or E2 (own the packet) without inventing schema.
