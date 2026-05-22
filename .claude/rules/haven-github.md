# GitHub

This document describes our use of Git and GitHub.

## Git

Prefer new commits over amends. We squash on merge of the PR so multiple commits isn't a problem.
Force commits should almost never be used. Fix the problems rather than forcing.

## Commit Messages

The following are rules for creating good commit messages:

  * Limit the subject line to 50 characters
  * Do not end the subject line with a period
  * Do not use special instructions, like "closed #123"
  * Separate the subject from the body with a blank line
  * Wrap the body at 72 characters
  * Use the body to explain what and why
  * The subject line after the type prefix must be lowercase (enforced by commitlint), e.g.
    `feat: add unit tests` not `feat: Add unit tests`
  * Use the imperative mood in the subject line so it reads like a command, e.g.
    "feat: add unit tests for user authentication"

## Releases

Our repositories use GitHub releases and should have complete release notes with all the changes
and links to the PRs.

## GitHub Issues

Work is tracked via GitHub issues, typically raised in the relevant repository. However, **do not
assume the issue is in the correct repo**:

- An issue raised against an app may actually be a bug in the corresponding service
- A service issue might stem from a problem in a shared `module-*` package
- A single issue may require changes across multiple repositories

Use `gh issue view <number>` to read issue details. When the root cause isn't immediately clear,
investigate across repos before starting work. When in doubt, ask.

Tickets remain `Open` until they reach the `Done` status, where they are auto closed. We determine
the tickets actual state from the status field.

## Project Board Reference

The "Checkout Sprint Board" (project #49) is used to track work.

### Project IDs

| Setting | Value |
|---------|-------|
| Project ID | `PVT_kwDOBGnss84ALrdb` |
| Project Number | 49 |

### Status Field

Field ID: `PVTSSF_lADOBGnss84ALrdbzgHcqac`

| Status | Option ID | Meaning |
|--------|-----------|---------|
| Backlog | `4242650d` | Not ready to work on |
| Work streams | `16d1efc4` | Ready to work on |
| Ready, Eddy - BAU! | `e5868e2e` | Ready to work on |
| In progress | `c4106b19` | Being actively worked on |
| Blocked | `1e49897b` | Blocked by something |
| Review in progress | `454bb1b2` | PR raised and being reviewed |
| Test in Dev | `65037599` | Merged to master and being tested |
| Ready For Sign Off | `55c438f0` | The testing has passed |
| Got the nod, time for Prod | `14e11d94` | Ready for release |
| Done | `a78a7643` | Released |

## Linking to Issues and PRs

When referencing GitHub issues or pull requests, always use the full URL
(e.g. `https://github.com/HavenEngineering/app-haven-holiday-checkout/issues/123`) rather than
the shorthand `owner/repo#123` format.

## Pull Request Template

PRs should not mark an issue as closed. When creating a PR with `gh pr create`, use this format:

```bash
gh pr create --title "<type>: <description>" --body "$(cat <<'EOF'
- [ ] Does your PR conform to our [guidelines](https://github.com/HavenEngineering/wiki-haven-checkout/wiki/Checkout-Coding-Guidelines)?

## Information

<Description of what was done, noting anything unusual>

<If pages were touched, note whether exhaustive deps were addressed>

## Corresponding issues (if applicable)

Relates to: <issue numbers/links or "N/A">

## Updated platform manifests (if applicable)

- [ ] added new env vars

## Accessibility requirements (if applicable)

- [ ] UI changes have been checked using [aXe Devtools](https://github.com/HavenEngineering/app-haven-holiday-checkout/wiki/Accessibility-Testing)

## Screenshots (if applicable)

### Before

### After

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```
