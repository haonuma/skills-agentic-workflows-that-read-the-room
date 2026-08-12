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
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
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
2. Use these official sources:
   - **GitHub Blog:** `https://github.blog/latest/`
   - **GitHub Changelog:** `https://github.blog/changelog/`
  - **Awesome Copilot Workflows:** `https://awesome-copilot.github.com/workflows/`
3. Select only recent, developer-relevant updates from those official sources.
4. Update `site/content/github-info.md` with accurate, short summaries that name the source.
5. Do not modify any other file.

## Safe Outputs

- Create and open a pull request for Mona to review using the `create-pull-request` safe output; do not write directly to `main`.
- Use `noop` with a short explanation when there is no material website update to propose.