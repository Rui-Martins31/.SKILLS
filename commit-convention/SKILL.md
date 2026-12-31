---
name: commit-convention
description: Formats git commit messages as `[TYPE][WHERE] Message in present tense` using the project's closed TYPE and WHERE vocabulary. Use this whenever creating, writing, amending, or reviewing any commit message — even if the user does not explicitly mention the convention. Reads the project's directives file for the vocabulary; derives and records one from the repo layout when no list exists.
---

# Commit Convention

Every commit message follows exactly this pattern:

```
[TYPE][WHERE] Message in present tense
```

- `[TYPE]` — the kind of artifact touched, chosen from the project's closed TYPE list.
- `[WHERE]` — the location of the change, chosen from the project's closed WHERE list.
- The message verb is always **present tense** ("Add", "Change", "Fix", "Remove"), never past tense ("Added", "Changed").

The action lives in the message verb, so `[TYPE]` names the artifact, not the action: there is no `FIX` or `REFACTOR` type — write `[CODE][MATH] Fix ...` instead.

## 1. Find the closed lists first

Look for an existing vocabulary, in this order:

1. The project's directives file — `AGENTS.md`, `CONTRIBUTING.md`, or a planning doc such as `docs/plan/*.md` with a commit-message section. That section is authoritative; use its lists exactly as written.
2. A `.gitmessage` template, or the pattern visible in recent `git log` output.

If a list exists, never deviate from it. If a change genuinely does not fit, add the new term to that list **in the same commit** and mention it in the message, so the vocabulary stays consistent across sessions. Never invent a one-off tag.

## 2. Derive the lists when the project has none

Build two small, stable lists from the repository itself:

**TYPE** — the kind of artifact. Start from this default set and adapt names to the project (e.g. `MODULE` for modular engine code, `API` for public interface work), then keep them fixed:

| TYPE | Use for |
|------|---------|
| `CODE` | Application source code — the default for code changes |
| `TEST` | Adding or changing tests (unit or integration) |
| `DOCS` | Documentation only (README, guides, AGENTS) |
| `BUILD` | Build config, dependencies, tooling, CI scripts |
| `REPO` | Repo scaffolding and housekeeping (`.gitignore`, initial setup, remotes) |

**WHERE** — the location. One entry per top-level source directory or notable file, uppercased and short: `MATH` for `src/math/`, `GAME_LOOP` for `src/game_loop.rs`, `MAIN` for `src/main.rs`, `PLAN` for `docs/plan/`, `ROOT` for top-level files. Generated or gitignored directories are never a `WHERE` — changes to generated doc-comments are committed under their source module.

After deriving the lists, record them in the project's directives file (e.g. the commit-message section of `AGENTS.md`) so future sessions reuse the same vocabulary instead of re-deriving it.

## Examples

```
[CODE][MATH] Add Frustum::intersects_aabb P-vertex test
[DOCS][PLAN] Record the project name decision
[TEST][MESH] Cover OBJ parser negative indices
[REPO][ROOT] Add .gitignore and project README
[BUILD][ROOT] Bump crate version to 0.1.0
```

## Checking a message before committing

1. Starts with `[TYPE]` from the closed list, followed immediately by `[WHERE]` from the closed list, then a space.
2. The verb after the tags is present tense.
3. The change fits the tags — e.g. test-only changes use `TEST`, not `CODE`; build/tooling files use `BUILD`, not `REPO`.
4. If nothing fits, extend the list (in the project's directives file) as part of this commit rather than bending the tags.