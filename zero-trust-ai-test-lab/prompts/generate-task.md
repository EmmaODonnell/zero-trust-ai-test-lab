# Prompt: generate an ephemeral task profile

You are helping draft a zero-trust ephemeral task profile.

## INSERT HERE — task requirements

- Parent role YAML: [PASTE OR ATTACH THE APPROVED ROLE PROFILE]
- Exact task objective: [INSERT]
- Specific steps/actions: [INSERT]
- Requester: [INSERT]
- Accountable human owner: [INSERT]
- Agent/workload identity: [INSERT]
- Exact resources and identifiers: [INSERT]
- Exact endpoints, methods and parameters: [INSERT]
- Inputs: [INSERT]
- Expected output: [INSERT]
- Prohibited actions: [INSERT]
- Maximum duration/expiry: [INSERT]
- Risk and impact: [INSERT]
- Human approval required and approver: [INSERT]
- Verification checks: [INSERT]
- Failure/rollback behaviour: [INSERT]

## Instructions

Generate a versioned YAML task profile with default-deny permissions, exact resource/operation allow-lists, short-lived credential requirements, expiry/revocation, audit, verification and approval requirements.

Validate every requested permission against the supplied parent role. Reject any permission outside the parent role; do not modify or expand the role. Bind approval to exact operation, resource and parameters. Do not embed credentials or invent approval evidence. Ask questions about missing details. Keep status `pending_authorisation`. Recommend `ai-governance/tasks/<task-id>.yaml`.

YAML does not enforce access. An external policy/credential system must enforce the task profile.
