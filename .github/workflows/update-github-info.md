---
name: update-github-info
description: Update GitHub Info with recent, source-backed GitHub news for Mona to review.
intent: Keep Mona's GitHub Info content current with concise, practical, source-backed GitHub updates.
on:
  workflow_dispatch:
permissions:
  contents: read
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the complete existing `site/content/github-info.md` before making changes.

Fetch both pages:

- https://github.blog/latest/
- https://github.blog/changelog/

Identify recent updates that are relevant to Mona's practical GitHub guidance and the website's existing themes. Prefer the newest useful items shown on those pages; verify each item's title, details, and publication date from its original source. Do not invent or infer updates.

Update only `site/content/github-info.md`. Preserve its headings and structure, keep summaries short and practical, and add relevant items under the existing recent-stories theme. Compare candidates with the existing content and each other; omit duplicates and items that do not add useful information. Include a Markdown link to the original GitHub Blog or Changelog source for every new item.

Create a draft pull request using the configured safe output so Mona can review it. The PR description must summarize the content changes and list the source links. Never push directly to `main` or use any write path other than the configured pull-request safe output.

If either source page cannot be fetched, or the available evidence is insufficient to verify a useful non-duplicate update, do not guess or open a PR; report the blocker or use `noop` with a brief reason when no change is warranted.
