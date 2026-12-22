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


Read the backend repo's feature branch for OADE-6229 (the newest one with Lambda, API Gateway and DynamoDB). Compare it with develop and with docs/BACKEND_DESIGN.md in the UI repo. Then update REPO-OVERVIEW.md and ENDPOINTS.md, or write BACKEND-BRANCH-REVIEW.md if you'd rather not touch them.

Rules: read only. Do not push, merge, deploy, open MRs or touch Jira. Never print a secret, token, password or account credential. Mark anything you could not check as [unknown].

Background (the user's words, not checked): the root pom.xml on develop was copied from a test project used as a pilot. It is not a Spring Boot plan for this backend. Treat the stack as Python Lambda + API Gateway + DynamoDB unless the branch says otherwise, and say whether the pom is used by anything on the branch.

Cover:
1. Language and runtime of the Lambda, and how it is packaged and built.
2. Every API route on the branch: method, path, handler, what it returns. Map each to the 14 planned endpoints and say which exist, which are stubs, and which are missing.
3. DynamoDB: table names, keys, indexes, TTL, and how they compare with the proposed tables.
4. IAM: what each role and policy allows. Flag anything broader than read and write on its own tables, and any wildcard.
5. Terraform: which Ally modules and versions, the application id used, and the state key.
6. Pipeline: stages, what deploys from a feature branch, and whether the cat lines for the Maven settings files are still there.
7. GitLab access: how the token is fetched, and whose it is if that's visible.
8. Hierarchy contract: the field names it uses (type or level, parent_id or parentId).
9. What's left before the UI's API client can call it in dev.

Put a five-line summary at the top.
