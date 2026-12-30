---
name: update-github-info
description: Refresh Mona's GitHub information page from the GitHub Blog and Changelog
intent: Keep Mona's GitHub information page accurate and useful through concise, sourced updates proposed for human review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine: copilot
copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - api.github.com
    - raw.githubusercontent.com
    - copilot
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
  edit: true
  web-fetch: true
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    allowed-files:
      - "site/content/github-info.md"
    draft: false
    if-no-changes: "warn"
---

# Update GitHub Info

Read [notes/mona-notes.md](../../notes/mona-notes.md) and use its editorial guidance.

Use web fetch to review:

- https://github.blog/latest/
- https://github.blog/changelog/

Also read the current [site/content/github-info.md](../../site/content/github-info.md).

Update only `site/content/github-info.md` with a concise, practical summary of relevant GitHub Blog and GitHub Changelog developments. Preserve Mona's editorial angle and existing structure unless a small structural improvement makes the page clearer.

For each update derived from the Blog or Changelog, mention the source and retain a link to the official GitHub post or changelog entry. Do not invent facts or add unsupported claims. Prefer recent, developer-relevant changes and keep each summary short.

When there is no meaningful new update, call `noop` with a brief reason and do not create a pull request.

When there is a useful update, use `create-pull-request` to open a pull request with:

- a concise title
- a short summary of what changed
- a note that the changes are for Mona to review
