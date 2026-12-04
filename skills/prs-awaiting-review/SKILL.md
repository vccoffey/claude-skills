---
name: prs-awaiting-review
description:
  List the open PRs waiting on review in a GitHub org or repo, grouped by
  requested reviewer, or refresh a pasted list. Invoked as /prs-awaiting-review
  [org | owner/repo].
disable-model-invocation: true
---

# PRs awaiting review

## Scope

Take the first that applies, as the search qualifier `SCOPE`:

1. An org (`org:NAME`) or repo (`repo:OWNER/NAME`) named in the invocation
2. The org of the current repo's `origin`
3. Ask the user

## Fetch

```sh
gh api graphql --paginate -f q="SCOPE is:pr is:open draft:false" -f query='
query($q: String!, $endCursor: String) {
  search(query: $q, type: ISSUE, first: 50, after: $endCursor) {
    pageInfo { hasNextPage endCursor }
    nodes { ... on PullRequest { number title url createdAt reviewDecision
      repository { name }
      reviewRequests(first: 20) { nodes { requestedReviewer {
        ... on User { login } ... on Team { slug } } } }
      latestOpinionatedReviews(first: 20) { nodes { state } }
      reviews(last: 50) { nodes { author { login } submittedAt } }
      commits(last: 50) { nodes { commit {
        committedDate messageHeadline parents { totalCount } } } }
    } } } }'
```

## Filter

Keep a PR only when it has a review request. Drop it when:

- `reviewDecision` is `APPROVED`, or
- `reviewDecision` is null (the repo requires no reviews) and the latest reviews
  include `APPROVED` and no `CHANGES_REQUESTED`.

## Format

- Heading `**PRs waiting on review**`.
- One group per requested reviewer, headed `**login (count)**`. Order groups by
  count, largest first. A PR with several reviewers appears under each.
- Put a blank line before and after every heading.
- Within a group, newest `createdAt` first.
- One list item per PR: `- [repo#number](url) title · note · note`, with as many
  notes as apply, or none:
  - `changes requested` when `reviewDecision` is `CHANGES_REQUESTED`.
  - For a reviewer who has reviewed before, judge the commits after their last
    review:
    - none: `re-review: no new commits`
    - every one has two parents: `re-review: only merge commits`
    - otherwise: `re-review: changes committed`

Give the list in the final message inside a fenced `markdown` code block, so the
raw link syntax survives copying from the terminal.

When refreshing a pasted list, list under the block what changed: PRs dropped as
approved, PRs dropped because no review is requested now, and notes that
changed. Always list open non-draft PRs that have no reviewer requested.
