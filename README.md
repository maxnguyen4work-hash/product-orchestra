# Product Orchestra for Claude Code

**Go from "I have an idea for an app" to a tested, shipped tool, run the way a real product + engineering team works.**

Two leads split the job, like in a real company:
- **Product Lead** (PL) owns the *what*: problem, PRD, UX and every approval gate with you.
- **Tech Lead** (TL) owns the *how*: architecture, code, quality. It runs its own engineering team, and its build choices aim for **low token cost, great UX, no bugs and room to grow**.

You talk to the Product Lead. It consults the Tech Lead on how to build, then hands it the build.

---

## Why not just ask the AI to code it?

"Vibe coding" with a plain AI usually goes like this: you describe the app, it writes 500 lines at once, half of it doesn't run, you spend the evening pasting error messages back, and the next feature means a rewrite.

| | Plain AI coding | Product Orchestra |
|---|---|---|
| **Starting point** | Jumps straight into code | The PL writes a **PRD** first: problem, user, jobs to do, must/should/won't, a success metric and the riskiest assumption |
| **Your control** | You see the result at the end | **3 gates:** approve the PRD, approve the blueprint, approve the ship |
| **Reinventing the wheel** | Builds everything from scratch | The **prior-art-scout** checks whether an existing tool already does 70% or more of the job, then recommends build, adopt or hybrid |
| **Choosing how to build** | The first stack that comes to mind | The **Tech Lead** compares 2–3 real options, scoring each on **token cost, UX, robustness and scalability**, and picks one with reasons |
| **Token cost** | Bloated code that is expensive to change later | The **code-optimizer** reviews every slice: no duplication, small named files, one feature in one place, no dependency bloat. The next AI edit reads less. |
| **Future features** | The next feature means a rewrite | The **scalability-reviewer** walks each roadmap item through the code ("add or rewrite?") and fixes the structure now, without building features early |
| **Building** | One giant generation | **Vertical slices**, each with its own acceptance test. Independent slices are built in parallel by **slice-builders** in separate git worktrees. |
| **"It works!"** | Claimed without running it | "Done" requires **proof**: test output, a screenshot or a live URL response |
| **Bugs** | The AI reviews its own code | An independent **qa-reviewer** runs the app and the tests, tries edge cases and does a security review. Findings are graded by severity and fixed in a loop. |
| **After launch** | Nothing | README, a user guide, a ship log with a rollback plan, and a retro |

It sizes the build first, so a small script doesn't get a full ceremony:

| Tier | When | What runs |
|---|---|---|
| Quick tool | One file or script, one user | PL alone: a mini-PRD in chat, the build and a self-check |
| MVP | A real app with a few screens that a team uses | PRD, UX, TL consult, TL build with reviews and QA |
| Product | Many users, auth, payments or sensitive data | Everything: the scalability review runs on every slice, full QA and a security pass |

---

## How the two leads work together

```
You ──▶ PRODUCT LEAD (the what)                      TECH LEAD (the how)
        Intake → PRD
        ✋ Gate 1: you approve the PRD
        prior-art-scout ∥ ux-designer
        ── consult ─────────────────────────────▶  solution-architect: 2–3 options
                                                    code-optimizer: token-cost scores
        ◀──────────────────────── Tech Brief ────  pick + stack + structure + slices
        Blueprint (UX + Tech Brief)
        ✋ Gate 2: you approve the blueprint
        ── hand off the build ──────────────────▶  S1 walking skeleton
                                                    slices (TL + parallel slice-builders)
                                                    every slice: tests → code-optimizer
                                                    scalability-reviewer → qa-reviewer loop
        ◀──────────────── Engineering Report ────  proof, scores, open issues
        ✋ Gate 3: you approve the ship
        Deploy → README → user guide → retro
```

The Tech Lead is a skill, not a subagent, because a subagent can't run its own team. It takes over the session for the build, then hands back.

**Bonus: `/tech-lead` on its own.** Point it at an existing app for an **audit**: bugs, token cost and scalability, ranked as the top 5 fixes by impact ÷ effort. It fixes only what you pick.

