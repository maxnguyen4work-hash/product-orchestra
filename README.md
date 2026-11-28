# Product Orchestra for Claude Code

**Go from "I have an idea for an app" to a tested, shipped tool, run the way a small product team works.**

A **Product Lead** (PL) skill acts as PM and tech lead. It writes the PRD, sends design work to specialist agents in parallel, builds in thin tested slices and hands the result to an independent QA reviewer. You talk only to the PL.

---

## Why not just ask the AI to code it?

"Vibe coding" with a plain AI usually goes like this: you describe the app, it writes 500 lines at once, half of it doesn't run, and you spend the evening pasting error messages back.

| | Plain AI coding | Product Orchestra |
|---|---|---|
| **Starting point** | Jumps straight into code | Writes a **PRD** first: problem, user, jobs to do, must/should/won't, a success metric and the riskiest assumption |
| **Your control** | You see the result at the end | **3 gates:** approve the PRD, approve the blueprint, approve the ship |
| **Reinventing the wheel** | Builds everything from scratch | The **prior-art-scout** checks whether an existing tool, template or library already does 70% or more of the job, then recommends build, adopt or hybrid |
| **Design** | Generic UI | The **ux-designer** produces flows, every screen state, UI copy, design tokens and an HTML wireframe |
| **Architecture** | Whatever comes to mind first | The **solution-architect** picks the stack, data model and file map, and writes ADRs (decision records), after reading any existing code |
| **Building** | One giant generation | **Vertical slices:** each slice is a thin end-to-end piece with its own acceptance test, run and verified before the next |
| **"It works!"** | Claimed without running it | "Done" requires **proof**: test output, a screenshot or a live URL response |
| **Quality** | The AI reviews its own code | An independent **qa-reviewer** runs the app and the tests, checks every acceptance criterion, tries edge cases and does a security review. Its findings are graded by severity and fixed in a loop. |
| **After launch** | Nothing | README, a user guide, a ship log with a rollback plan, and a retro |

It also sizes the build, so a small script doesn't get a full ceremony:

| Tier | When | What runs |
|---|---|---|
| Quick tool | One file or script, one user | PL alone: a mini-PRD in chat, the build and a self-check |
| MVP | A real app with a few screens that a team uses | PRD, 1–2 specialists, slices, QA |
| Product | Many users, auth, payments or sensitive data | The whole team, full QA and a security pass |

---

## Example

> **You:** `/product-lead` Build me a web app where my sales team logs customer visits and I see a weekly dashboard.

**1. Intake and sizing.** The PL asks at most 2 rounds of questions: who uses it, where the data lives and how they log in. Then it picks **MVP**.

**2. PRD (Gate 1):**
```
PRD: Visit Tracker   Tier: MVP
Problem: Visit notes are scattered in chats; the manager can't see coverage
User: 12 field sales reps + 1 manager   Job #1: log a visit in < 30 s on a phone
Must:  visit form, visit list, weekly dashboard by rep and by customer
Won't (v1): offline mode, CRM sync
Success = 90% of visits logged within 24 h, in week 2
Riskiest assumption: reps will log visits on their phones
Next: prior-art-scout | ux-designer | solution-architect
```

**3. Parallel design.** Three agents run at the same time:
- The **prior-art-scout** finds that a Google Form plus Looker gets you 60% of the way there, but can't give per-rep views. It recommends a **hybrid**: a Google Sheet as the store and a custom front end.
- The **ux-designer** returns 4 screens with empty, loading and error states, plus a wireframe.
- The **solution-architect** picks the stack, data model and file map.

**4. Blueprint (Gate 2).** You approve a slice plan:
```
S1 Walking skeleton: app loads, shows an empty list     accept: URL returns 200, list renders
S2 Log a visit end to end                               accept: form saves a row, row appears
S3 Weekly dashboard                                     accept: totals match the sheet
```

**5. Build.** The PL builds one slice at a time, test first. It checks each slice in a real browser and commits it before moving on.

**6. QA.** The qa-reviewer finds a **major** bug, for example: *"Submitting twice creates duplicate rows."* It's fixed and re-checked in a loop, up to 3 rounds per issue.

**7. Ship (Gate 3).** The PL shows you what goes live, where, who can see it and how to roll back. Once you say yes, it deploys, smoke-tests the live URL, then writes the README, user guide and retro.

*Example for illustration only.*

---

## The team

| Agent | Role |
|---|---|
| `product-lead` (skill) | PM + tech lead: intake, PRD, blueprint, build loop, gates, ship |
| `prior-art-scout` | Finds existing tools and repos, then recommends build, adopt or hybrid, with dated evidence |
| `ux-designer` | User flows, the screen list with all its states, UI copy, design tokens and an HTML wireframe |
| `solution-architect` | Stack choice, data model, file map, integrations, ADRs and technical risks |
| `qa-reviewer` | Runs the tests and the app, checks the acceptance criteria and edge cases, reviews security, grades findings by severity |

## Install

```bash
git clone https://github.com/maxnguyen4work-hash/product-orchestra
cp -r product-orchestra/skills/product-lead ~/.claude/skills/
mkdir -p ~/.claude/agents/product && cp product-orchestra/agents/*.md ~/.claude/agents/product/
```

Restart Claude Code. Then type `/product-lead`, or say "build me a tracker app for …".

**Notes**
- New apps go in `<your-projects-folder>`. Replace that placeholder in `SKILL.md` with your projects path.
- It works on its own. If you also have the [superpowers](https://github.com/obra/superpowers) plugin, the PL runs those skills (TDD, debugging, verification) *inside* its steps instead of as a second workflow.
- It mentions other optional skills (`ui-ux-pro-max`, `webapp-testing`, `karpathy-guidelines`). Those aren't in this repo, and the PL works without them.
- The PL replies in a terse "caveman" style to save tokens. Code and docs are written normally.

## License

MIT, see [LICENSE](LICENSE).
