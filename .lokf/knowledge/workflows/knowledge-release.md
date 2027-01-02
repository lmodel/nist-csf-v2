---
type: Service
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, `.github/workflows/knowledge-release.yaml`: dispatched with a release's tag, or started by a published release once `KNOWLEDGE_RELEASE_ENABLED` is true, its `pack` job builds the bundle zip, the domain schema as `schema-<tag>-nist-csf-v2.yaml`, an evidence table and the Copilot skills, each with its checksum, when the bundle or the schema changed or `force` is set, and its `attach` job uploads them with a signed build-provenance attestation."
resource: .github/workflows/knowledge-release.yaml
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` is the workflow named "Knowledge Release", a copy of the ktl-sidecar template. It runs when dispatched by hand with a tag, and on each published release once the repository variable `KNOWLEDGE_RELEASE_ENABLED` is `true`.[^knowledge-release.yaml] Its `pack` job, under a read-only token, resolves the tag and compares the bundle and the domain vocabulary at it with the newest earlier release that carries a bundle. When either changed, or the manual run's `force` input is set, it validates the bundle against the domain schema, runs the conventions script, and builds:

- the bundle zip;
- the schema copy named `schema-<tag>-nist-csf-v2.yaml`, with any local file it imports beside LOKF core merged in;
- the evidence table, `evidence-<tag>-nist-csf-v2.tsv`, one row per concept's `generated` record and `verified` event;
- one Copilot skill zip per instructions file under `.lokf/m365/`, once `KNOWLEDGE_M365_ENABLED` is `true`.

Each asset gets its own `.sha256`. Its `attach` job alone can write: it checks every file against its checksum, attests build provenance for a public repository or a private one with `KNOWLEDGE_ATTEST_PRIVATE` set, keeps that attestation beside the files, and uploads everything to the release. `KNOWLEDGE_RELEASE_NAME` names the assets when the repository's name is not wanted.

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key and the jobs
