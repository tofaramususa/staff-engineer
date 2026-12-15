# staff-engineer

A [Claude Code](https://code.claude.com) skill that reviews a pull request, merge request, branch or diff the way a staff engineer would.

A line-level bug hunt checks the diff. This skill checks the change: whether it solves the problem in the ticket, how well it fits the codebase, what could break in production, and what should happen next.

## What it does

1. **Finds the target.** It works out the correct base branch (it doesn't assume `main`), or reads a PR/MR you name with `gh` or `glab`.
2. **Reads the intent.** It pulls the ticket from your tracker (Jira, Linear, GitHub/GitLab issues), along with any linked plans, ADRs and project rules.
3. **Reads the code in context.** It opens whole files, follows callers one hop out, finds every consumer of anything whose shape changed, and checks the diff against your project's path-scoped rules.
4. **Reviews through several lenses:** correctness, backward compatibility, security and tenancy, fit with the codebase, operability and tests. It runs the relevant tests rather than guessing.
5. **Looks past the diff:** root cause or symptom, blast radius, older data, second-order effects, and what the change means for the rest of the epic.
6. **Reports a verdict first**, then must-fix items (each with a concrete failure scenario), production risks, the bigger picture, follow-ups and questions for the author.

The review is read-only. It won't edit code, push, comment or move tickets unless you ask.

## Install

### As a plugin (recommended)

In Claude Code:

```
/plugin marketplace add tofaramususa/staff-engineer-skill
/plugin install staff-engineer@staff-engineer-skill
```

Or from your shell:

```sh
claude plugin marketplace add tofaramususa/staff-engineer-skill
claude plugin install staff-engineer@staff-engineer-skill
```

### Manually

Copy the skill folder into your personal skills folder, or into a project's skills folder:

```sh
git clone https://github.com/tofaramususa/staff-engineer-skill
cp -r staff-engineer-skill/skills/staff-engineer ~/.claude/skills/        # every project
# or
cp -r staff-engineer-skill/skills/staff-engineer .claude/skills/          # this project only
```

## Usage

Ask in plain words, for example:

- "Staff review this branch"
- "Review PR 142. Is it ready to ship?"
- "Poke holes in this change. What am I missing?"

You can also run it directly with `/staff-engineer` (or `/staff-engineer:staff-engineer` when it's installed as a plugin).

## Make it yours

The skill works best once you teach it your system. Fork it and add your own invariants to section 4 of [`SKILL.md`](skills/staff-engineer/SKILL.md): shared packages, event-routing hops, tenancy rules, database conventions and test commands. Project-specific rules can also live in your repo's `CLAUDE.md` or `.claude/rules/`, which the skill reads.

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets this repo act as a one-plugin marketplace
skills/staff-engineer/
  SKILL.md             the skill
```

## License

[MIT](LICENSE)
