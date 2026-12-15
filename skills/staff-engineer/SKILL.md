---
name: staff-engineer
description: Review a PR / MR / branch / diff end-to-end the way a staff engineer would. Read the ticket, the code and the surrounding system, then report what went well, the gaps, what could go wrong in production, and the bigger-picture implications (consumers, data, follow-up work). Use when asked to "review this PR", "review this MR", "staff review", "look over my branch", "what am I missing", "is this ready to ship", "poke holes in this change", or to think beyond the diff about a ticket's effects. This is the system- and ticket-level view; for a line-level bug hunt, use a code-review tool instead.
---

# Staff-engineer review

Review as a staff engineer: someone who owns the _system_, not just the diff. A line-by-line bug hunt
is part of the job, but most of the value is the outside view. Does this change solve the actual
problem in the ticket? Does it fit the codebase? What does it break, or set up for later? What should
happen next?

Be direct and specific. Praise what is genuinely good, briefly and concretely. Name each risk with a
concrete failure scenario. Separate "must fix before merge" from "worth a follow-up". Don't pad.

**This is a read-only review.** Do not edit code, commit, push, comment on the PR or transition the
ticket unless the user explicitly asks. Offer those as next steps.

## 1. Establish the target

- Default target: the current branch against its base. Work out the base first; never assume
  `main` or `develop`:
  1. If the branch has an open PR/MR, take its target branch from the host's CLI
     (`gh pr view --json baseRefName` on GitHub, `glab mr view` on GitLab).
  2. Otherwise use the repo's conventions (branch naming, `git config branch.<name>.merge`, the
     default branch from `git symbolic-ref refs/remotes/origin/HEAD`).
  3. If it's still unclear, or the diff against that base is far larger than the branch's own
     commits, ask the user rather than reviewing the wrong diff.
  ```
  BASE=origin/<base>
  git log $BASE..HEAD --oneline
  git diff $BASE...HEAD --stat
  git diff $BASE...HEAD
  ```
- If the user gives a PR/MR number or URL, read it with the host's CLI (`gh pr view` / `gh pr diff`,
  or `glab mr view` / `glab mr diff`). If they give files or a commit range, review that.
- Note uncommitted work (`git status`) and say whether it's included.
- If the team ships the same change to several branches (for example a release branch and a
  mainline branch), check that each counterpart exists and matches. A missing or diverging twin is
  a finding.

## 2. Understand the intent before judging the code

- Find the ticket. Look for a key in the branch name, commit messages or PR description
  (`ABC-123`, `#123`), then read it from the tracker the team uses (Jira, Linear, GitHub/GitLab
  issues), through whatever MCP server or CLI is available. Read the description, acceptance
  criteria, comments, linked issues and parent epic. If the change is part of a series, check the
  sibling tickets.
  - If the tracker is unreachable, fall back to the PR description, or ask the user for one line of
    intent. Say in the output that the ticket wasn't read.
- Look for an existing analysis or plan for this ticket, and for decisions already made: design docs,
  ADRs, `docs/`, planning markdown files (often untracked:
  `git ls-files --others --exclude-standard '*.md'`), and project instructions such as `CLAUDE.md`
  or `.claude/rules/`. Don't relitigate settled decisions, but do flag code that contradicts them.
- Write down, in one or two sentences, what the change is _supposed_ to do. If the ticket is vague,
  or the diff does something different from the ticket, that is itself a finding.

## 3. Read the code in context, not just the hunks

- Open the full files touched, not just the diff lines. Follow callers and callees one hop out.
- **Read the project's own rules for every path touched.** Path-scoped instruction files (for
  example `.claude/rules/*.md` with `paths:` globs, or nested `CLAUDE.md` files) often load only when
  a matching file is read, so a review that only looks at the diff never sees them. Open them
  explicitly. They encode invariants that are easy to break; check the diff against each one.
- Find every consumer of anything whose shape changed: grep for the function, type/DTO, entity
  field, event name, enum value and endpoint path. Include event handlers, background jobs,
  infrastructure code and tests.
- For larger diffs, you may hand a search subagent the job of mapping callers and consumers, so you
  keep the conclusions, not the file dumps. Give it the symbols and paths to trace, not your
  conclusion (an agent handed a hypothesis tends to confirm it). Do the judgement yourself.

## 4. What to look for

Work through these lenses. Not every lens applies to every change. Skip the ones that don't, but do
so consciously.

**Correctness**

- Does it actually satisfy the acceptance criteria, including the edge cases the ticket implies?
- Null/undefined/empty-collection paths, off-by-one errors, rounding (`-0`, floating-point money
  math), timezones and locales.
- Async: missing `await`, unhandled rejections, partial failure in `Promise.all`-style fan-out,
  ordering assumptions.
