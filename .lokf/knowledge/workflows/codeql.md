---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/codeql
genre: reference
title: CodeQL (codeql.yml)
description: "The CodeQL workflow, `.github/workflows/codeql.yml`: on a push to main, every pull request, a Wednesday 03:41 UTC schedule and by hand, its analyze job scans the Python, the JavaScript/TypeScript and the GitHub Actions workflows with GitHub's CodeQL, with no build step, and uploads each finding to code scanning."
resource: .github/workflows/codeql.yml
sources:
  - id: codeql.yml
    resource: .github/workflows/codeql.yml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
---

# CodeQL (codeql.yml)

`.github/workflows/codeql.yml` is the workflow named "CodeQL". It runs on a push to `main`, on every pull request, every Wednesday at 03:41 UTC and by hand.[^codeql.yml] Its one job, `analyze`, runs in a matrix over three languages, `actions`, `javascript-typescript` and `python`, each read by GitHub's CodeQL with `build-mode: none`, so no language is built or run. The job holds `contents: read` beside the `security-events: write` its upload needs.

[^codeql.yml]: .github/workflows/codeql.yml, the header comment, the on key and the jobs
