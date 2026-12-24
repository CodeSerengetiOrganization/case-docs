# <Short title: what must be true>

**Eng cut:** E<n>  
**AC approve:** Kai approves these AC before build.  
**Depends on:** E<n-1>. <One sentence on what the prior cut already provides.>  
**Split plan:** <link or remove if none>  
**Prototype decision:** <link or remove if direct build>  
**Tech note:** <link or remove if none>

<2–4 short sentences stating the problem and any term the reader must know.>

## Lessons from the prototype (optional — delete this section for a direct build)

Checked against `develop` after [PR #<n>](<url>).

| Lesson | Apply here | Status on `develop` |
|--------|------------|---------------------|
| <What failed or worked in the prototype> | <How this cut enforces it> | Open / Partial / Held |

## In scope

- <Concrete behavior 1>
- <Concrete behavior 2>
- <Concrete behavior 3>

## Out of scope

Only list items a developer can build by mistake in this cut.

| Leave | Where |
|-------|-------|
| <Out-of-scope item> | <Later cut or "Not planned"> |

## Acceptance criteria

Kai approves these checks before build. Target 3–5 ACs. Every AC must protect against a real failure, customer harm, or plant rule.

**AC 1**  
**Do:** <Exact input or action.>  
**Result:** <Observable output or state change.>

**AC 2**  
**Do:** <Exact input or action.>  
**Result:** <Observable output or state change.>

**AC 3**  
**Do:** <Exact input or action.>  
**Result:** <Observable output or state change.>

## Done when

Checks 1–<N> pass on `develop`. <One sentence on what this cut unlocks next.>
