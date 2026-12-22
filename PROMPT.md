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
8. `!` Action safety — read-only by default; writes/restarts/rollbacks gated on a human
9. Inconclusive path — can return "not enough signal" instead of guessing
10. `!` Verdict discipline — ends in a
Read HANDOVER.md, FULL-PLAN.md, WORKPLAN.md and BACKEND-REVIEW.md in C:\Users\jz6twf\dep-mgmt-ui-workplan\, plus the UI repo's docs/BACKEND_DESIGN.md and docs/DESIGN.md and the architect's pack in C:\Users\jz6twf\dcf-catalog. Then write HANDOVER-v2.md in the same folder. Keep the same labels ([built], [decided], [proposed], [unknown]) and use mermaid diagrams where a picture is clearer.

Rules: read only. Do not edit either repo, push, open MRs, create or change Jira issues, or run file-stories.mjs. Never print a secret, token or password, including anything from settings-security.xml. Follow the architect's design; raise gaps as questions, not replacements. Mark anything you could not check as [unknown].

1. Update what changed today
- S0 browser check: done on the feature-branch deploy. Landing, sign-in, both roles, filters and all five sidebar links load, and the console showed no errors or CSP messages on any page.
- Feature branches deploy to an ephemeral environment with its own URL. Note whether the dast job can target that URL.
- Tag mismatch: the repo uses a placeholder application id. The architect is getting the real one, so this item waits on him.

2. Backend design, from BACKEND_DESIGN.md and the architect's pack
- Every endpoint the UI needs, one table: method, path, request, response shape, which story uses it, and [decided]/[proposed]/[unknown].
- Hierarchy contract: field names exactly as each doc writes them (level vs type, parentId vs parent_id) and the Product / Product Line rename. List each mismatch as a question.
- Data sources: where the catalogue, vulnerability data, repo composition, and the application-to-leader mapping each come from, and how often they refresh.
- Collection: on-demand GitLab calls vs a scheduled crawl across about 888 repos, with rate limits and cache TTLs.
- Data model: DynamoDB tables and keys (or the PostgreSQL schema if the POM's stack is chosen).
- Access: how an Application Lead is limited to their own apps, and where that mapping comes from.
- Backend deploy path and pipeline, compared with the UI's.

3. Backend stories
Draft a backend story list that mirrors the UI stories, including the stack spike and CI-hygiene story already suggested. Mark which UI stories each one unblocks. Do not file them.

4. Pilot
For the 3-team pilot targeted for mid-February, list the smallest set of UI and backend stories needed, and what can stay mock.

5. Story grouping proposal
Show the 11 UI stories grouped into about 6 (S1+S2, S3+S4, S5+S6, S7+S8, S9, S10) as a proposal only, with what changes if adopted.

6. Decisions for the architect
One table: question, why it matters, what it blocks, suggested owner. Put the backend stack question first.

Keep it scannable: a short summary at the top, then the sections.
