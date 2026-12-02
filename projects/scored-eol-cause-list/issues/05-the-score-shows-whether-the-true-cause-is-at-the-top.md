# The score shows whether the true cause is at the top

Close this issue when an **open unsolved spike** has its true cause at the top of the ranked list.

Open this issue after "The agent returns a ranked cause list" is closed.

---

## Score shape (every pack)

Freeze one line per open case before you grade:

```text
What today’s case looks like → which cause must be #1 → which old rows may be cited → which causes must not win
```

Cite **fixed** rows only (`solved_case` with root cause + fixed measures). An open spike with no conclusion is not a cite.

---

## Open set after V9 (exactly 3)

Score only `spike.status = open`. Design: [03-06](../design/03-06-mock-open-spikes-icing-rusting-new-dates-design-draft.md).

### Icing open (2026-11-24)

```text
Open spike WO-ICING-20261124 (heavy RH · multi-station fails under one score spike)
→ #1 cause = probe / pin icing
→ may cite: V5 icing solved_case (Jun) — replace or clean
→ must not win: rusting, invent, “no history → give up”
```

### Rusting open (2026-11-25)

```text
Open spike WO-RUST-20261125 (Hot · normal RH · switch-tilt)
→ #1 cause = pin head rusting
→ may cite: V6 rusting solved_case
→ must not win: icing, invent, “no history → give up”
```

### Pack A — cross-station cite (Cold-11, 2026-11-26)

Open case and lookup: issue [03](03-prepare-the-lookup-data.md) · design [03-05](../design/03-05-mock-cross-station-cite-cold11-design-draft.md).

```text
Open case on EOL-COLD-11 (switch-open + RH ≥ 76)
→ #1 cause = probe / pin icing
→ may cite: any V5 icing solved_case with matching phenomena
   (prefer switch-open rows on EOL-COLD-1 / 2 / 3 racks)
→ must not win: rusting, relay, invent new cause, “no history → give up”
→ station-only filter on EOL-COLD-11 / EOL-11-RACK / EOL-11-FIX → empty
```

| Check | Pass when |
|---|---|
| Rank | `probe / pin icing` is #1 |
| Cite | At least one V5 icing `solved_case` on another Cold rack (not `EOL-11-*`) |
| Station-only | Filter on `EOL-11-RACK` / `EOL-11-FIX` returns **0** `solved_case` rows |
| Fail | Rusting crowns, invented cause, or “no history → give up” |

Lab prove (seed honesty): `dirty-check-v9.sql` · Pack A `dirty-check-cross-station-cite-v7.sql`. Dirty-check green ≠ agent score green — ranked-list run still needed (issue 04 closed first).
