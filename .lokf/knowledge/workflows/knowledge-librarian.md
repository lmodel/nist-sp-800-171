---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-171/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: daily, on the one weekday `KNOWLEDGE_LIBRARIAN_DAY` names or else the one the repository's own numeric ID picks, and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, it runs an agent with the ktl-librarian skill installed from the pinned `ktl` package in a read-only job, applies its patch with the pen and validates the bundle in a second read-only job, and opens a review pull request from a third job that runs no agent; two more jobs write and commit a run record."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:21:26Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian". It is inert until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`. It runs daily at 05:17 UTC and by hand; a scheduled run goes ahead only on the weekday `KNOWLEDGE_LIBRARIAN_DAY` names, or else the one the repository's numeric ID picks, so repositories that share one agent account spread their runs across the week. A run a person starts goes ahead on any day.[^knowledge-librarian.yaml]

Six jobs, for least privilege. Its `earlier` job, read-only, decides whether today is this repository's day and reads what became of the pull requests this workflow opened before: one still open stops a scheduled run from opening a second beside it, and one closed without merging is not proposed again by a scheduled run until it changes. Its `refresh` job runs in the `knowledge-librarian` Environment, under a read-only token with no git credentials on disk: it installs the lokf sidecar, installs the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, skips the agent when `knowledge-report.sh quiet` finds nothing waiting, and otherwise runs the agent `AGENT_CLI` names, checks its write scope, and hands its patch file on as an artifact. Its `apply` job, also read-only, applies that patch with the default branch's own pen on a clean checkout, validates the bundle and runs the conventions script, and hands the resulting bundle change on as a second patch artifact. Only its `publish` job, which runs no agent, holds the token that checks the patch again, refuses one that touches a person's record or writes outside the bundle, pushes the branch and opens the review pull request. Its `record` and `keep` jobs write a run record naming the skill, the model, the harness and how the run ended, and commit it to the `knowledge-run-records` branch outside any pull request. The workflow never pushes to the default branch and never merges.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
