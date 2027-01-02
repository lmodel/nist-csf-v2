---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/scorecard
genre: reference
title: Scorecard (scorecard.yml)
description: "The Scorecard workflow, `.github/workflows/scorecard.yml`: on a push to main, a Tuesday 05:17 UTC schedule and by hand on the default branch, its analysis job runs the OpenSSF Scorecard and publishes the result the README's badge shows, and uploads each finding to code scanning."
resource: .github/workflows/scorecard.yml
sources:
  - id: scorecard.yml
    resource: .github/workflows/scorecard.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
---

# Scorecard (scorecard.yml)

`.github/workflows/scorecard.yml` is the workflow named "Scorecard". It runs on a push to `main`, every Tuesday at 05:17 UTC and by hand, and a manual run proceeds only on the default branch.[^scorecard.yml] Its one job, `analysis`, holds `security-events: write` and `id-token: write`, checks the repository out read-only, runs the `ossf/scorecard-action`, which publishes the result to Scorecard's API, and then uploads the SARIF file to code scanning.

[^scorecard.yml]: .github/workflows/scorecard.yml, the header comment, the on key and the job
