# <Short title matching the issue>

Issue: [<issue-file>.md](../issues/<issue-file>.md)  
**Eng cut:** E<n>  
**Status:** Draft. <Name> fills the content.  
**AC approve:** Kai before build  
**Tech notes:** <links or none>  
**Prior cut:** [<prior-design>.md](<prior-design>.md)

This is a direct engineering build. There is no prototype code for this functionality.

## Axioms

1. <Non-negotiable rule 1>
2. <Non-negotiable rule 2>

The irreducible contract is: <input> → <core step> → <output>.

## Approach

<Concrete technical design: where the code lives, control flow, and deterministic gates. Keep each rule explicit so a reviewer can reject a PR that breaks it.>

1. <Step 1>
2. <Step 2>
3. <Step 3>

### Package and types

| Type | Role |
|------|------|
| `<ClassName>` | <Single responsibility> |

### Dependencies (already on `develop`)

| Dependency | Use |
|------------|-----|
| E<n-1> | <Class or endpoint this cut calls> |

### Request and response

<Endpoint, payload shape, or method signature. Include a short JSON example if helpful.>

### Error responses

| Cause | Exception | Status | `message` |
|-------|-----------|--------|-----------|
| <Failure case> | `<ExceptionType>` | `<HTTP status>` | `<Fixed message; never leak raw internal errors>` |

## Test cases

Every issue AC must appear in at least one row below. Every row has a TC ID. CI checks that each TC ID has a matching test tag.

| TC | Test case | Test type | Setup | Result | AC |
|----|-----------|-----------|-------|--------|----|
| TC-01 | `<testMethodName_1>` | Unit / Integration / Manual | <Fixture or input> | <Expected assertion> | AC 1 |
| TC-02 | `<testMethodName_2>` | Unit / Integration / Manual | <Fixture or input> | <Expected assertion> | AC 2 |
| TC-03 | `<testMethodName_3>` | Unit / Integration / Manual | <Fixture or input> | <Expected assertion> | AC 3 |

**Tagging rule (JUnit 5):**

- Each automated test carries its TC tag and its AC tag. Example: `@Tag("TC-01")` and `@Tag("AC-01")`.
- The table writes `AC 1`. The tag writes `AC-01`. Same AC, two formats.
- Manual rows have no tag. Name the reviewer in the Result column.
- Do not rename a test without keeping its TC tag.
- Approved TC IDs never change. A new test gets a new TC ID.

## Files this cut adds or edits

| Action | What |
|--------|------|
| Add | `<path/to/NewFile.java>` |
| Edit | `<path/to/ExistingFile.java>` |

## Out of scope

| Leave | Where |
|-------|-------|
| <Item a developer might build by mistake> | <Later cut> |

## Closed choices

- <Decision already made; PR must not change it.>

## Open choices

- <Open item for review before build, or "None.">

## Done when

All test cases above pass in CI, Kai approves the PR, and the cut merges to `develop`.
