---
name: merge-pr
description:
  Merge a pull request, stacked or not. Use whenever a PR is to be merged,
  whether asked directly or as the last step of another skill. Not for PRs
  opened by bots.
---

# Merge PR

- A PR opened by a bot (`gh pr view <n> --json author` shows `is_bot: true`,
  e.g. renovate, dependabot) is out of scope: follow that bot's own workflow, or
  ask the user if there is none.
- Merge only where the user's instructions allow it. A repo whose PRs need an
  approving review is merged only once the PR has one; until then, stop and say
  so.
- A PR is stacked when `gh api repos/{owner}/{repo}/pulls/<n> --jq .stack` is
  not `null` (a `gh stack`, the github/gh-stack extension). Merging it also
  merges every PR below it in the stack, so each of those must be one the user
  asked to merge, and must have its approving review where the repo needs one.

## Steps

1. If the PR is a draft, mark it ready for review (`gh pr ready <n>`).
2. If it has conflicts with its base, stop. They are resolved by the caller or
   the user, then this skill starts again.
3. Wait for CI checks (`gh pr checks <n> --watch`). If any fail, stop and report
   them.
4. Merge with
   `gh pr merge <n> --squash --delete-branch --subject <s> --body <b>`, unless
   the user, the caller or the repo's instructions name another merge method for
   this PR. Word the subject and body tightly: what changed and why, with
   user-facing changes first and technical detail after. Leave out notes about
   how the PR was produced, such as review findings and whether they were fixed
   or skipped; those stay in the PR description.

   A stacked PR is merged with `gh stack merge <n> --squash --yes` instead, in
   one all-or-nothing step with the PRs below it. It cannot set a message:
   GitHub writes each squash commit from the repo's squash setting
   (`squash_merge_commit_title` and `squash_merge_commit_message` from
   `gh api repos/{owner}/{repo}`). Before merging, tell the user the title and
   body that setting will produce, so they can edit the PR description first.

   Once it merges, GitHub keeps the PRs above open, retargets the lowest to the
   trunk and rebases their branches, giving each a new head. So, before merging:
   - Check whether the base branch dismisses stale approvals:
     `dismiss_stale_reviews` in its branch protection, or
     `dismiss_stale_reviews_on_push` in its rulesets. If it does, every open PR
     above will lose its approval: tell the user which ones. If you can't read
     either setting, say so; don't assume.
   - In a separate step, check each branch above for commits its remote lacks.
     Push them first, or if they aren't yours to push, stop and report them.

   After it merges, bring each local copy of those branches in line:
   `git fetch`, and on each, `git reset --keep origin/<branch>`.

5. Report what merged.
