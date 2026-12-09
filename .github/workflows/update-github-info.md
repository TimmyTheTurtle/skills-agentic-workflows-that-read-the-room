---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:

- `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/ (web fetch this page)
- GitHub Changelog: https://github.blog/changelog/ (web fetch this page)
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/ (web fetch this page)

Update `site/content/github-info.md` with concise, practical updates for
readers and include source context when content comes from the GitHub Blog or
GitHub Changelog.

Open a pull request for Mona to review.
Use a pull request title that mentions Mona or GitHub Info.
Do not write directly to `main`;
rely on `safe-outputs` with `create-pull-request`.

If there are no meaningful updates to make, call `noop` with a brief reason
instead of opening a pull request.
