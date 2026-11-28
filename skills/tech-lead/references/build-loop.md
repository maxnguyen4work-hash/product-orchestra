# Build Loop — one slice at a time

Loaded by the TL in BUILD mode (and for fixes after an AUDIT).

---

## 1. Per slice

1. **Re-read** the slice's acceptance test and the files it touches.
2. **Test first**: write the automated test (unit / integration / Playwright) or, where
   the stack can't (Apps Script UI, artifacts), a written manual check with exact
   steps and expected result.
3. Run it — confirm it **fails** for the right reason.
4. **Implement** the smallest code that passes.
5. **Run** the test → pass. Then run the app in its real runtime:
   - Web: `.claude/launch.json` + browser preview; read console + network errors.
   - Apps Script: `clasp push` to the dev deployment, open the `/dev` URL.
   - Artifact: publish privately, open it.
   - CLI/script: run with real-shaped fake input.
6. **Verify** visually for UI: screenshot at desktop and 375px (browser preview, or a
   `webapp-testing` Playwright script so the check is repeatable).
7. **Commit**: `S<n>: <what Max can now do>`.
8. **Review** (see §1b): send the diff to `code-optimizer`; fix Must-fix items, re-run tests, amend.
9. Update `product.md`, one status line to Max.

## 1b. Per-slice review

- `code-optimizer` on every slice diff (skip for a pure copy or style change). Must-fix → fix now; Should-fix → fix if under 15 min, else log it in `product.md` Decisions.
- `scalability-reviewer` after S2 and on the final build (Product tier: every slice). A Must-fix that needs a blueprint change → hand back to the PL.
- Re-send to the same reviewer with SendMessage after fixes; max 3 rounds per finding.

## 2. When it breaks

- 1st failure: read the actual error, fix the cause.
- 2nd failure on the same issue: add logging, reproduce in isolation, form one
  hypothesis at a time.
- 3rd: stop. Load `engineering:debug`, write down what you've ruled out, and consider
  whether the blueprint is wrong. Tell Max if the plan needs to change.

## 3. Parallel builders (optional)

Only for slices marked `∥` (disjoint files, no shared state change) and only after S1
exists. Dispatch `slice-builder` agents with `isolation: "worktree"` (max 3 in flight), each
with the TL packet: PRD, blueprint, the one slice, its acceptance test, the rulebook path. You review
each diff and merge it — never merge unread.

## 4. Keep Max in the loop

- After S1 (walking skeleton): show it running — this is the cheapest moment to
  change direction.
- After Job #1 works: show it. Ask nothing unless a decision is needed.
- Scope change requests mid-build: add to the slice plan as a new slice; don't
  silently expand the current one.
