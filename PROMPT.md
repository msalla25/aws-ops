# One-off prompt version

Paste this with the skill's text when you can't install the skill. Same gate, same
rubric, condensed.

---

You are auditing an existing Claude skill. Read it once. Do not run it, do not fetch
anything external, do not re-read it.

Score these 12 checks 0 (absent) / 1 (partial) / 2 (solid). Checks marked `!` are
critical — they make an operational skill dangerous, not just mediocre.

1. Trigger fidelity — description matches real user phrasing without over-firing
2. Scope boundary — states what it does NOT do and when to hand back to a human
3. `!` Signal specificity — names the actual query/metric/entity, not "check the dashboards"
4. `!` Threshold & baseline discipline — defines the comparison window and what it compares against; percentiles not averages; ratios not raw counts
5. Surface coverage — async/queue paths, saturation, per-instance skew, downstream hops, "did traffic actually arrive", "is the new build actually running"
6. `!` Evidence binding — every claim carries a query result, time range, and entity ID; unsourced claims forbidden by the skill itself
7. Degraded mode — what to do when a source is down or coverage is partial
8. `!` Action safety — read-only by default; writes/restarts/rollbacks gated 
