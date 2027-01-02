---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: every day at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request, opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and holds any change to the workflows themselves as an artifact for a person to apply."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync", a copy of the ktl-sidecar template. It runs every day at 04:10 UTC, so a release reaches this host within a day, and by hand.[^knowledge-sync.yaml] Its `earlier` job, read-only, reads the pin in `.lokf/pyproject.toml`, the newest release, and the state of this workflow's branch and last pull request. Its `sync` job runs `.lokf/scripts/knowledge-sync.sh`, which moves the pin, relocks, reads the release's manifest and templates, and writes the copies that differ, under a read-only token with no git credentials on disk. Its `lock` job checks that patch again with the default branch's copy of the script and has `uv` resolve the lock afresh from the index. Its `publish` job applies the checked patch, opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret, which belongs in the `knowledge-sync` Environment, and attaches any change to a workflow file as a `knowledge-sync-workflows` artifact rather than pushing it, since a workflow pushed with a token could read every repository secret. Without the secret, it attaches the patch to the run instead and opens nothing.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
