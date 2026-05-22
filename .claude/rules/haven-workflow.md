# Workflows

## Iteration Workflow

When making changes to code:

  * Ensure you know what the requirements are, and what is being achieved
  * Make the change
  * Add any tests that are required
  * Ensure the code compiles, the linter is happy and the tests pass
  * Run the reviewer agent on the code
  * Commit the change

## Issue Workflow

  * Create ticket if one doesn't exist
  * Move the ticket to 'In progress'
  * Get the latest version of `main`/`master` from the relevant branch. Before branching, ensure
    a clean working tree: stash or commit any local changes, then
    `git fetch origin && git reset --hard origin/master` (or the relevant base branch) to avoid
    rebase conflicts from local divergence.
  * Create a branch called `ISSUE-<ticket number>`
  * Ensure you know what the requirements are, and what is being achieved
  * Split the work into chunks if it's a larger piece of work
  * Follow the iteration workflow for each chunk of work
  * Push the changes to `origin`
  * Create a PR
  * Run the reviewer agent on the PR (pass the PR number for full PR review)
  * Move ticket to 'Review in progress'
  * For each comment on the review follow the Iteration Workflow
  * Push the changes to `origin`
  * Once the PR is merged, delete the branch locally, move the ticket to 'Test in Dev'
