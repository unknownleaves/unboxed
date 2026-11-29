# Claude + ChatGPT collaboration protocol
The repository is the shared source of truth. Neither assistant needs to directly message the other; the owner can direct each to read this folder and review the other's commits. No assumption of autonomous cross-assistant communication.
## Workflow
1. Read this review, current main, recent PRs and the handoff log before editing.
2. Agree on one scoped task, acceptance criteria and owner; record in the log. Avoid overlapping edits to the same files.
3. Create a focused branch from current main, implement with regression tests, and open a PR. Include changed behavior, risks, evidence, migration/rollback and remaining issues.
4. Other assistant independently reviews actual diff, runs or inspects tests, checks security and performance, and leaves actionable comments. Do not treat AI agreement as proof.
5. Resolve review comments; owner decides on merge. Never force push or bypass checks. Do not release or bump version without explicit authorization.
6. Update handoff log with PR/commit links, actual test results, unresolved findings and next task. Keep archival review intact.
## Suggested responsibilities (flexible)
Claude: implementation and feature development where assigned. ChatGPT: independent architectural/security review, test design, performance analysis and UI proposals; either can implement or review, but prefer independent review of each change. Owner sets direction and approves releases.
## Definition of done
Tests cover success and failure; no regression in supported formats or OS behavior; data preservation and cancellation verified; documentation updated; benchmark evidence for performance claims; review and CI complete.
## Handoff log
| Date | Agent | Task | Status | Evidence / next action |
|---|---|---|---|---|
| 2026-11-29 | ChatGPT | Static v1.1.0 review | Documented | Start Phase 1 with path safety and transactional extraction tests; no implementation or runtime validation yet |
## Prompt for either assistant
Read docs/chatgpt-review/README.md and collaboration.md, inspect current code and PRs, then propose or implement the next approved roadmap task on a separate branch. Report test evidence, risks and handoff notes. Do not overwrite another assistant's unmerged work.
