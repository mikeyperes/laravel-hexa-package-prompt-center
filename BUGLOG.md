# Bug log

## PROMPT-CENTER-BUG-001 - Delete route targeted a missing method

- Severity: High. Prompt deletion could not complete because its route named `delete` while the controller implements `destroy`.
- Patch: correct only the action binding, preserving the URL, route name, middleware and existing deletion/logging behavior.
- Guard: PromptCenterServiceTest dispatches a real DELETE request against an in-memory database and verifies that only the selected template is removed.
