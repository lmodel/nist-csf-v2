---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/lint-and-docs
genre: reference
title: Lint & docs (lint-and-docs.yaml)
description: "The Lint & docs workflow, `.github/workflows/lint-and-docs.yaml`: on a push to main, every pull request, a Monday 06:00 UTC schedule and by hand, four jobs run ShellCheck, actionlint, the word budgets of CONTRIBUTING.md (1000) and SECURITY.md (900), and markdownlint, lychee and codespell over the Markdown."
resource: .github/workflows/lint-and-docs.yaml
sources:
  - id: lint-and-docs.yaml
    resource: .github/workflows/lint-and-docs.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T08:31:58Z"
---

# Lint & docs (lint-and-docs.yaml)

`.github/workflows/lint-and-docs.yaml` is the workflow named "Lint & docs". It runs on a push to `main`, on every pull request, every Monday at 06:00 UTC to catch link rot, and by hand.[^lint-and-docs.yaml] It has four read-only jobs:

- `lint-scripts` runs ShellCheck over the tree;
- `lint-workflows` runs actionlint;
- `word-budgets` fails when `CONTRIBUTING.md` passes 1000 words or `SECURITY.md` 900;
- `validate-markdown` runs markdownlint under `.markdownlint-cli2.jsonc`; lychee under `lychee.toml`, with this repository's links on `main` remapped to the checkout, checked a second time a minute later, and failing only when that second pass still finds a broken link other than a `raw.githubusercontent.com` 503; and codespell over every tracked Markdown file.

[^lint-and-docs.yaml]: .github/workflows/lint-and-docs.yaml, the header comment, the on key and the jobs