---

## Example

> **You:** `/product-lead` Build me a web app where my sales team logs customer visits and I see a weekly dashboard.

**1. PRD (Gate 1):**
```
PRD: Visit Tracker   Tier: MVP
Problem: Visit notes are scattered in chats; the manager can't see coverage
User: 12 field sales reps + 1 manager   Job #1: log a visit in < 30 s on a phone
Must:  visit form, visit list, weekly dashboard by rep and by customer
Won't (v1): offline mode, CRM sync
Success = 90% of visits logged within 24 h, in week 2
```

**2. Design.** The prior-art-scout finds that a Google Form gets you 60% of the way but has no per-rep views, so it recommends a hybrid. The ux-designer returns 4 screens with all states.

**3. Tech Brief (TL consult):**
```
A Sheets + Apps Script web app   tokens 5 · UX 4 · robust 4 · scale 3 → 4.15
B Static web app + Supabase      tokens 3 · UX 5 · robust 4 · scale 5 → 4.10
Pick: A — the team already lives in Sheets; one deploy; least code
Future-proofing: CRM sync = a new sync module + 2 config fields, no rewrite
Token plan: one file per feature; column map in CONFIG; no new deps without TL OK
```

**4. Blueprint (Gate 2)** → **the TL builds.** S1 is a walking skeleton, then the slices with tests. On slice 2, the code-optimizer flags: *"Date formatting duplicated in 3 files → one helper."* The scalability-reviewer flags: *"Column numbers hard-coded → move to CONFIG, or CRM sync becomes a rewrite."* The QA loop catches a double-submit bug. Each one is fixed and re-checked.

**5. Engineering Report → Gate 3 → ship.** Then deploy, smoke test, README, user guide and retro.

*Example for illustration only.*

---

## The team

| Agent | Reports to | Role |
|---|---|---|
| `product-lead` (skill) | you | PM: intake, PRD, UX, the 3 gates, ship, retro |
| `prior-art-scout` | PL | Existing tools and repos → build, adopt or hybrid, with dated evidence |
| `ux-designer` | PL | User flows, every screen state, UI copy, design tokens, HTML wireframe |
| `tech-lead` (skill) | PL | Engineering lead: Tech Brief, build loop, reviews, Engineering Report; `/tech-lead` audits |
| `solution-architect` | TL | 2–3 build options, stack, data model, file map, ADRs, risks |
| `slice-builder` | TL | Builds one independent slice, test first, in its own git worktree |
| `code-optimizer` | TL | Token cost and performance: duplication, file size, dependencies, runtime cost |
| `scalability-reviewer` | TL | Roadmap walk-through, module boundaries, config, data-model growth, 10× test |
| `qa-reviewer` | TL | Runs the app and tests, acceptance criteria, edge cases, security |

The shared rulebook (`skills/product-lead/references/build-rulebook.md`) holds the single set of standards for everyone. §9 covers the token-cost and scalability rules.

## Install

```bash
git clone https://github.com/maxnguyen4work-hash/product-orchestra
cp -r product-orchestra/skills/product-lead product-orchestra/skills/tech-lead ~/.claude/skills/
mkdir -p ~/.claude/agents/product && cp product-orchestra/agents/*.md ~/.claude/agents/product/
```

Restart Claude Code. Then type `/product-lead` ("build me a tracker app for …"), or `/tech-lead` to audit an existing app.

**Notes**
- New apps go in `<your-projects-folder>`. Replace that placeholder in `skills/product-lead/SKILL.md` with your projects path.
- It works on its own. If you also have the [superpowers](https://github.com/obra/superpowers) plugin, its skills (TDD, debugging, verification) run *inside* the leads' steps, not as a second workflow.
- Optional skills it mentions (`ui-ux-pro-max`, `webapp-testing`, `karpathy-guidelines`) aren't in this repo, and the orchestra works without them.
- The leads reply in a terse "caveman" style to save tokens. Code and docs are written normally.

## License

MIT, see [LICENSE](LICENSE).
