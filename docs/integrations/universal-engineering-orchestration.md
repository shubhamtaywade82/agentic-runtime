# Universal Engineering Orchestration Integration

**Status:** Unaudited
**Proposed local role:** Nothing beyond a local pointer until D0 audit

## Canonical documents

The canonical programme documentation is maintained in `agentic-sdlc-kit`.

- Canonical repository: `agentic-sdlc-kit`
- Architecture path: `docs/architecture/universal-engineering-orchestration/README.md`
- Operations path: `docs/operations/universal-engineering-orchestration/README.md`

## Local integration scope

- Current execution entry points: To be audited.
- Current state writes: To be audited.
- Current completion paths: To be audited.
- Retry and recovery paths: To be audited.
- Public consumers: To be audited.
- Assigned work packages: None.
- Acceptance evidence: None.

## Local authority boundary

This repository may own its runtime processes and local state as audited.
It must not independently own universal work lifecycle, policy approval,
evidence acceptance, or governed work completion.

## Required reading for local work

Read only the documents required by the assigned work package.

## Evidence

Local implementation PRs must identify:

- Central work-package ID.
- Source and resulting revisions.
- Tests executed and not executed.
- Existing developer work preserved.
- Recovery and rollback behavior.
- Unsupported integration scope.
