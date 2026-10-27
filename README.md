# Prompt Center

Manages reusable prompt categories and templates through PromptService.

- `/prompt-center` lists categories and templates; create and edit pages use the same package controller.
- Authenticated `DELETE /prompt-center/{id}` uses `PromptCenterController::destroy` and retains the `prompt-center.delete` route name for existing callers.
- `/prompt-center/settings` contains package settings.
- Mutations use the package models and central activity logging.

PromptCenterServiceTest covers default-template selection and isolated route deletion.
