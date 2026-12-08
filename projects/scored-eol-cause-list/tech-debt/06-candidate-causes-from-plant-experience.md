# Tech debt — Candidate causes from plant experience (not only a static pack file)

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-05  
**Logged by:** Elon (Jonathan asked)  
**Status:** Open — not a merge blocker for issue 04b Slice B  
**Close when:** There is a named path to refresh the candidate-cause allowlist from plant experience (human review and/or past closed cases), while the live rank path still loads a **versioned allowlist** — not `SELECT DISTINCT root_cause` on each call.

Related: [`15-04b-spring-boot-calls-gemini.md`](../../../../project-vector/notes/casepath/15-04b-spring-boot-calls-gemini.md) (Slice B uses `packet/candidates.txt`) · issue [`04-the-agent-returns-a-ranked-cause-list`](../issues/04-the-agent-returns-a-ranked-cause-list.md)

## Debt

Slice B freezes candidate causes as classpath `packet/candidates.txt` (icing / rusting / relay / unknown). That is correct for the prototype: the model **ranks**; CASE **owns** who is on the list.

Bigger picture: that list is **extracted plant experience** — engineer judgment plus patterns from past solved cases and packs. Today that experience is hand-copied into a file. There is no process or job to promote new root-cause names into the allowlist, or to retire dead ones, without editing the snippet by hand.

## Why it is debt, not a Slice B bug

- Live gate needs a stable allowlist (“rank these; do not add new names”).
- Auto-building the list from `solved_case.root_cause` on each request would smuggle answer vocabulary from the store and drift daily.
- Hand file is enough to prove DB packet → Gemini for icing `#1`.

## Decision still required (pay the debt)

| Step | Action |
|------|--------|
| 1 | Keep live path: versioned allowlist (file now; table or config later). |
| 2 | Define **who** may add/remove a candidate (plant engineer / pack owner). |
| 3 | Optional assist: offline job or review UI that **proposes** candidates from closed `solved_case` / pack notes — human confirms before release. |
| 4 | Do **not** close this debt by letting the rented model invent new cause names outside the allowlist. |

## Suggested trigger to pay

- Second product family needs a different cause list, or  
- Engineers repeatedly edit `candidates.txt` by hand after each new root cause, or  
- Issue 04 product path needs multi-pack allowlists.

## Out of scope for this debt

- Slice B implement of `RankPacketBuilder`  
- Cite-or-drop (tech note 07)  
- Teaching the model general physics outside the packet  
