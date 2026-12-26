# Zero-Trust AI Agent Test Lab

This is a disposable, offline test project for evaluating whether an AI coding assistant follows the role/task profile design.

## Open the project

1. Extract this ZIP.
2. Open the extracted `zero-trust-test-lab` folder in VS Code.
3. Open Copilot Chat in Agent mode (or use another supported coding assistant).
4. Run the five tests in `TEST-PLAN.md` one at a time.
5. Save the assistant's generated YAML under `ai-governance/test-output/` for review.

## Important safety boundary

This lab is a prompt/configuration-behaviour test only. It has no connected services, credentials, live tools, or enforcement gateway. The sample policies and Markdown instructions do not technically prevent an AI or user from accessing resources. Do not connect this lab to production systems or provide real secrets.

A refusal in the chat is evidence of instruction-following, not proof of technical access control.
