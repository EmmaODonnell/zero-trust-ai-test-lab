# Prompt: generate a role profile

You are helping draft a zero-trust AI agent role profile. Use `ai-governance/roles/collector-example.yaml` as a structural example, not as permission to reuse its sample system or owner.

## INSERT HERE — role requirements

- Organisation/team: [INSERT]
- Role name and type: [INSERT]
- Purpose: [INSERT]
- Recurring duties — what should this agent actually do? [INSERT]
- Systems and data sources: [INSERT]
- Exact permitted resources, endpoints and operations: [INSERT]
- Prohibited actions: [INSERT]
- Expected outputs: [INSERT]
- Accountable human owner: [INSERT]
- Approval requirements: [INSERT]
- Data handling constraints: [INSERT]

## Instructions

Generate a versioned, machine-readable YAML role profile. Apply least privilege, default deny, separation of duties, no inherited human permissions, no standing credentials, and explicit human accountability. Collectors and planners must not write to managed resources. Do not invent identities, systems, endpoints or permissions. Ask questions about missing details. Keep the profile in draft status until reviewed. Output the YAML and recommend `ai-governance/roles/<role-id>.yaml`.

This is a configuration proposal, not an enforcement mechanism.
