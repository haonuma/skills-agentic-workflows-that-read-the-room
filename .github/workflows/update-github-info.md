---
name: Update GitHub Info
description: Refresh Mona's GitHub website content from official GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "Mona: "
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info

## Task

Refresh `site/content/github-info.md` with concise, practical updates for Mona's website.

1. Read `notes/mona-notes.md` and follow its editorial guidance.
2. Fetch `https://github.blog/latest/` and `https://github.blog/changelog/`.
3. Select only recent, developer-relevant updates from those official sources.
4. Update `site/content/github-info.md` with accurate, short summaries that name the source.
5. Do not modify any other file.

## Safe Outputs

- Use `create-pull-request` to propose the content update for Mona to review; do not write directly to `main`.
- Use `noop` with a short explanation when there is no material website update to propose.