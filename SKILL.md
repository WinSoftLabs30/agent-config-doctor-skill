---
name: Agent Config Doctor (Manual Edition)
description: Audit and fix an AI coding agent's project config (AGENTS.md, CLAUDE.md, GEMINI.md, .cursorrules, .cursor/rules/*.mdc, .github/copilot-instructions.md, opencode.json, .claude/settings.json, .windsurfrules). Use when the user asks to grade, review, score or improve their agent instructions, or when an agent ignores build/test commands or claims done without verification.
---

# Agent Config Doctor — Manual Edition

This is the checklist and scoring rubric. Read the repo's agent config, score eight checks
by hand, write a plain-English report, then apply the fixes the user approves.

The paid edition by **Agent Config Doctor** (same creator, WinSoftLabs) automates this
workflow with one command: it reads the files, computes the score, redacts secrets and
prints the same report as Markdown or JSON. This manual edition needs no scripts and works
inside any agent that reads `SKILL.md`.

## Workflow

1. **Find the config.** Read whichever of these exist at the repo root (in this order; the
   first one found is the primary config):
   `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`,
   `opencode.json`, `opencode.jsonc`, `.claude/settings.json`, `.windsurfrules`,
   `.cursor/rules/*.mdc`.
   Also read `package.json` (scripts, `packageManager` field, dependencies) and check for
   lockfiles (`pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`/`bun.lock`, `package-lock.json`).
   Skip `.git`, `node_modules`, `dist`, `build`, `.next`, `coverage`, `vendor`.
   **Never open `.env` files** and never look inside source files for secrets.
2. **Detect the stack** from `package.json` scripts, the lockfile, file extensions
   (`.ts`/`.tsx`, `.js`/`.jsx`, `.py`, `.go`, `.rs`, ...) and framework dependencies
   (react, next, vue, svelte, express, fastify, nestjs, django, flask, fastapi, vitest, jest).
3. **Score the eight checks** with the rubric below. Keep the points and the evidence
   (file, line number, exact line).
4. **Write the report** in the shape below: verdict line first.
5. **Apply fixes** only after the user agrees. Change only the config files, keep the
   file short, and re-score.

If no config file exists, say so plainly (score 0, Risky), show the starter template
filled with facts from `package.json`, and ask before creating the file.

## The eight checks (0-100)

Each check is `pass`, `partial` or `fail` with points kept and points lost.

### 1. Config exists — 10 points
- **pass (10):** at least one supported config file is present.
- **fail (0):** none found.

