@AGENTS.md

# CLAUDE.md

## Working discipline — thegraph

Substantive changes (a feature slice, a bug fix, a refactor touching the public
surface) run through **`/thegraph`**; its build is `docs/agents/thegraph.md`.
Per-incident evidence is in **`docs/agents/lessons.md`** — add each new incident
there.

- **Convention:** ticket → implement → `/code-review` → commit referencing the
  issue (`Closes #n`) → fast-forward merge to `main` → push → confirm CI green.
  No PR flow; this is a solo repo, matching the family.
