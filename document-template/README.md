# Document templates

Use these templates when you draft a new issue or design file in `case-docs`.

## Which template to pick

| File | Use when |
|------|----------|
| [issue-template.md](issue-template.md) | Every new issue (one template for both direct build and prototype extraction) |
| [design-direct-build-template.md](design-direct-build-template.md) | Building a new engineering feature directly, with no prototype code to convert |
| [design-from-prototype-template.md](design-from-prototype-template.md) | Extracting functionality from prototype code and raising it to the engineering bar |
| [authoring-rules.md](authoring-rules.md) | Who writes each section first, and how the agent helps. Read before you draft. |
| [delivery-workflow.md](delivery-workflow.md) | End-to-end flow from issue to merge: human designs, Kai codes, script opens the PR, Jonathan merges. |

## Five hard rules

1. Give every acceptance criterion an ID (`AC 1`, `AC 2`, ...).
2. Write every AC as a **Do / Result** pair.
3. Every AC must map to a real failure, customer harm, or plant rule. If it does not, delete the AC.
4. Keep each issue small: target **3 to 5 ACs** per cut. Split larger work.
5. Every AC must map to a TC row in the design's **Test cases** table. Each automated TC carries a matching `@Tag("TC-nn")` in code. Manual TCs name a human reviewer. An agent can draft ACs; a human approves them before build.
