# CASE delivery workflow: human designs, agent codes, human merges

Use this workflow for every CASE cut that goes to `develop`. Templates: [issue-template.md](issue-template.md), [design-direct-build-template.md](design-direct-build-template.md), [design-from-prototype-template.md](design-from-prototype-template.md). Writing rules: [authoring-rules.md](authoring-rules.md).

## Steps

| Step | Who or what | Output | Gate to move on |
|------|-------------|--------|-----------------|
| 1. Write the issue | Jonathan | Issue file with `AC 1..N` Do/Result pairs | Jonathan can explain each AC without the agent |
| 2. Approve the ACs | Approver (see open question 1) | Signed AC list | Approver signs before design starts |
| 3. Write the design | Jonathan drafts Axioms, Approach, file list, Closed and Open choices | Design file | Agent challenges the draft; Jonathan fixes each hole |
| 4. Approve the design | Approver (see open question 1) | Signed design | Approver signs before code starts |
| 5. Write the code | Kai (full-capability AI writer) | Branch with code and `@Tag("TC-nn")` tests | Build, lint, and tests pass locally |
| 6. Open the draft PR | Script or CI step, not an agent | Draft PR to `develop` | `git push` and `gh pr create` run after step 5 passes |
| 7. Run CI gates | GitHub Actions or the team's CI | Red or green status | Build, lint, tests, and AC-to-TC coverage check all green |
| 8. Review the PR | Optional reviewer agent (`readonly`, fresh context, different model), then Jonathan | PR comments, then a decision | Jonathan confirms the diff matches the ACs |
| 9. Merge | Jonathan | Merge to `develop` | Only Jonathan merges |

## Hard rules

1. **Kai never changes an AC or a design decision.** If the code needs a new decision, Kai stops and asks Jonathan.
2. **No agent merges.** No agent pushes to `main` or deploys to production.
3. **Retry cap.** If CI still fails after 3 fix attempts, Kai stops, writes a report on the PR, and Jonathan takes over.
4. **Deterministic steps stay deterministic.** Opening the PR and running CI are scripts and CI jobs. No LLM runs them.
5. **Reviewer agent is optional.** It comments. It does not approve or block the merge. Jonathan decides.
6. **Every AC has a TC.** The CI coverage check fails the build when an AC has no TC row or a TC has no test tag.

## Open questions

1. **Who approves the AC and the design?** The existing CASE files say "Kai approves" in the AC and design headers (for example, `07-01`). This workflow uses Kai as the AI writer. Decide one of these before the next cut:
   - Option A: Kai stays the AI writer. A different approver signs the AC and design. Update the headers in the templates.
   - Option B: Jonathan signs the AC and design. Kai writes code only. Update the headers in the templates and the existing `07` and `07-01` files.
2. **Should the reviewer agent run on every PR, or only on high-risk cuts?** Default: high-risk cuts only (plant release, cause verdict logic, refuse path).
3. **Which model runs the reviewer?** It must differ from the model that wrote the code.
