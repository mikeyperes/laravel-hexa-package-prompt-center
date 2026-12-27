# laravel-hexa-package-prompt-center

Keeps reusable AI prompts in named categories, one of which can be the default of its category, and gives them to other code by category or by a fixed key. It does not send a prompt to any AI service and does not fill in placeholders inside a prompt.

## Identity

- Kind: Laravel package
- Package slug: `prompt-center`
- Composer name: `hexawebsystems/laravel-hexa-package-prompt-center`
- PHP namespace: `hexa_package_prompt_center`
- Version: `2.1.8`
- Installed on: Publish

## Required packages and tools

- PHP `^8.2`: the language, declared in `composer.json`.
- Laravel: routes, views, migrations and models. Not declared in `composer.json`.
- Alpine.js: the create, edit and default buttons on the pages, loaded by the host's layout.
- Hexa Core: the page layout, sign-in and role checks, sidebar links, package card, documentation entry and activity log. Not declared in `composer.json`.

## Features

- **Prompt library.** Lists every category with its prompts, and creates, edits and deletes a prompt. Use it at `/prompt-center`. A prompt has a category, name, key, text, notes and a default mark. Main file: `src/Prompts/Categories/Http/Controllers/PromptCenterController.php`.
- **Default prompt per category.** Marking a prompt as default removes the mark from the others in its category. A category can have no default. Call `PromptService::setDefault($templateId)`, or use Set Default on the list. Main file: `src/Prompts/Categories/Services/PromptService.php`.
- **Fixed keys.** Every prompt saved on the pages gets a unique key (`slug`), made from its name when left blank, with `-2`, `-3` and so on added when it is taken. Other code can keep using the key after the prompt is renamed, as long as the key itself is kept.
- **Prompts for other code.** `PromptService` in `src/Prompts/Categories/Services/PromptService.php`:
  - `getDefault($categorySlug)`: the category's default prompt, or `null`.
  - `getByTemplateSlug($templateSlug)`: the prompt with that key, or `null`.
  - `getByCategory($categorySlug)`: the category's prompts by name, empty when the category is unknown.
  - `getAllCategories()`: every category with its prompts, in sort order.

## How it is used

Every route needs a signed-in user whose role allows that route name (`web`, `auth`, `locked`, `system_lock`, `two_factor`, `role`).

| Route | Name | What it does |
| --- | --- | --- |
| `GET /prompt-center` | `prompt-center.index` | Lists categories and prompts |
| `GET /prompt-center/create` | `prompt-center.create` | New prompt form; `?category_id=<id>` picks the category |
| `POST /prompt-center` | `prompt-center.store` | Saves a new prompt |
| `GET /prompt-center/{id}/edit` | `prompt-center.edit` | Edit form |
| `PUT /prompt-center/{id}` | `prompt-center.update` | Saves an edit |
| `DELETE /prompt-center/{id}` | `prompt-center.delete` | Deletes one prompt |
| `POST /prompt-center/{id}/set-default` | `prompt-center.set-default` | Makes it the category's default |
| `GET /prompt-center/settings` | `prompt-center.settings` | Shows the version and a link to the library |
| `GET /raw-prompt-center` | `prompt-center.raw` | Lists the package's functions; it runs none of them |

The package has no commands.

## Settings

The settings page has no fields. `config/prompt-center.php` holds:

- `prompt-center.enabled`: default `true`. When `false`, the package loads no routes, views or migrations.
- `prompt-center.version`: the version shown on the settings page.

## Stored data

- `prompt_categories`: name, unique `slug`, description and sort order. The migrations add five categories: `general-article-spin`, `local-news`, `tabloid`, `press-release` and `pr-article`.
- `prompt_templates`: category, name, unique `slug`, `body`, `notes` and `is_default`. Deleting a category deletes its prompts.

The migrations are in `database/migrations/`.

## Extension points

- A new category is a row in `prompt_categories`, added by a migration. No page creates one.
- The package offers no events and no contracts.

## What it calls

- Hexa Core: `PackageRegistryService`, `DocumentationService` and `hexaLog()`, which records each prompt created, updated, deleted or made default.
- No outside service.

## Code layout

- `src/Prompts/Categories/`: the controller, the category model and `PromptService`.
- `src/Prompts/Templates/`: the prompt model.
- `src/Prompts/Settings/`: the settings page controller.
- `src/Providers/`: the service provider.
- `config/`, `routes/`, `database/migrations/`, `resources/views/`: defaults, routes, tables and pages.
- `tests/`: the tests.
- `BUGLOG.md`: the bug log. Its entries are named `PROMPT-CENTER-BUG-<number>`.

## Tests

Covered: changing a category's default, reading prompts by category, and deleting only the chosen prompt. Creating and editing are not covered.

Run from the application root: `php scripts/test-packages.php --package=laravel-hexa-package-prompt-center`
