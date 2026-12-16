---
title: Guides and message types
description: Working with Knock Guides for lifecycle messaging and message types as their schema
tags:
  - knock
  - cli
  - guides
  - message-types
  - in-app
  - lifecycle
  - banners
  - modals
category: knock-cli
last_updated: 2026-12-16
---

# Guides and message types

## Guides vs workflows

Guides and workflows are separate resources, but a workflow can make a recipient eligible for a guide with an `in_app_guide` step:

| Concept | Purpose | Model |
|--------|---------|-------|
| **Workflows** | Notification delivery | Triggered by events (API, user actions); sends email, SMS, push, in-app feed messages |
| **Guides** | Lifecycle messaging | Rendered in-app by your application based on targeting and activation rules |

Use workflows for **notifications** (order confirmations, password resets, comment alerts). Use guides for **lifecycle messaging** such as:

- Upgrade prompts and paywalls
- Outage or maintenance banners
- Feature announcements
- Welcome modals and onboarding
- In-place promotional UI

### `in_app_feed` vs `in_app_guide`

These are different channel types, and an agent must not substitute one for the other:

- **`in_app_feed`**: a workflow step that sends a notification-style message to the recipient's in-app feed (e.g., "Someone commented on your post"). The content lives in the workflow step's template.
- **`in_app_guide`**: a guide's channel (the guide's `channel_key`), and also a workflow step type that references a guide by `guide_key`. The content lives in the guide, not in the workflow.

If the user asks for a guide, banner, modal, or card, build a guide. If they want it to appear as part of a journey (for example, an upgrade card followed by a delayed email), build the guide and reference it from the workflow with an `in_app_guide` step. Do not replace it with an `in_app_feed` message.

## Message types overview

A **message type** is the schema for guide content. It defines:

- Which fields editors can author (title, body, buttons, etc.)
- One or more **variants** (e.g., default, single-action, multi-action)
- A **template preview** for the Knock dashboard editor

Every guide step references a message type and one of its variants. The guide's `values` object must match the fields defined in that variant.

### Built-in message types

Knock provides three pre-built message types:

| Key | Description |
|-----|-------------|
| `banner` | Top-of-page banner with title, body, optional buttons |
| `modal` | Centered modal with overlay, title, body, optional image and buttons |
| `card` | Inline card with headline, title, body, optional image and buttons |

Built-in message types are **immutable**. To customize their schema, clone the message type in the dashboard and then modify the clone. Do not attempt to edit built-in types via the CLI.

### Custom message types

Create custom message types when you need:

- Different field structure than banner/modal/card
- Headless components that map to your own UI
- Schemas tailored to specific use cases (e.g., changelog card, paywall)

Use `knock message-type new` to scaffold a new message type locally, or create it in the dashboard and pull it.

## Message type file structure

Message types live under `message-types/{key}/` in your Knock directory:

```
message-types/{message-type-key}/
├── message_type.json    # Schema and metadata
└── preview.html         # Optional; Liquid template for dashboard preview
```

### message_type.json

```json
{
  "name": "Banner",
  "description": "A banner at the top of our product.",
  "icon_name": "Flag",
  "variants": [
    {
      "key": "default",
      "name": "Default",
      "fields": [
        {
          "type": "text",
          "key": "title",
          "label": "Title",
          "settings": { "required": true, "default": "Banner title" }
        },
        {
          "type": "markdown",
          "key": "body",
          "label": "Body",
          "settings": { "required": true }
        },
        {
          "type": "boolean",
          "key": "dismissible",
          "label": "Dismissible?",
          "settings": { "default": true }
        }
      ]
    }
  ],
  "preview@": "preview.html",
  "$schema": "https://schemas.knock.app/cli/message-type.json"
}
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `name` | Display name in the dashboard |
| `description` | Optional description |
| `icon_name` | Icon for the template editor |
| `variants` | Array of variants; each must have `key`, `name`, `fields` |
| `preview@` | File path to preview HTML (relative to message type directory) |

Every schema must define a variant with `key: "default"`.

### Field types

| Type | Description |
|------|-------------|
| `text` | Single-line text |
| `textarea` | Multi-line plain text |
| `markdown` | Markdown editor (rendered as HTML) |
| `boolean` | Checkbox (true/false) |
| `select` | Single-select from options |
| `multi_select` | Multi-select from options |
| `url` | URL field |
| `button` | Button with `text` and `action` subfields |
| `image` | Image with `url`, `alt`, `action` subfields |

### Preview HTML

The preview is a Liquid template that renders in the dashboard editor. Use field keys as variables:

```liquid
<div class="banner__title">{{ title }}</div>
<div class="banner__body">{{ body }}</div>
```

Use variant conditionals for variant-specific UI:

```liquid
{% if variant == "single-action" or variant == "multi-action" %}
  <button>{{ primary_button.text }}</button>
{% endif %}
{% if variant == "multi-action" %}
  <button>{{ secondary_button.text }}</button>
{% endif %}
```

## Guide file structure

Guides live under `guides/{key}/` in your Knock directory. `knock guide pull --all` also writes `groups.json` in the guides directory (see "Guide order and throttling"):

```
guides/
├── groups.json
└── {guide-key}/
    └── guide.json
