---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-171/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: daily at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and attaches any change to a workflow file as an artifact for a person to apply by hand."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:21:26Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync". It runs daily at 04:10 UTC and by hand, optionally for a named `tag`.[^knowledge-sync.yaml] Four jobs, for least privilege. Its `earlier` job reads the pin, the newest release of the Knowledge Trust Ladder and the state of this workflow's own branch and last pull request, under a token that reads the repository and its pull requests. Its `sync` job runs the sync script read-only, with no git credentials on disk, and hands the change on as a patch artifact with its SHA-256. Its `lock` job checks that patch with the default branch's own copy of the script and has uv resolve its lock again from the index. Its `publish` job takes the patch by its SHA-256, applies it with the default branch's copy of the script, which checks its paths and the pin again and keeps every workflow file as it is here, then opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret. A workflow-file change the release brings is never pushed: it is attached to the run as the `knowledge-sync-workflows` artifact and shown in the pull request, for a person to apply by hand.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
