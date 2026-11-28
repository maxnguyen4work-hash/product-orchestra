# Build Loop — one slice at a time

Loaded by the PL at Step 8.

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
7. **Commit**: `S<n>: <what the user can now do>`.
8. Update `product.md`, one status line to the user.

## 2. When it breaks

- 1st failure: read the actual error, fix the cause.
- 2nd failure on the same issue: add logging, reproduce in isolation, form one
  hypothesis at a time.
- 3rd: stop. Load `engineering:debug`, write down what you've ruled out, and consider
  whether the blueprint is wrong. Tell the user if the plan needs to change.

## 3. Parallel builders (optional)

Only for slices marked `∥` (disjoint files, no shared state change) and only after S1
exists. Dispatch `general-purpose` agents with `isolation: "worktree"`, each with:
the PRD, blueprint, the one slice, its acceptance test, and the rulebook path. They
must return: files changed, test output, and anything they couldn't do. You review
each diff and merge it — never merge unread.

## 4. Keep the user in the loop

- After S1 (walking skeleton): show it running — this is the cheapest moment to
  change direction.
- After Job #1 works: show it. Ask nothing unless a decision is needed.
- Scope change requests mid-build: add to the slice plan as a new slice; don't
  silently expand the current one.
