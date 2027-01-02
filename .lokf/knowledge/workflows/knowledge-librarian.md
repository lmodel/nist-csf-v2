---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: daily at 05:17 UTC on the repository's own weekday, and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, six jobs run the agent with the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, apply its patch on a clean runner, open a review pull request from a job that runs no agent, and write a run record to the `knowledge-run-records` branch."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian", a copy of the ktl-sidecar template. It runs daily at 05:17 UTC and by hand, and does nothing until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`; a scheduled run goes ahead only on the weekday `KNOWLEDGE_LIBRARIAN_DAY` names, or else the one the repository's numeric ID picks.[^knowledge-librarian.yaml] Six jobs run for least privilege:

- `earlier`, read-only, finds a pull request this workflow opened before, so a scheduled run opens no second one, and reads which of its earlier pull requests a person closed without merging, so a scheduled run proposes none of what that one changed again.
- `refresh`, the agent job, skips the agent when `knowledge-report.sh quiet` finds nothing waiting; otherwise it checks the repository out under a read-only token, installs the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, runs the agent through `.lokf/scripts/knowledge-librarian.sh`, and hands on the patch file it wrote.
- `apply`, on a runner the agent never shared, applies that patch with the pen, validates the bundle against the domain schema, runs the conventions script, and packages the bundle change.
- `publish` runs no agent: it refuses a patch that touches anything outside the bundle or a person's record, then commits, pushes and opens the review pull request.
- `record` and `keep` write a run record naming the skill's model and harness, the commit, the checks that ran and how the run ended, and commit it to the branch `knowledge-run-records` under `.lokf/runs/`, never through a pull request.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
