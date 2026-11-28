# Blueprint — merge design returns into a buildable plan

Loaded by the PL at Step 7, after the design subagents return.

---

## 1. Validate each return

- **SCOUT** block: options with dated evidence + a build/adopt/hybrid call.
- **UX** block: flows, screen list with states (empty, loading, error, success), copy.
- **ARCH** block: stack, data model, file map, integrations, ADRs, risks.
Missing sections → send back to the same subagent (SendMessage), format re-task.

Spot-check one claim per block: open one library page or doc the scout/architect
cited and confirm it says what they claim. If it doesn't, drop the claim.

## 2. Resolve conflicts

| Conflict | Rule |
|---|---|
| UX wants something the stack can't do cheaply | Prefer the stack; change the UX unless it breaks Job #1 — then flag to user |
| Scout found a library, architect prefers hand-rolled | Library wins if it passes rulebook §4 and saves > 1 slice of work |
| Scope crept (a subagent added features) | Cut back to the approved PRD; log extras as Could |
| Data model can't support a Must | Fix the model now — it's the most expensive thing to change later |

Log each resolution in `product.md` → Decisions log.

## 3. Cut vertical slices

A slice is a thin, end-to-end piece the user can **see working** (UI → logic → data).
Never slice by layer ("all the database first").

- **S1 Walking skeleton**: deploys/runs in the real target, shows one real screen,
  reads or writes one real record. Proves the stack and hosting.
- **S2**: Job #1 end to end, happy path.
- **S3+**: Job #1 edge/error states, then Jobs #2, #3, then Shoulds.
- Last slice: polish + empty states + README.

Each slice has: goal (one line), files touched, **acceptance test** (Given / When /
Then), and an estimate (S/M/L). If a slice is L, split it.

Mark slices that touch disjoint files as parallel-safe (`∥`).

## 4. Wireframe

If the ux-designer produced an HTML wireframe, link its path. For an MVP+, show it to
the user at Gate 2 (open in the browser preview or publish as a private artifact).

## 5. Write it down

Fill `product.md` → Blueprint + Slice plan before Gate 2.
