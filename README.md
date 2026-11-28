# Product Orchestra for Claude Code

A team of AI agents that builds a code-based tool or product, from idea to shipped. A **Product Lead** skill leads it, and **4 specialist subagents** help.

## How it works

1. **Intake & PRD**: the Product Lead sizes the build and frames a PRD for you to approve.
2. **Parallel design**: `prior-art-scout` checks whether to build, adopt or mix existing tools. `ux-designer` produces flows, screens, copy and a wireframe. `solution-architect` produces the stack, data model, file map and ADRs.
3. **Build loop**: the product gets built in vertical slices, with tests.
4. **Quality gate**: `qa-reviewer` runs the app and the tests, checks every acceptance criterion and returns findings graded by severity. The team fixes them and loops.
5. **Ship & retro**: a ship checklist, then a retrospective.

## Contents

```
skills/product-lead/   SKILL.md + references (product-framer, blueprint, build-loop, build-rulebook,
                       quality-gate, ship-checklist, ui-design-principles)
agents/                prior-art-scout, qa-reviewer, solution-architect, ux-designer
```

## Install

```bash
git clone https://github.com/maxnguyen4work-hash/product-orchestra
cp -r product-orchestra/skills/product-lead ~/.claude/skills/
mkdir -p ~/.claude/agents/product && cp product-orchestra/agents/*.md ~/.claude/agents/product/
```

Then in Claude Code type `/product-lead`, or say "build me a tracker app for …".

New apps go to the folder the files call `<your-projects-folder>`. Change it to wherever you keep projects.

## License

MIT, see [LICENSE](LICENSE).
