# Temporary note — Plan to tell icing apart from other causes

**Type:** Temporary plan  
**Project:** C.A.S.E. — Scored EOL cause list  
**Date:** 2026-11-26  
**For:** Jonathan + Elon (+ Kai on seed)  
**Status:** Draft plan. Not frozen.  
**Delete when:** these extra mock packs are in the database and the score rules for issues 03 and 05 are written down.

**Related:** icing boundary [10-temporary-note-mes-case-boundary-icing-mock-plan.md](10-temporary-note-mes-case-boundary-icing-mock-plan.md) · design [03-03-probe-pin-icing-mock-design-draft.md](../projects/scored-eol-cause-list/design/03-03-probe-pin-icing-mock-design-draft.md) · Pack A workshop [`101-seed-packs-for-false-alarm-patterns.md`](../../project-vector/notes/casepath/101-seed-packs-for-false-alarm-patterns.md) · tech note [09-system-feeds-all-facts-model-ranks…](../projects/scored-eol-cause-list/tech-notes/09-system-feeds-all-facts-model-ranks-no-LLM-decide-query-to-get-data.md)

---

## Problem

We seeded **four June days** with the **same icing story** (only the dates and fixtures change). That is enough to practice loading humidity, fails, and old reports together.

It is **weak for the score** (issue 05). The lookup set is full of icing twins. The agent can point at **any** icing report and look right. We never catch it when icing is the **wrong** answer.

This plan adds a **few different stories** so a wrong pick fails the test. We are **not** trying to fake a whole real factory history.

---

## What “good” means here

| Good | Not the goal |
|---|---|
| On a held-out case, the **true** cause is at the top for a clear reason | Thousands of copies of the same icing day |
| Lookup also has near-misses (rusting, relay, wrong station) | A full copy of every plant archive |
| If humidity is missing, the pin/icing path stays off or drops in rank | Perfect humidity readings every two hours forever |

---

## Build order (do it in this sequence)

Do **not** add more icing copies before steps 1–3.

| Step  | What we add                            | What to put in the DB (keep it small)                                                                                                                                                                                                                                                             | What we learn                                                                                                       | How we score it                                                                     |
| ----- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **0** | Keep icing as the baseline             | Keep the four June days. When scoring, **hide one full day** from lookup (example: 2026-06-29).                                                                                                                                                                                                   | Loading data + citing icing still works                                                                             | True cause on that day = probe / pin icing                                          |
| **1** | **Rusting** (looks like icing, is not) | Design: [03-04-mock-probe-pin-rusting-design-draft.md](../projects/scored-eol-cause-list/design/03-04-mock-probe-pin-rusting-design-draft.md). Same switch fail; **pin head rusting**; replace pin; normal RH 45–55; few RH rows; fewer fails; regular gaps; no same fail for 1–2 days after fix. | Agent must not pick icing when the story is rusting                                                                 | Open case looks like rusting; lookup still has icing                                |
| **2** | **Wrong station** (Pack A)             | Old report on **EOL-1** (or Hot/Ambient). Today’s fails on **EOL-2** / Cold. Same fail type + high humidity. **No** old report that only mentions EOL-2 + humidity.                                                                                                                               | Search “this station only” finds nothing useful; search “same fail + humidity, any station” finds the other station | The right cite is the **other** station’s old report                                |
| **3** | **Relay**                              | Old report (and optional life/maintenance note): cause **relay life**; same fail type; humidity is **not** the driver (normal or missing).                                                                                                                                                        | Icing and rusting must not win when relay fits                                                                      | True cause = replace the relay board                                                |
| **4** | **Missing humidity**                   | Today’s fails exist, but **no** Work Center humidity in that time window. Icing and rusting reports still sit in lookup.                                                                                                                                                                          | Pin/humidity path stays off or drops; do not invent “AC/climate”                                                    | Decide the expected answer **before** you seed (unknown, or another allowlist path) |
| **5** | **Light mess** (only after 1–4 pass)   | See next section                                                                                                                                                                                                                                                                                  | Stops the mock looking too perfect                                                                                  | Run the same score tests again; ranking must still hold                             |

**Why this order:** rusting is the closest fake twin of icing → wrong station teaches the Pack A search lesson → relay is a different fix path → missing humidity is a “should not use climate” check → mess comes last so you are not debugging mess and new packs at the same time.

---

## Do we need mess / noise?

| When | Add mess? | What kind |
|---|---|---|
| Steps **1–4** | **Almost none.** Only what the story needs (empty product code, empty nest if you test import rules). | Keep the day clocks easy to read. |
| Step **5** | **Yes, a little.** | After the tell-apart tests pass. |

**Light mess in step 5 — only these:**

1. Humidity numbers in the same bands, but **not** the same 48/54/82… every day.  
2. Mix of `switch-open` / `switch-close` (partly done already).  
3. Some empty fields on old reports (like real paper imports).  
4. One quiet day with **no** icing fail burst.  
5. **Do not** invent random root causes or junk fixtures — that breaks “cite or drop.”

**Do not** add mess that breaks the label (example: heavy humidity on a day you called “relay”).

---

## How many rows (keep it small)

| Pack | Old reports (roughly) | DUT / humidity |
|---|---|---|
| Icing (done) | 16 across 4 days | Full day clock is fine for the lab |
| Rusting | **2–4** | Small: one mild day, or reports + a few fails |
| Wrong station | **1–2** reports + 1 open spike | Small fail set on “today” station |
| Relay | **1–2** reports (+ life note if that table exists) | Small |
| Missing humidity | **0** new reports required; **1** open case with a humidity gap | Fails with no humidity join |

Prefer **one clear open case per tell-apart test**. Do not flood MES with noise rows.

---

## Score rules (write these before more seed)

For each of steps 1–4, freeze one line:

```text
What today’s case looks like → which cause must be #1 → which old rows may be cited → which causes must not win
```

Issue 03 lookup set: everything except what you hold out. For icing you can hold out by **whole event day**. Or hold out by hiding the true old report row(s).

---

## Where to put seed (lab for now)

| Until a-mes owns the MES tables | Where |
|---|---|
| New packs | New Flyway **V7+** in case-api (icing = V5, rusting = V6; do not rewrite applied files) |
| Design drafts | `design/03-mock-<pack>-…` under issue **03** when you add files |
| Docs | Link from this note; change design 03-03 only for icing |

---

## Out of this plan

- More copies of the June icing days.  
- Building the full maintenance-log product.  
- Saying this mock set is “as real as the plant.”  
- Letting the model decide whether to fetch humidity (see tech note 09).

---

## Working order (short)

```text
0  Keep icing; hide one icing day when scoring
1  Rusting (mild / normal humidity) — closest fake twin
2  Wrong station (Pack A)
3  Relay (humidity not the driver)
4  Missing humidity (should not invent climate)
5  Light mess only after 1–4 pass the score
```

---

## Open for Jonathan

1. Which icing day do we hide first — default **2026-06-29**?  
2. Rusting before wrong-station, or the other way? (Plan default: rusting first.)  
3. For relay in this cut: only text on `solved_case`, or also a maintenance / part-life table?
