# Build Rulebook — single source of truth

Loaded first by the Product Lead and by every product subagent. If another file
conflicts with this one, this one wins.

---

## 1. Definition of done (a slice or a product)

A thing is **done** only when all are true:
1. It does the acceptance test written for it — and you **ran** it, in the real
   runtime (browser preview, Apps Script execution, CLI run), not just "it compiles".
2. Proof exists: test output, screenshot, or HTTP response — shown to the user.
3. No open **Blocker** or **Major** QA finding (§3).
4. It's committed (local git) with a clear message.
5. `product.md` is updated (slice status, decisions).

"Should work", "looks right", and "I've implemented" are not done.

## 2. Tiers

| Tier | Tests required | QA | Security pass |
|---|---|---|---|
| Quick tool | One manual check you actually run | Self-review | Only if it touches secrets/personal data |
| MVP | Acceptance test per slice (automated where the stack allows) | qa-reviewer, 1+ rounds | If personal data, auth, or public URL |
| Product | Unit tests on logic + acceptance per slice + one end-to-end path | qa-reviewer + `security-review` | Always |

## 3. Severity levels (QA findings)

| Level | Meaning | Ship? |
|---|---|---|
| **Blocker** | Job #1 fails, data loss/corruption, security hole, crash on main path | No |
| **Major** | A Must item broken, wrong output, unusable on mobile when mobile is in scope, a11y fail on the main flow | No (unless user accepts as known issue) |
| **Minor** | Should item broken, rough edge, confusing copy, slow but works | Yes, logged |
| **Polish** | Nice-to-have, visual nits | Yes, logged |

## 4. Evidence rules (for prior-art-scout and any library claim)

- Never cite a repo, library, star count, price, or API from memory. Open it and check.
- Star counts and versions are dated: write "as of YYYY-MM-DD".
- A library is "safe to adopt" only if: last commit < 6 months, license allows the use,
  and it's not abandoned (open issues being answered). Say which of these you checked.
- Never invent a function, parameter, or config key. If unsure, read the docs or the
  package source in `node_modules`/site-packages.

## 5. Stack defaults for Max (use unless the PRD says otherwise)

| Situation | Default | Why |
|---|---|---|
| Team tool on Google Sheets data | Apps Script web app (HTML Service) + Sheet as DB, `clasp` for deploy | Matches BO Tracker / Visit Tracker; no hosting |
| Single-page tool, one user or shared link | Claude Artifact (HTML, inline JS) or static HTML | Zero hosting |
| Real web app with DB/auth | Next.js + Supabase (or SQLite for local) on Vercel | Common, well-documented |
| Local automation / data crunch | Python (`py` on this machine; no numpy by default) or Node | Already installed |
| Video/motion | Remotion skills already installed | Existing pipeline |

Windows machine: paths with spaces → always quote. Prefer Node/Python over PowerShell
for cross-platform scripts.

## 6. Code standards

- Smallest thing that passes the acceptance test. No speculative features (YAGNI).
- Match the surrounding code's style. One concern per file where practical.
- Config and secrets in env/Script Properties, never in code. `.env` in `.gitignore`.
- Seed/test data must be obviously fake (e.g. "Test Customer 01"), never copied real data.
- UI: works at 375px width, keyboard reachable, visible focus, labels on inputs,
  colour contrast ≥ 4.5:1. Light and dark if it's a web page.
- UI design: `references/ui-design-principles.md` (Filipiuk, *UI Design Principles*)
  is binding for every screen — designer, builder and QA. Minimums: 4/8px spacing
  scale, one typeface, body/input ≥ 16px, palette as tokens (no #000), soft shadows
  only on interactive items, buttons 40–60px with outcome labels, hit targets ≥ 44px,
  all control states, forms single-column with inline validation, ≤ 5 visible nav
  items, feedback on every action, motion ≤ 300ms typical. Quick tools too: run its
  §17 checklist before calling UI done.
- Every user-facing error says what happened and what to do next.

### 6b. Coding behaviour (Karpathy guidelines — full text in the `karpathy-guidelines` skill)

1. **Think before coding** — state assumptions; if two readings exist, say which you
   picked or ask; push back when a simpler approach exists.
2. **Simplicity first** — no features, abstractions, config options, or error handling
   nobody asked for. If 200 lines could be 50, rewrite.
3. **Surgical changes** — in existing code, touch only what the slice needs; match its
   style; mention unrelated dead code, don't delete it; clean up only orphans you made.
4. **Goal-driven** — turn every task into a check you can run ("write the failing test,
   then make it pass") and loop until it passes.

Test: every changed line traces back to the slice's acceptance test.

## 7. Never

- Never claim done without §1.
- Never deploy/publish/push/share without Gate 3.
- Never commit secrets or real personal data.
- Never disable a test, lint rule, or hook to get green — fix the cause.
- Never loop the same fix > 3 times; re-diagnose (use `engineering:debug`).
- Never fabricate a source, number, library, or API.

## 8. Final checklist (before Gate 3)

- [ ] All Must items pass their acceptance tests (proof attached)
- [ ] 0 Blocker, 0 Major open (or user-accepted, logged)
- [ ] Security pass done where §2 requires
- [ ] README: what it is, how to run, how to deploy, env vars
- [ ] User guide: 5–10 lines, written for the end user
- [ ] Rollback path known (previous deployment ID / git tag)
