# Product Framer — idea → PRD

Loaded by the PL at Step 4. Output goes into `product.md` → `## PRD` and into Gate 1.

---

## 1. Problem statement

One sentence: **<user> needs to <job> because <pain today>, but <current workaround>
costs them <time/errors/money>.**

If you can't fill the "because" or "costs", the problem isn't clear — go back to intake.

## 2. Primary user

Name one real first user (role, not a persona fantasy): "Max's BO team lead, on a
laptop, 5×/day". Secondary users only if they change the design (e.g. an admin).

## 3. Jobs-to-be-done (max 3)

Format: **When <situation>, I want to <action>, so I can <outcome>.**
Rank them. Job #1 is the walking-skeleton target — if v1 only does Job #1 well, is it
still worth shipping? If no, the jobs are wrong.

## 4. Day-1 solution

One sentence, the provisional answer: "A mobile-friendly Apps Script form that writes
to the Visits sheet and shows today's visits." Subagents test and refine it — they don't
start from zero.

## 5. Scope — MoSCoW

- **Must** (3–5): without these Job #1 fails.
- **Should**: valuable, v1 if time allows.
- **Could**: parked.
- **Won't (v1)**: explicit non-goals. Always write at least 2 — they stop scope creep.

Test each Must: "If we cut it, does Job #1 still work?" If yes, it's a Should.

## 6. Success metric

Measurable and checkable within 2 weeks of ship: time per task, error rate, # of
users active, manual steps removed. Not "users love it".

## 7. Riskiest assumption

The one belief that, if false, makes the product pointless (e.g. "the team will enter
data on mobile"). Say how the first slice tests it.

## 8. Task plan for subagents

| Subagent | Ask | Needed because |
|---|---|---|
| prior-art-scout | Existing tools/templates/libs for job #1; build-vs-adopt | <auto-add rule hit> |
| ux-designer | Flows + screens for jobs 1–3, states, copy | <rule> |
| tech-lead (CONSULT) | 2–3 build options scored on tokens · UX · robustness · scalability → Tech Brief | always for MVP/Product |

Drop rows that no auto-add rule triggers. Quick tools usually need none.

## 9. Anti-patterns to catch

- Solution in disguise as a problem ("we need a dashboard") → ask what decision the
  dashboard drives.
- 10 Musts → force-rank; only 3–5 survive.
- No non-user named → product for "everyone" ships for no one.
- Success metric = feature shipped → ask what changes for the user.