### 2. Build/test/lint commands are specific — 15 points
- **Test command (9):** an exact command such as `npm test`, `pnpm test`, `npx vitest run`,
  `pytest`, `go test ./...`, `cargo test`. Vague wording ("run tests", "make sure tests
  pass") earns **4** and is partial. Nothing earns **0**.
- **Other commands (2 each, max 6):** an exact build command (e.g. `npm run build`),
  lint command (e.g. `npm run lint`) and typecheck command (e.g. `npx tsc --noEmit`).
- **pass at 13+**, partial at 5+.

### 3. Done / verification criteria — 15 points
- A done phrase: "Done when", "definition of done", "before claiming done", "verify
  before", "completion criteria" — **5**.
- An instruction to run the checks (tests, typecheck, lint, tsc) before finishing — **5**.
  Do not count package-manager scripts like "npm run build" as this.
- Ask for the output to be pasted or shown as evidence — **3**.
- "Never claim done without running the checks" or "verify" — **2**.
- **pass at 12+**, partial at 5+.

### 4. Boundaries & safety — 15 points
- Do-not-change rule ("Do not edit dist/ or lockfiles") — **5**.
- Ask-before rule for committing, pushing, deleting, destructive commands or adding
  dependencies — **5**.
- Secrets warning (never commit secrets / read `.env` / print API keys) — **5**.
- **pass at 12+** (all three), partial at 5+.

### 5. Stack & conventions — 15 points
- Language stated (TypeScript, Python, Rust, ...) — **4**.
- Runtime or framework stated (Node, React, Next.js, Django, ...) — **3**.
- Package manager stated (npm, pnpm, yarn, uv, poetry, cargo, ...) — **4**.
- Conventions stated (formatting, linting, imports, naming, "match the surrounding
  style", small targeted edits) — **4**.
- **pass at 12+**, partial at 5+.

### 6. Structure & size — 10 points
- Two or more headings — **2** (one heading: 1).
- Three or more bullets — **2** (one or two: 1).
- Size: aim for **under ~1500 tokens** (estimate `ceil(chars / 4)`) — **4**; up to ~3000
  tokens — **2**; larger — **0**.
- No duplicated lines (25+ chars) or repeated headings — **2**.
- **pass at 8+**, partial at 4+.

### 7. Freshness — 10 points
- A date (`YYYY-MM-DD`) or "Last updated" — **5**.
- No `TODO`, `TBD`, `FIXME`, `XXX`, `PLACEHOLDER` or `<fill in>` placeholders — **3**.
- No conflicting facts: two "last updated" dates, two package managers, two different
  test commands, or two test runners — **2**.
- **pass at 9+**, partial at 4+.

### 8. Secret hygiene — 10 points
- Any secret-like value in config (e.g. `sk-...`, `ghp_...`, `AKIA...`, `xox?-...`,
  `AIza...`, private key header, `Bearer ...`, or `api_key = ...` / `password: ...` with a
  real value): **0 points, HIGH finding**. Replace the value with `[REDACTED]` in the
  report and never repeat it. Env var references (`process.env.X`) and placeholders are
  not secrets.
- No secret and a secrets warning present: **10, pass**.
- No secret, no warning: **6, partial**.

### Bands and cap

- **85-100 Strong** · **70-84 Workable** · **50-69 Needs work** · **0-49 Risky**.
- If the total config text is over ~4000 tokens, cap the final score at **84 (Workable)**
  no matter how good the words are.

## Report shape

Write the report with the verdict line first:

```markdown
<Primary config> scores <N>/100 (<Band>). <The two biggest losses> cost the most points.

## Score by check
| Check | Result | Points | Lost | Evidence |
| --- | --- | --- | --- | --- |
| Config exists | pass | 10/10 | 0 | `AGENTS.md:1` found AGENTS.md |
| ... | | | | |

**Total: <N>/100 (<Band>)**

## Findings
| Severity | Check | Evidence | Fix |
| --- | --- | --- | --- |
| high/med/low | <check> | `file:line` <short quote> | <one-line fix> |

## Config files
| File | Lines | Chars | ~Tokens |
| --- | --- | --- | --- |

## Stack detected
- Package manager: ...
- Scripts in package.json: ...
- Hints: ...

## Top fixes (in order)
1. ...

## Starter snippet for missing sections
```markdown
<only the sections that are missing>
```

## Limits
Rules, not a model. It only reads config text, package.json and lockfiles; it never runs
the build, never reads .env files, and cannot tell whether the agent follows the config.
```

Severity guide: missing config, secrets, missing commands, missing done check and missing
boundaries are **high** when they fail; partials on those are **med**; stack, structure and
freshness are **med** when failed and **low** when partial; a missing secrets warning is
**low**. Every evidence entry carries `file:line`, and any secret-like text is `[REDACTED]`.

## Starter template

Print this (or only the missing sections) filled in for the repo's stack:

```markdown
# AGENTS.md

Last updated: YYYY-MM-DD

## Project
<one line: what this repo is and who uses it>
Stack: Node 24, TypeScript (ESM), npm. Tests run with vitest.

## Commands
- Install: `npm install`
- Test: `npm test`
- Build: `npm run build`
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`

## Done when
- Run `npm test` and `npx tsc --noEmit`; paste the output in your reply.
- Never claim done without running the checks.

## Boundaries
- Do not edit `dist/`, `node_modules/`, or lockfiles by hand.
- Ask before committing, pushing, deleting files, or adding dependencies.
- Never commit secrets or read `.env` files; never print API keys or tokens.

## Conventions
- ESM imports include the `.ts` extension; strict TypeScript, no `any`.
- Match the surrounding style; small targeted edits over rewrites.

## Decisions
- YYYY-MM-DD — <decision and why>
```

For Python swap the commands for `uv sync`, `uv run pytest`, `uv run ruff check .`,
`uv run mypy .`; for other stacks keep the same headings and fill real commands from
`package.json` or the project files.

## Fixing a config

Apply fixes in severity order and only touch config files the user approved:

- **Missing test command:** take the real command from `package.json` scripts; never
  invent one.
- **Missing done check:** add the `## Done when` section from the template.
- **Missing boundaries:** add the three boundary bullets.
- **Bloat:** delete duplicated lines, move long docs out; aim under ~1500 tokens.
- **Placeholders:** replace with real rules or delete them.
- **Secret found:** tell the user to rotate it and replace it with an env var reference.
  Never repeat the value in chat, in a file edit or in the report.

Then re-run the audit and report the new score.

## Hard rules

- Do not edit config files without the user's go-ahead.
- Do not run the project's build or tests as part of grading.
- Never open `.env` files and never print a secret value.
- Report evidence as-is; do not turn a partial into a pass.
- Stay honest about the limits: rules not a model, reads config text and package metadata
  only, cannot tell whether the agent obeys the config.
