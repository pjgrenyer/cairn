# Cairn — session state

> Snapshot of where we got to so a future Claude session (on this machine or
> another) can resume without losing context.

**Last updated:** 2026-05-22

---

## Where we are

**Phase:** end of brainstorming + Plan 1 written. No implementation code yet.

**Current branch:** `plan/scaffold-and-domain`
**Latest commit:** `499a80f docs: add scaffold + domain implementation plan`
**Main branch:** `main` at `7a68977 chore: initial scaffold with design and team rules`

```
* 499a80f docs: add scaffold + domain implementation plan      <- HEAD, plan/scaffold-and-domain
* 7a68977 chore: initial scaffold with design and team rules   <- main
```

**Remote:** `origin git@github.com:pjgrenyer/cairn.git`. `main` has been
pushed; `plan/scaffold-and-domain` is **local only** so far. Push it when
resuming if you want it on the remote.

**Working tree:** clean.

---

## What's been agreed

- **Project:** Cairn — single-user TODO service. Manual + email ingest.
- **Stack:** Next.js on Vercel, AWS API Gateway HTTP API + Lambda + DynamoDB,
  SES inbound, Terraform IaC, eu-west-2.
- **Auth:** single shared API key (Vercel server env var → API Gateway).
- **Email auth:** allow-list of senders + DKIM check.
- **Labels:** predefined coloured labels managed in app.
- **Cost:** ≈ £0.50–£1 / month.

Spec lives at `docs/superpowers/specs/2026-05-22-cairn-design.md`.

## What plans exist

- **Plan 1 (current):** scaffold + `packages/domain` — pure-function business
  logic for TODOs and Labels, fully tested behind a repository interface.
  No AWS, no HTTP. Located at
  `docs/superpowers/plans/2026-05-22-scaffold-and-domain.md`. **14 tasks**, none executed.

- **Plan 2 (future, not yet written):** `services/api` Lambda + Terraform for
  API Gateway + Lambda + DynamoDB. Stand the service up end-to-end for manual
  TODOs over HTTP.

- **Plan 3 (future, not yet written):** `services/email-ingest` Lambda +
  Terraform for SES inbound + S3 + DLQ.

- **Plan 4 (future, not yet written):** `apps/web` (Next.js UI on Vercel
  + BFF route handlers).

The intent is to write Plan 2 only after Plan 1 is merged so it can reflect
anything we learn during implementation.

## Rules installed

`.claude/rules/`:
- `haven-cross-repo.md`
- `haven-github.md`
- `haven-repos.md`
- `haven-testing.md` *(written here, will eventually move back into the
  `haven-checkout` plugin in the marketplace — see header of that file)*
- `haven-workflow.md`

The four `haven-cross-repo`, `haven-github`, `haven-repos`, `haven-workflow`
files come from the `haven-checkout` plugin (installed via
`/plugin marketplace add HavenEngineering/haven-claude-marketplace` then
`/plugin install haven-checkout` and `Skill: haven-checkout:setup`). The
testing rules in `haven-testing.md` are new and were written in this session.

## Skills/plugins required for resume

- The Haven marketplace must be installed:
  `/plugin marketplace add HavenEngineering/haven-claude-marketplace`
  then `/plugin install haven-checkout`. This makes
  `haven-checkout:setup`, `haven-checkout:coding-standards`,
  `haven-checkout:create-ticket`, and the `ts-code-reviewer` agent
  available.
- The `superpowers` plugin is also expected (provides
  `superpowers:writing-plans`, `superpowers:executing-plans`,
  `superpowers:subagent-driven-development`, etc.).

## Decisions worth remembering (already in spec/plan, but flagged here)

- Local git only on the previous machine — second GitHub account
  (`pjgrenyer`) auth was flaky. Repo was eventually pushed to
  `git@github.com:pjgrenyer/cairn.git` after the user fixed auth.
- The `chore/initial-scaffold` branch was renamed to `main` accidentally
  before the first push; the team chose to leave the scaffold commit on
  `main` and branch from there for future work, rather than rewrite history.
- `Repository` GSI: DynamoDB can't have a Boolean partition key, so the spec
  records that `done` will be projected to a derived string field
  (`"open"` / `"done"`) at write time. Plan 2 will need to wire that up.
- DLQ for `email-ingest` is an SQS queue, retention 14 days. Listed as a
  Terraform module in Plan 3 (yet to be written).

---

## Next action when resuming

You're at the **execution-handoff step** of the writing-plans flow.
Two options:

1. **Subagent-Driven (recommended)** — invoke
   `superpowers:subagent-driven-development` against
   `docs/superpowers/plans/2026-05-22-scaffold-and-domain.md`.
   Fresh subagent per task, two-stage review.
2. **Inline Execution** — invoke `superpowers:executing-plans` against the
   same file. Tasks run in-session with checkpoints.

Either way, work happens on the existing `plan/scaffold-and-domain` branch
and Task 1 is the first thing to do. The Haven workflow rule (no work on
`main`) is enforced by a hook, so stay on the feature branch.

When Plan 1 is merged, remember to come back here and write Plan 2.

---

## Resuming on a different machine

```bash
git clone git@github.com:pjgrenyer/cairn.git
cd cairn

# Plan 1 branch isn't pushed yet — skip this if you pushed it before stopping
# git checkout -b plan/scaffold-and-domain    # (or pull if it was pushed)
git checkout plan/scaffold-and-domain         # if it was pushed

# Make sure the marketplace is available in this Claude install
# /plugin marketplace add HavenEngineering/haven-claude-marketplace
# /plugin install haven-checkout

# Then read this file and the plan, and continue from "Next action".
cat docs/superpowers/SESSION-STATE.md
cat docs/superpowers/plans/2026-05-22-scaffold-and-domain.md
```
