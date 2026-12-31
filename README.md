# Agent Config Doctor — Manual Edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/agent-config-doctor-skill)](https://skills.sh/WinSoftLabs30/agent-config-doctor-skill)

Free agent skill. Score your AI coding agent's project config 0-100 by hand, see what is
missing with file:line evidence, and get a starter `AGENTS.md` for the gaps.

You know the pattern: your `AGENTS.md` says "run tests and make sure everything works",
your agent edits five files, skips the tests and says "Done!". The config never told it
what finished looks like. This skill turns your agent into the doctor that checks the
config first.

## What it does

1. Reads the agent config files that exist in the repo: `AGENTS.md`, `CLAUDE.md`,
   `GEMINI.md`, `.cursorrules`, `.cursor/rules/*.mdc`,
   `.github/copilot-instructions.md`, `opencode.json` / `opencode.jsonc`,
   `.claude/settings.json`, `.windsurfrules`.
2. Checks `package.json` and lockfiles to detect the package manager, scripts, language
   and framework hints.
3. Scores eight weighted checks (total 100): config exists (10), specific build/test/lint
   commands (15), done/verification criteria (15), boundaries and safety (15), stack and
   conventions (15), structure and size (10), freshness (10), secret hygiene (10).
4. Writes a plain-English report with the verdict first, a score table with evidence,
   findings by severity, file sizes in tokens (`ceil(chars / 4)`), top fixes and a starter
   snippet for the missing sections only.
5. Applies the fixes you approve and re-scores.

Bands: **85+ Strong**, **70-84 Workable**, **50-69 Needs work**, **<50 Risky**. A config
over ~4000 tokens is capped at 84.

## Install

```
npx skills add WinSoftLabs30/agent-config-doctor-skill
```

Or copy `SKILL.md` into:

- **OpenCode** — `.opencode/skills/agent-config-doctor/` in your project, or
  `~/.config/opencode/skills/agent-config-doctor/` for every project
- **Claude Code** — `.claude/skills/agent-config-doctor/`
- **Other agents** — any that read the `SKILL.md` format (Cursor, Gemini CLI, ...)

No build step, no dependencies, no API key, no scripts. Works in any agent that reads
`SKILL.md`.

## Use

Ask your agent:

- "grade my AGENTS.md"
- "why does my coding agent keep skipping tests?"
- "audit our agent config and fix the gaps"
- "is there anything risky in CLAUDE.md?"

The skill loads and follows the workflow. It never edits config files without your
go-ahead, never opens `.env` files, and replaces secret-like values with `[REDACTED]` in
its report.

## Starter template

The skill includes the full starter `AGENTS.md` (commands, done check, boundaries,
conventions, dated decisions) for Node, Python and other stacks. The same template is in
`SKILL.md` under "Starter template".

## Paid edition

The paid edition — **Agent Config Doctor** ([Agensi listing](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/agents-md-grader-make-your-agent-follow-the-rules)) — adds the CLI (`acd` / `node src/index.ts
[path]`) that does the whole audit in one command: automatic file discovery, the score
and evidence table, `--json`, `--out report.md`, `--min-score <n>` for CI, `starter
--stack node|python|other`, automatic secret redaction, stack detection from lockfiles and
dependencies, and a 46-test suite. This free manual edition is the checklist and rubric
the skill runs on; the paid edition is the automation.

## Honest limits

- Rules, not a model. The rubric checks structure and wording patterns, not meaning: a
  well-written config that is wrong about your project still scores high.
- It cannot tell whether your agent actually follows the config, and it does not run your
  build or tests.
- Pattern matching has edges; the evidence column shows exactly what matched so you can
  disagree.
- The manual edition is only as consistent as the model running it. The paid CLI gives the
  same score for the same repo every time.

## License

MIT-0 — see [LICENSE](LICENSE). Use it, modify it, redistribute it, no attribution needed.