```

### guide.json

```json
{
  "name": "Welcome Modal",
  "channel_key": "knock-guide",
  "steps": [
    {
      "ref": "step_1",
      "schema_key": "modal",
      "schema_semver": "0.0.1",
      "schema_variant_key": "single-action",
      "values": {
        "title": "Welcome!",
        "body": "Thanks for signing up. Get started with our quick tour.",
        "dismissible": true,
        "primary_button": {
          "text": "Start tour",
          "action": "/onboarding"
        }
      }
    }
  ]
}
```

**Guide-level fields:**

| Field | Description | Required |
|-------|-------------|----------|
| `name` | Display name for the guide | Yes |
| `channel_key` | The key of the `in_app_guide` channel. Discover with `knock channel list` and use the key where `Type` is `in_app_guide`. | Yes |

**Step fields:**

| Field | Description | Required |
|-------|-------------|----------|
| `ref` | Unique step reference | Yes |
| `schema_key` | Message type key (e.g., `banner`, `modal`, `card`, or a custom key) | Yes |
| `schema_semver` | Semver of the message type (e.g., `"0.0.1"`). Find this in the message type's `__readonly.semver` field after pulling it, or default to `"0.0.1"` for newly created types. | Yes |
| `schema_variant_key` | Variant key from the message type (e.g., `default`, `single-action`) | Yes |
| `values` | Object matching the variant's field keys | Yes |

The `values` object must include every field defined in the selected variant. For `button` fields, both `text` and `action` must be non-empty strings.

## Guide order and throttling

Each environment with an in-app guide channel has one guide group, with the key `default`. It sets the order guides are shown in and how long to wait between throttled guides. `knock guide pull --all` writes it to `guides/groups.json`, keyed by group key:

```json
{
  "default": {
    "display_interval": { "unit": "hours", "value": 24 },
    "preview_url": null,
    "display_sequence": {
      "unthrottled": ["outage-banner"],
      "throttled": ["welcome-modal", "upgrade-card"]
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `display_interval` | How long to wait after one throttled guide is shown before showing the next. `unit` is `minutes`, `hours`, or `days`. `null` clears it |
| `preview_url` | URL used to preview guides from the dashboard. `null` clears it |
| `display_sequence` | Guide keys in display order. `unthrottled` guides skip the display interval and come first |

- `knock guide push --all` pushes the guides, then `groups.json`. Pushing a single guide never changes groups. Knock checks that every guide key in the sequence exists in the target environment.
- Group changes take effect right away in that environment, including production. They are not committed, even with `--commit`, and are not promoted with guides.
- After promoting guides, push `groups.json` to the destination with `knock guide push --all --groups-only --environment=<destination>`. A `groups.json` pulled from development lists every guide there, so first remove any guide that was not promoted.
- Until the project has an in-app guide channel, there are no guide groups, and `knock guide pull --all` removes any `groups.json`.
- `knock guide list-groups` and `knock guide get-group default` show what Knock holds.

## Making recipients eligible from a workflow

A workflow can make a recipient eligible for a guide with an `in_app_guide` channel step. When the step runs, Knock adds the recipient to a managed audience behind the guide's targeting. If the run includes a tenant, the recipient is added as a user-tenant pair.

```json
{
  "ref": "upgrade_guide",
  "type": "channel",
  "channel_type": "in_app_guide",
  "guide_key": "upgrade-card"
}
```

- `guide_key` is required. The step has no `template` and needs no `channel_key`; the guide's content and channel stay in `guide.json`. `knock workflow new` scaffolds this step with `"guide_key": "<GUIDE KEY>"` for you to replace.
- The guide must be **committed** in the same environment as the workflow before the workflow can reference it. Commit and promote the guide first, then the workflow, then any later changes to the guide's targeting. If the workflow is promoted first, `guide_key` doesn't resolve and the step is invalid there.
- Eligibility is not display. The recipient must also pass the guide's own targeting and activation rules, and your application must fetch (or refetch) guides before it renders. Guide throttling still applies.
- If the guide is later archived or returned to an uncommitted state, runs skip the step and log the error.
- To target recipients only through the workflow, leave the guide's own audience empty.

See https://docs.knock.app/designing-workflows/in-app-guide-step for details.

## Personalization

Guide values support Liquid. Available namespaces:

| Namespace | Description |
|-----------|-------------|
| `data` | Custom data passed from the app to the guides API |
| `vars` | Environment variables |
| `recipient` | Current user (full user object) |
| `tenant` | Tenant object if provided |

Example:

```json
{
  "title": "Hi {{ recipient.name | default: 'there' }}!",
  "body": "You're on the {{ data.plan | default: 'free' }} plan."
}
```

## CLI commands

### Guide commands

| Command | Description |
|---------|-------------|
| `knock guide list` | List all guides |
| `knock guide get <key>` | Display a single guide |
| `knock guide new` | Create a new guide (use `-k`, `-n`, `-m` for key, name, message type) |
| `knock guide pull [key]` | Pull guide(s); use `--all` for all |
| `knock guide push [key]` | Push guide(s); use `--all` for all |
| `knock guide validate [key]` | Validate guide(s) locally |
| `knock guide activate <key>` | Activate or deactivate a guide |
| `knock guide open <key>` | Open guide in dashboard |
| `knock guide generate-types` | Generate TypeScript/Python/Go/Ruby types for guides |
| `knock guide list-groups` | List guide groups |
| `knock guide get-group <key>` | Display a single guide group |
| `knock guide archive <key>` | Archive a guide |
| `knock guide unarchive <key>` | Restore an archived guide |
| `knock guide discard <key>` | Discard a guide's uncommitted changes |

For guide groups, see "Guide order and throttling". For `archive`, `unarchive`, and `discard`, see `rules/cli-commands-reference.md` → "Archive, unarchive, and discard".

### Message type commands

| Command | Description |
|---------|-------------|
| `knock message-type list` | List all message types |
| `knock message-type get <key>` | Display a single message type |
| `knock message-type new` | Create a new message type (use `-k`, `-n`) |
| `knock message-type pull [key]` | Pull message type(s); use `--all` for all |
| `knock message-type push [key]` | Push message type(s); use `--all` for all |
| `knock message-type validate [key]` | Validate message type(s) locally |
| `knock message-type open <key>` | Open message type in dashboard |

**Note:** Message type push and validate accept any available environment. When `--environment` is omitted, they target the account's default environment.

## Key gotchas

### Guides are not workflows, but workflows can reference them

A guide's `steps` hold content, not notifications, and your application renders the guide via the guides API. To connect a guide to a workflow, see "Making recipients eligible from a workflow".

### `knock guide new` scaffold is incomplete

The `knock guide new` command generates a `guide.json` that is **missing two required fields**: `channel_key` (on the guide) and `schema_semver` (on each step). Pushing or validating the scaffold as-is will fail. Always add both fields before pushing. See the [guide.json](#guidejson) section for the correct structure.

### `channel_key` is required on every guide

Every guide must include a `channel_key` pointing to an `in_app_guide` channel. Without it, the API returns `"channel_key" can't be blank`. Run `knock channel list` and use the key where the `Type` column shows `in_app_guide` (commonly `knock-guide`).

### `schema_semver` is required on every guide step

Every guide step must include `schema_semver` matching the message type's version. Without it, the API returns a **misleading** error: `"steps[0].schema_key" template schema not found` — even though the message type key is correct and exists. This error does **not** mean the key is wrong; it means the semver is missing.

To find the correct semver:
1. Pull the message type: `knock message-type pull <key> --force`
2. Look at `__readonly.semver` in `message_type.json` (e.g., `"0.0.1"`)

For newly created message types, the semver is always `"0.0.1"`.

### Custom message types must be committed before guides can reference them

A pushed-but-uncommitted custom message type cannot be used by guides. The API will return `"schema_key" template schema not found`. You must commit the message type first (via the dashboard or `knock commit`), then push the guide.

### Message types must exist first

Before creating a guide, ensure the message type it references exists. Run `knock message-type list` to discover available message type keys. Use `-m <message-type-key>` when running `knock guide new`.

### Built-in types are immutable

The `banner`, `modal`, and `card` message types cannot be edited. To customize, clone the message type in the dashboard and use the clone's key.

### Guide values must match the schema

Each guide step's `values` object must match the fields of the selected `schema_key` + `schema_variant_key`. Missing or extra keys can cause validation errors.

### Button field values must be non-empty

When a message type variant includes a `button` field (e.g., `primary_button`), the guide's `values` must provide both `text` and `action` as **non-empty strings**. An empty `action` (e.g., `"action": ""`) will cause a validation error: `"fields[N].action.value" can't be blank`. Use a meaningful action URL or a placeholder like `"submit"` or `"dismiss"`.

### Always push after modifying

Local changes to guides and message types are not synced to Knock until you push:

```bash
knock guide push <guide-key>
knock message-type push <message-type-key>
```

### Discover before creating

Before creating guides or message types:

```bash
knock message-type list   # See available message type keys
knock guide list          # See existing guides
knock channel list        # Find the in_app_guide channel key
```

Use the exact keys from this output—don't assume keys from examples or other projects.

## Creating a guide end-to-end

The recommended workflow for creating a guide from the CLI:

```bash
# 1. Discover available message types and channels
knock message-type list
knock channel list

# 2. Create (or pull) the message type
knock message-type new -k my-type -n "My type" --force
# Edit the message_type.json with your fields and variants
knock message-type push my-type

# 3. Commit only the message type (required before guides can reference it).
#    On a production-only account, this publishes it live; get user approval first.
knock commit -m "Add my-type message type" \
  --resource-type=message_type --resource-id=my-type --force

# 4. Find the schema_semver after pushing
knock message-type pull my-type --force
# Check __readonly.semver in message_type.json (e.g., "0.0.1")

# 5. Scaffold the guide
knock guide new -k my-guide -n "My guide" -m my-type --force

# 6. Fix the scaffolded guide.json (add missing required fields)
#    - Add "channel_key": "<your-in_app_guide-channel-key>" at the guide level
#    - Add "schema_semver": "<semver>" to each step

# 7. Push the guide
knock guide push my-guide

# 8. Optional: make recipients eligible from a workflow.
#    Commit the guide first (with user approval), then add an in_app_guide step
#    with "guide_key": "my-guide" to the workflow and push it.
knock commit -m "Add my-guide" --resource-type=guide --resource-id=my-guide --force
knock workflow push <workflow-key>
```

### Example: upgrade card followed by a delayed email

When asked for an upgrade journey with an in-app guide card and a follow-up email, create and commit the guide as above, then reference it from the workflow. Do not use an `in_app_feed` step for the card:

```json
{
  "name": "Upgrade journey",
  "steps": [
    {
      "ref": "upgrade_card",
      "type": "channel",
      "channel_type": "in_app_guide",
      "guide_key": "upgrade-card"
    },
    {
      "ref": "wait_3_days",
      "type": "delay",
      "settings": { "delay_for": { "unit": "days", "value": 3 } }
    },
    {
      "ref": "upgrade_email",
      "type": "channel",
      "channel_type": "email",
      "channel_key": "<email-channel-key>",
      "template": {
        "subject": "Ready to upgrade?",
        "visual_blocks@": "upgrade_email/visual_blocks.json"
      }
    }
  ]
}
```

## Best practices summary

1. **Understand the model** — Guides are for lifecycle messaging; workflows are for notifications. A workflow can make a recipient eligible for a guide with an `in_app_guide` step, and never substitutes an `in_app_feed` message for a guide
2. **Message type first** — Create or pull the message type before creating guides that use it
3. **Commit before referencing** — Custom message types must be committed before guides can use them
4. **Always add `channel_key` and `schema_semver`** — The CLI scaffold omits these required fields; add them manually before pushing
5. **Match the schema** — Guide step `values` must align with the variant's fields; button `action` values must be non-empty
6. **Use built-ins when possible** — Banner, modal, and card cover many use cases
7. **Discover keys** — Run `knock message-type list`, `knock guide list`, and `knock channel list` before creating
8. **Push after changes** — Local edits are not persisted until pushed
9. **Validate before push** — Use `knock guide validate` and `knock message-type validate` to catch errors early
10. **Sync guide order after promoting** — Guide groups are not promoted; push `groups.json` with `knock guide push --all --groups-only --environment=<destination>`, after removing any guide that was not promoted
