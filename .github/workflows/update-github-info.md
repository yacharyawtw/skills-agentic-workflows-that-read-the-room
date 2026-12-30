---
name: update-github-info
description: Refresh the GitHub information page from the GitHub Blog, GitHub Changelog, and Awesome Copilot.
intent: Keep Mona's GitHub information page current with concise, practical, source-backed updates.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
engine: gemini
model: gemini-3.5-flash-lite
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
safe-outputs:
  threat-detection: false
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
    draft: true
---

# Update GitHub Info

Refresh the GitHub information page for Mona's review.

1. Read `notes/mona-notes.md` and follow its editorial guidance.
2. Fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and `https://awesome-copilot.github.com/workflows/`.
3. Review the current `site/content/github-info.md`.
4. Update only `site/content/github-info.md` with short, practical GitHub guidance.
5. Use concise summaries and mention the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows source for any new item.
6. Do not copy large portions of source pages; paraphrase and add only useful details.
7. If the sources provide no meaningful or new information, make no content changes and call `noop` with a brief reason.
8. When a useful update is available, use the configured `create-pull-request` safe output to open a pull request for Mona to review.
9. In the pull request description, summarize the updates and name all source URLs that were checked.
