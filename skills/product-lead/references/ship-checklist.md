# Ship Checklist — Gate 3, deploy, hand over, retro

Loaded by the PL at Step 10.

---

## 1. Gate 3 message (always wait for an explicit yes)

```
SHIP — <name> v<version>
Where: <Apps Script web app / Vercel / artifact / local>
Who can access: <only me / domain users / anyone with link / public>
What's in: <Musts + Shoulds shipped>
Known issues: <accepted Minors/Majors>
Rollback: <previous deployment / git tag>

Ship it?
```

## 2. Deploy by target

| Target | Steps |
|---|---|
| Apps Script | `clasp push` → `clasp deploy -d "v<x>"` (new version, keep previous ID for rollback) → set access as agreed → open `/exec` URL |
| Vercel/Next.js | Env vars set in dashboard → `vercel --prod` (or push to main if linked) → check build log |
| Claude Artifact | Publish via Artifact tool → open → confirm share level is what the user wants |
| Local tool | Install script / shortcut; run it once from a clean shell |

Tag the release: `git tag v<version>`. Never push to a remote without asking.

## 3. Smoke test the live thing

Open the live URL / run the installed tool. Do Job #1 once end to end with test data.
Check console errors. Screenshot as proof. If it fails → rollback, back to build loop.

## 4. Hand over

- `README.md`: what it is, stack, how to run locally, how to deploy, env vars/Script
  Properties (names only), where data lives.
- User guide: 5–10 lines in the end user's language (Vietnamese if the team is VN),
  plain words, the 3 jobs as steps.
- Fill `product.md` → Ship log.

## 5. Retro (5 minutes)

In `product.md` → Retro:
- What worked in the flow (keep)
- What slowed us (change)
- One rule to add to the rulebook or a reference file, if any — propose it to the user
  before editing the library copy.
Save durable, non-obvious lessons to memory (project or feedback type).

## 6. After ship

Remind the user of the success metric and when to check it (date). Offer a scheduled
check-in only if they want one.
