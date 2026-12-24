# Tech debt — Checkstyle hygiene and style gate

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-23  
**Logged by:** Jonathan  
**Status:** Open — **not** a merge blocker for E4 (`07-01`)  
**Files:** `case/services/case-api/pom.xml` (no style tool today)

    10|## Debt

`case-api` has no style tool. `pom.xml` has no Checkstyle, PMD, SpotBugs, Spotless, or google-java-format plugin. Naming and method-structure rules live only in the `pr-reviewer` subagent prompt (`case/.cursor/agents/pr-reviewer.md`, items 7–10). A model reviewer checks judgment, not mechanical rules.

Adding Checkstyle now would scan all existing Java files. The build would fail on old code, not only on the new PR.

    20|## Pay by

**Trigger:** After `07-01` merges to `develop`, in a separate hygiene PR.

1. Choose the rule set. Decide between Google Java style and a short custom config. Write the decision in this file.
2. Run Spotless once to format the whole `case-api` source tree in one clean commit. Do not mix formatting with feature code.
3. Add Checkstyle with a small rule set: naming, unused imports, and line length. Do not require Javadoc yet.
4. Start in report-only mode (`failOnViolation` set to `false`). Fix the remaining warnings in a follow-up PR.
5. Flip `failOnViolation` to `true` once the warning count is zero. Run it in CI on every PR.
6. Keep items 7–10 in `pr-reviewer.md` for design judgment. Remove any item that Checkstyle now enforces.

## Close when

- `mvn verify` in `case-api` runs Checkstyle, and the build fails on a new naming or import violation.
- The `develop` branch has zero Checkstyle violations.
- `pr-reviewer.md` no longer repeats mechanical rules that Checkstyle enforces.

## Not this debt

- `07-01` (`07-01-the-top-cause-must-cite-packet-evidence.md`) — this cut does not add a style tool.
- Method structure and placement judgment — stays with the reviewer subagent.
