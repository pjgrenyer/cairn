# Cross-Repository Work

When working across multiple repositories (common for aligned changes to checkout and myaccount):

## Git commands: use `git -C`

For all git operations targeting a different repo, use `git -C <path>` instead of
`cd <path> && git ...`. This avoids compound shell commands that trigger permission prompts:

```bash
# Good - single command, no cd
git -C <path-to-repo> status

# Bad - compound command, triggers approval prompt
cd <path-to-repo> && git status
```

`git -C` works with all subcommands (`log`, `diff`, `checkout`, `push`, `fetch`, etc.).

## Non-git commands: change directory first

When switching to a different repo for non-git work (`gh`, `npm`, `npx`, test runners, etc.),
issue a standalone `cd` as its own Bash call, then run commands normally:

```bash
# Step 1 - standalone cd (single command)
cd <path-to-repo>

# Step 2 - subsequent calls run in that directory
npm test
```

Do **not** use compound `cd <path> && <command>`.

## General Rules

* When switching repos, always `cd` to the new repo as a standalone Bash call before running
  any commands there. Verify you are in the correct directory if in doubt (`pwd`).

* When issuing parallel commands for different repos, each parallel call must set its own
  working directory independently.

* When making the same change across repos, complete and verify one repo at a time rather than
  interleaving.
