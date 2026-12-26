# Authoring rules: human leads, agent drafts

Use this rule for every issue and design file in `case-docs`. The engineer owns the intent. The agent drafts tables and checks wording.

## Who writes what

| Section | Engineer writes first | Agent's role | Why |
|---|---|---|---|
| **Issue: title, "Depends on", terms** | Yes | Check that terms are defined | The engineer knows the dependency chain. |
| **Issue: In scope** | Yes | Flag gaps only | Scope is a business choice. |
| **Issue: Out of scope** | Yes | Suggest what a developer could build by mistake | The engineer decides what to refuse. |
| **Issue: AC Do/Result** | Yes, every line | Flag vague words and untestable results | An AC is a promise to the plant. |
| **Issue: Lessons from prototype** | Yes | Format into the table | The engineer reads the prototype. |
| **Design: Axioms** | Yes, engineer only | None | These are non-negotiable rules. |
| **Design: Approach (3 steps)** | Yes | Expand after the engineer approves | The engineer chooses the architecture. |
| **Design: Delete / Keep from prototype** | Yes, engineer only | None | The engineer judges the prototype. |
| **Design: Prototype gaps** | The engineer reads the code | List possible gaps; the engineer verifies each one | Code reading is the engineer's job. |
| **Design: Package, types, files** | No | Draft from the approved Approach | Mechanical. The engineer approves the list. |
| **Design: Error responses** | The engineer picks the status for each case | Draft the table | Status codes are business rules. |
| **Design: Test cases** | The engineer checks each row | Draft one row per AC | Each test must check the harm, not an easy path. |
| **Design: Closed / Open choices** | Yes, engineer only | None | Decisions stay with the engineer. |
| **Done when** | Yes | Tighten wording | The engineer defines success. |

## Three rules

1. **Write first, then challenge.** The engineer writes the first draft. Then the agent asks questions. Example: "What is ambiguous in AC 2?" or "Which edge case is missing?" The agent does not write the AC.
2. **Mark every AI-drafted line.** Start the line with `[AI]`. Remove the tag only after the engineer reads the line and agrees with it.
3. **Quiz before build.** Close the agent window. Explain each AC in your own words. If you cannot explain an AC, rewrite it before build.

4. **Link every test by ID.** Each test row has a TC ID (`TC-01`). The same ID goes in the test's `@Tag`. A CI check fails the build when a TC has no test, a test has no TC row, or an AC has no TC row. Comments do not count as a link.

**Test:** If you cannot say why a row exists, delete the row.

## Never delegate to the agent

- Axioms
- Acceptance criteria (the Do/Result text)
- Out of scope
- Delete and Keep lists from the prototype
- Closed and Open choices
