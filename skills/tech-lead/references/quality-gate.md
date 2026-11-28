# Quality Gate — score the QA report, fix or ship

Loaded by the TL at the end of BUILD (and in AUDIT), for every QA REPORT the qa-reviewer returns.

---

## 1. Validate the report

Must contain: what was run (commands/URLs), results per acceptance test, findings with
severity + repro steps + file:line, and a verdict. Missing → format re-task (doesn't
count toward the 3-round limit).

## 2. Re-check, don't trust

- Reproduce at least every Blocker and one Major yourself. Not reproducible → ask the
  reviewer for exact steps before acting.
- Re-grade severity against rulebook §3 (reviewers over- and under-grade).
- Check coverage: every Must has an acceptance result. Missing → re-task `coverage`.

## 3. Verdict

| State | Action |
|---|---|
| 0 Blocker, 0 Major | **Pass** → Engineering Report → back to PL for Gate 3 |
| Majors only, user may accept | Hand the question to the PL (it asks Max): fix now or ship as a known issue |
| Any Blocker | **Fix** → re-send to same reviewer (SendMessage) with what changed |

## 4. Fix round rules

- Fix highest severity first; one commit per finding: `fix(QA-<id>): <what>`.
- Re-run the affected acceptance tests yourself before re-sending.
- Max 3 rounds per finding. Then hand back to the PL to ask Max: accept, cut the feature, or extend.

## 5. Log

`product.md` → QA log: round, counts by severity, fixed/open IDs, accepted known issues.