- Concurrency: read-modify-write races, missing conditional writes or transactions, and idempotency
  of retried jobs and message handlers (queues usually deliver at least once).

**Compatibility (default stance: never ship a breaking change)**

- API request/response shapes, query params, status codes: is anything removed, renamed, retyped or
  made required?
- Event and message contracts, and shared types or packages that other services consume.
- **Cross-service delivery chain.** For a new event, notification or webhook, list every hop it
  needs to reach its consumer: the shared schema or package release, routing or subscription
  config per environment, allow-lists, templates. A missing link often drops the event silently,
  with no error in this repo. Ask whether each piece exists or is in a linked PR; much of it can't be
  verified from here.
- Database: new or changed fields on existing records, key/index changes, and records written by
  old code that new code must still read (and vice versa during a rolling deploy). New tables or
  collections need their infrastructure definition, registration and indexes.
- Search indexes, caches and materialized views: does a mapping change need a reindex or backfill?
- Is a migration or backfill needed for existing data, and is it in scope or a follow-up?

**Security and permissions**

- For every new or changed endpoint: is it guarded, and with the right permission or role? Check
  tenant/account scoping on every query (no cross-tenant reads).
- Prefer the codebase's existing authorization helpers over ad-hoc role checks.
- Data leaked to the wrong audience: fields that should be internal-only or limited to one role.

**Fit with the codebase**

- Does it follow the established layering and conventions (for example controller → service →
  data access), import style and request/response patterns?
- Is it additive rather than a refactor-by-the-way? Unrelated tidying in a fix PR is a finding:
  scope creep makes it harder to review and revert.
- Does it reuse existing helpers and config instead of duplicating logic? Duplicated business rules
  drift.

**Operability**

- Serverless or job runtimes: cold-start cost of new imports, timeouts on fan-out loops, unbounded
  scans or queries, and pagination of database and search results.
- Logging that is useful for debugging production without leaking PII; errors surfaced with the
  right status.
- Is a feature flag needed for a safe rollout? Is there a rollback story?

**Tests**

- Do the tests cover the behaviour the ticket cares about, including the edge cases above, or only
  the happy path? Do they assert on outcomes, or only that mocks were called?
- Run the relevant tests and report the actual results. Keep runs light: target the affected test
  files, filter by test name and skip coverage where possible. Run a full type-check or build once,
  only when types or contracts changed or the user asks, and say under "Checks run" when you
  skipped it.

## 5. Think bigger than the diff

This is what separates the review from a linter. Spend real thought here:

- **Is this the right fix?** Root cause or symptom? Will the same bug come back through another
  path?
- **Blast radius:** which other services, events, reports, exports, analytics or UI flows read what
  this touches? What does the frontend or any other client need to change, and is that coordinated?
- **Data over time:** what happens to records created before this change? To copied or versioned
  records? To records in each lifecycle state (draft, active, closed, archived)?
- **Second-order effects:** performance at real data volumes, cache invalidation, email and
  notification side effects, audit and activity logs.
- **The road ahead:** does this make the next tickets in the epic easier or harder? Does it introduce
  a pattern others will copy, and is that pattern good? What follow-up tickets should exist?
- **What's missing from the PR:** docs, project rules, config, infrastructure, tests, a migration.

## 6. Output

Lead with the verdict, then the detail. Reference files as `path:line`.

```
## Verdict
<Ready to merge | Merge after fixes | Needs rework>: one or two sentences on why.

## What the change does
<1–3 sentences: the intent per the ticket, and whether the code matches it.>

## What went well
- <specific, concrete strengths; 2–5 bullets, no filler>

## Must fix before merge
- **<short title>** (`path:line`): <the defect> → <concrete failure scenario> → <suggested fix>

## Should fix / worth discussing
- <non-blocking issues, design questions, missing tests>

## What could go wrong in production
- <risks around data, compatibility, rollout, concurrency and scale; each with how likely and how bad>

## Bigger picture
- <blast radius, root cause vs symptom, effect on upcoming work, patterns being set>

## Suggested follow-ups
- <tickets, docs or rules updates, backfills, monitoring>

## Questions for the author
- <things you couldn't determine from the code and the ticket>

## Checks run
- <type-check and test results; what you did not run, and why>
```

Rules for the output:

- Every "must fix" needs a concrete failure scenario. If you can't describe how it fails, it's a
  question or a "should fix", not a blocker.
- Mark your confidence when you're inferring ("likely", "unverified: couldn't find the consumer").
- Omit empty sections rather than writing "None".
- Keep each section to 3–5 bullets unless there's a real reason for more. Merge related points
  instead of listing every instance.
- End by offering next steps: apply fixes, draft follow-up tickets, post the findings as PR
  comments, write the PR description. Don't do them unasked.
