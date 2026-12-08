# AGENTS.md

Guidance for coding agents working with this repository. People should start with [README.md](README.md).

This repo publishes three [Agent Skills](https://agentskills.io/specification):

- `skills/hill-climb/`: score an artifact with a blind multi-provider jury and improve it until it passes. Original work, MIT license (see [LICENSE](LICENSE)), Copyright (c) 2026 Axeeh.
- `skills/blind-climb/`: the score-free version. Blind reviewers pick between two versions and list what's wrong; the preferred one survives and gets fixed. Original work, MIT license, Copyright (c) 2026 Axeeh.
- `skills/council/`: the jury that `hill-climb` and `blind-climb` call. It is a **verbatim** copy from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at commit `1085050f3baed1ac724caa4a8166145fb2ac88af`, MIT, Copyright (c) 2026 Theo Browne.

## If a user asked you to install these skills

1. **Install all three skills.** `hill-climb` and `blind-climb` don't work without `council`. If the user asks for only one of the first two, install it with `council`.
2. **Ask about scope** if the user hasn't said: every project (user level) or only this one (project level).
3. **Use the first method that works:**
   - `npx skills add Axeeh/hill-climb` (add `-g` for user level). It needs Node.js 22.20+. Pick the agents the user works with.
   - Copy by hand: clone the repo and copy the folders under `skills/` into the folder you load skills from. If you don't have your own, use the shared one: `~/.agents/skills/` (user level) or `.agents/skills/` (project level).
   - If you run inside a host that drives agents from several providers (T3 Code, for example), install the skills where each of those agents can find them, so the jury works whichever agent the user picks.
4. **Don't overwrite a different `council`.** If one already exists and is byte-identical to `skills/council/SKILL.md`, skip it. If it differs, the user has customised it: ask before replacing it.
5. **Check prerequisites and report what's missing:** Python 3.13+ (`python --version`), and whether the agent can start subagents on models from three providers (in T3 Code, `orchestrator_capabilities`). Missing providers don't block the install, but runs will be marked as degraded.
6. **Offer to record their settings** in their own agent instructions file (`AGENTS.md` or its equivalent), never in the skill files: council members, default target, where run logs go.
7. Confirm by listing the installed folders. Run `python <skills-dir>/hill-climb/scripts/aggregate.py <repo>/examples/landing-page` if the repo is still cloned: it must print `RESULT: PASS`.

## If you are changing this repository

If you have changes to propose, open a pull request. Follow the layout, rules and pre-commit checks below so CI passes on your PR.

### Layout

```text
skills/hill-climb/SKILL.md            the procedure (keep it under 500 lines)
skills/hill-climb/references/         rubrics.md, judge-brief.md, run-format.md, scorecard-template.md
skills/hill-climb/scripts/aggregate.py
skills/hill-climb/agents/openai.yaml  Codex UI metadata
skills/blind-climb/SKILL.md           the score-free loop
skills/blind-climb/references/        review-brief.md, run-format.md
skills/blind-climb/scripts/tally.py
skills/blind-climb/agents/openai.yaml Codex UI metadata
skills/council/                       vendored from tstack; never edit
examples/landing-page/                synthetic sample run, also used by the tests
tests/                                standard-library unittest for both scripts
CONTRIBUTING.md                       contribution rules and PR checks
.claude-plugin/marketplace.json       plugin marketplace manifest
```

### Rules

- **Never edit `skills/council/`.** To update it, copy `skills/council/SKILL.md` and `LICENSE` from a newer tstack commit, update the commit hash here, in the CI workflow and in `CHANGELOG.md`. Then check that Step 2 of `hill-climb` and of `blind-climb` still matches what council does.
- **Follow the Agent Skills spec.** `name` matches the folder name (lowercase, hyphens, at most 64 characters). `description` is at most 1024 characters and says what the skill does and when to use it, with trigger phrases. File references are relative to the skill root and go one level deep (`references/x.md`, `scripts/x.py`).
- **Keep it generic.** No personal names, clients, private paths or house rules inside the skill. Personal settings belong in the user's `CLAUDE.md` or `AGENTS.md`, and the skill says so.
- **Credit Theo.** Keep the video link and the tstack credit in `SKILL.md` and `README.md`. A new idea from Theo gets credited the same way.
- **Keep the README short.** It is for people deciding whether to install: what it does, a simple diagram, install, a few examples, contributing, credits. Details go in `SKILL.md`, `references/` or this file.
- **Quote exactly.** Numbers and quotes attributed to the video must match what is said in it. If you can't verify one, remove it.
- **The scripts use only the standard library** and support Python 3.13+. Their exit codes stay stable (the tables are in each skill's `references/run-format.md`). Any change to an output format must also update the tests and `references/run-format.md` (and, for `aggregate.py`, `references/scorecard-template.md`).
- **No scores in `blind-climb`.** Its brief, its script and its PR table never ask for or show a number; that is the point of the skill.
- **One copyright line per license.** `hill-climb` and `blind-climb` are MIT under the single notice in [LICENSE](LICENSE) ("Copyright (c) 2026 Axeeh"); don't add personal copyright lines to files. Theo's copyright line in `skills/council/LICENSE` stays, because his MIT license requires it.
- **English everywhere** in this repo.
- **Versioning:** semver. A release bumps `metadata.version` in both original skills' `SKILL.md`, both `version` fields in `.claude-plugin/marketplace.json`, and adds a `CHANGELOG.md` entry.

### Check before you commit

```bash
python -m unittest discover -s tests -v
python skills/hill-climb/scripts/aggregate.py examples/landing-page --target 9   # RESULT: PASS
pip install skills-ref && agentskills validate skills/hill-climb && agentskills validate skills/blind-climb && agentskills validate skills/council
python -m json.tool .claude-plugin/marketplace.json > /dev/null
```

CI (`.github/workflows/ci.yml`) runs the same checks. It also verifies that `skills/council/SKILL.md` still matches tstack at the pinned commit.

Commit messages are in English and imperative ("Add rubric preset for pitch decks").
