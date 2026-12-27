# What this package owns

The library of reusable AI prompts: its categories, its prompts and which one is the default.

- `Schema::create('prompt_categories'`: its table of prompt categories.
- `Schema::create('prompt_templates'`: its table of prompts.

## How to call it

- Call `hexa_package_prompt_center\Prompts\Categories\Services\PromptService`: a prompt by its key, a category's default prompt or all its prompts.
