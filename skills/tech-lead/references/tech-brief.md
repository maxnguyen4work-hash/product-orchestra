# Tech Brief: scoring build options (CONSULT mode)

Loaded by the TL when the PL asks "how should we build this?". The goal is to pick the way
that is cheapest to build **and** to keep changing, without hurting the user's experience.

## 1. Get real options

You need 2–3 approaches that could all ship the Musts. They should be genuinely
different, for example:
- Sheets + Apps Script vs a static web app + Supabase
- a no-build single HTML file vs Vite + React
- adopting the prior-art tool with a thin layer on top vs building from scratch

Drop any option that breaks a PRD constraint, needs a paid service Max didn't approve,
or that nobody on the team can run on Max's machine (Windows, PowerShell).

## 2. Score each option 1–5 on the 4 criteria

| Criterion | Weight | 5 looks like | 1 looks like |
|---|---|---|---|
| **Token cost** (build + maintain) | 30% | Few files, small total code, a mainstream stack Claude knows well, no build step unless needed, each feature lives in one place | Many layers or boilerplate, an exotic library, config spread across files, every change touches 5+ files |
| **UX** | 25% | Fast first load, works at 375px, all states, fits where users already are (e.g. their Sheet) | Slow, desktop-only, extra logins, the user has to learn a new tool |
| **Robustness** (no bugs) | 25% | Testable in its real runtime, typed or validated inputs, few moving parts, clear error paths | Hard to test, needs live services to run, silent failures |
| **Scalability / adaptability** | 20% | Clear modules, data model can grow by migration, config not hard-coded, the Should and Won't-v1 items fit without a rewrite | One big file, schema baked into the UI, a roadmap item forces a rewrite |

Weighted total = Σ score × weight. **A 1 on any criterion rules the option out,
whatever its total.** For the Product tier, raise Robustness to 30% and lower Token cost to 25%.

`code-optimizer` scores Token cost and checks the UX performance part. The
`solution-architect` return gives the evidence for Robustness and Scalability.
You decide the final scores.

## 3. Return to the PL

```
TECH BRIEF — <product>
Options:
  A <name> — tokens 5 · UX 4 · robust 4 · scale 3 → 4.15
  B <name> — tokens 3 · UX 5 · robust 4 · scale 5 → 4.10
  C <name> — ruled out: <the criterion that scored 1, and why>
Pick: A — <one line: why it wins for THIS PRD>
Stack: <runtime, framework, storage, hosting>
Structure: <modules/folders and what each owns, in one line each>
Data model: <entities + key fields; how it grows>
Future-proofing: <how the top 2 Should/Won't-v1 items would be added later>
Token plan: <the rules this build follows, e.g. "one file per feature; shared UI in components/; no new deps without TL OK">
Risks: <top 2 + mitigation>
Slices (draft): S1 … S2 … (∥ marks on independent ones)
```

Keep the brief at most 40 lines. Detail lives in the architect's return; link to it, don't paste it.
