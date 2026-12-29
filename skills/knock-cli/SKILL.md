---
name: knock-cli
description: Guidelines for working with the Knock CLI to manage workflows, templates, and other notification resources in a Knock project.
---

# Knock CLI skill

This skill provides comprehensive guidelines for working with the Knock CLI to manage workflows, templates, and other notification resources.

## Overview

The Knock CLI skill includes detailed rule sets covering:

1. **CLI installation and authentication** - How to install and authenticate with the Knock CLI, including temporary accounts for users without one
2. **Knock directory structure** - Understanding the knock directory layout and configuration
3. **CLI commands reference** - Pull, push, resource management, variable, and asset commands
4. **Workflow templates** - Structures, patterns, and best practices for workflows and templates
5. **Guides and message types** - Working with in-app guides for lifecycle messaging and message types as their schema
6. **Partials** - Reusable template building blocks for email design systems
7. **Broadcasts** - One-time sends to an audience
8. **Warehouse syncs** - Syncs from a data warehouse into Knock
9. **Goals** - Outcomes to measure, such as conversions
10. **Reusable requests** - HTTP requests that workflows share

## How to use this skill

### Before managing resources

Run `knock environment list` before choosing an environment:

- If the account has one environment, environments are not enabled. Commands without `--environment` target the account's default environment (production on new accounts), `knock push` creates drafts there, and `knock commit` publishes those drafts live. Do not use promotion or branch commands.
- If the account has multiple environments, environments are enabled. Commands without `--environment` still target the account's default environment (development when environments are enabled); pass an explicit environment when needed. Branch commands apply to development, and commits can be promoted through the environment sequence.
- Goals are the exception in both models: `knock push` and `knock goal push` publish them right away, with no draft. Tags and preference categories also change right away.
- In either model, scope commits to the resource being changed with `--resource-type` and `--resource-id`. Leave drafts uncommitted unless the user asked to publish them.

### For initial setup

When setting up a new project with Knock:

1. **Start with installation and authentication** (`rules/cli-installation-authentication.md`)
   - Verify the CLI is installed
   - Authenticate with a service token, a dashboard account, or a temporary account you create with `knock signup` when the user has no Knock account. Check for existing credentials before you create one. For background, see https://knock.app/auth.md
   - Initialize the project with `knock init`
   - `knock init` and the `new` commands work without a login, so you can write local files before you authenticate

2. **Understand the directory structure** (`rules/knock-directory-structure.md`)
   - Learn the knock.json configuration
   - Understand resource organization

### For managing resources

When working with Knock resources:

1. **Use the CLI commands reference** (`rules/cli-commands-reference.md`)
   - Pull resources from Knock to your local project
   - Push changes back to Knock
   - Work with specific resource types

2. **Follow workflow and template guidelines** (`rules/workflow-templates.md`)
   - Understand template modes and structures
   - Avoid common mistakes with file paths and variables
   - Follow best practices for workflow modifications

### For managing guides and message types

When working with in-app guides (banners, modals, announcements):

1. **Start with guides and message types** (`rules/guides-and-message-types.md`)
   - Understand that guides are separate from workflows (lifecycle messaging vs notifications), and that a workflow can make recipients eligible for a committed guide with an `in_app_guide` step. Never substitute an `in_app_feed` message for a guide
   - Message types define the schema; guides reference them via `schema_key` and `schema_variant_key`
   - Guide order and throttling live in `guides/groups.json`, which is not promoted with guides
   - Use built-in types (banner, modal, card) when possible; create custom message types when needed

2. **Discover before creating**
   - Run `knock message-type list` to see available message type keys
   - Run `knock guide list` to see existing guides
   - Use exact keys from output when creating new guides

### For working with partials

When building reusable email components (callouts, quote blocks, comment cards):

1. **Start with partials** (`rules/partials.md`)
   - Understand partial file structure and `partial.json` schema
   - Define `input_schema` for block editor fields (same format as message type variant fields)
   - Use `visual_block_enabled: true` for partials that appear in the email visual block editor

2. **Create and push**
   - Run `knock partial new -k <key> -n "Name" -t html --force` to scaffold
   - Add `input_schema` and edit content; validate and push with `knock partial push <key>`

### For broadcasts

1. **Use the broadcasts rule** (`rules/broadcasts.md`)
   - Test a broadcast with `knock broadcast run --sandbox-mode`
   - Never run `knock broadcast send` until the user approves it. It messages the whole audience, and a sent broadcast can't be cancelled

### For goals and reusable requests

1. **Use the goals rule** (`rules/goals.md`) to measure an outcome
   - A pushed goal is live right away, so get approval before you push one to production
2. **Use the reusable requests rule** (`rules/reusable-requests.md`) for an HTTP request that several workflows share

### For warehouse syncs

1. **Use the warehouse syncs rule** (`rules/warehouse-syncs.md`)
   - Run `knock warehouse list` to check that a warehouse is connected. The CLI can't connect one
   - `knock warehouse-sync push` saves a draft, and `knock warehouse-sync run` uses the published version

### When there is no command for a task

1. **Call the Management API with `knock mapi`** (`rules/cli-commands-reference.md` → "Management API requests")
   - Run `knock mapi list --search <text>` to find an endpoint, and add `--describe` to a request to see its params without sending it

### For managing variables and assets

When working with `vars.<key>` values or hosted images:

1. **Use the variable and asset command sections** (`rules/cli-commands-reference.md`)
   - Run `knock variable list` to see existing keys before referencing `vars.<key>` in templates
   - Set secret values with `--value-stdin` or `--value-file`, never as a command-line argument
   - Run `knock asset upload <file>` and use the returned URL in templates

### For modifying workflows and templates

When making changes to workflows or templates:

1. **Always read before writing** - Understand existing structure before modifying
2. **Use visual blocks for new emails** - Always default to visual blocks mode; only use HTML mode if explicitly requested
3. **Use correct variable namespaces** - `data` for trigger payload, `vars` for environment variables
4. **Verify file path references** - Paths are relative to the file containing the reference
5. **Push after modifying** - Local file changes are not synced to Knock until you push. Run `knock workflow push <key>` (or the equivalent for other resource types) for changes to take effect.

## Rule files reference

- `rules/cli-installation-authentication.md` - Installation, authentication, and temporary accounts
- `rules/knock-directory-structure.md` - Directory structure and configuration
- `rules/cli-commands-reference.md` - CLI commands for resource management, variables, and assets
- `rules/workflow-templates.md` - Workflow and template structures and best practices
- `rules/guides-and-message-types.md` - Guides and message types for lifecycle messaging
- `rules/partials.md` - Partials and reusable template building blocks
- `rules/broadcasts.md` - Creating, testing, and sending broadcasts
- `rules/warehouse-syncs.md` - Managing and running warehouse syncs
- `rules/goals.md` - Creating, pushing, attaching, and cloning goals
- `rules/reusable-requests.md` - Creating and publishing reusable requests

## Quick reference

### Common commands

```bash
# Temporary account, when the user has no Knock account (deleted after 24 hours unless claimed)
knock signup --force                     # Create the account and save its service token
knock headless status                    # Check its status and when it expires
knock headless claim --email <email>     # Get a link and code for a person to claim it

# Initialize a new project (--knock-dir skips the prompt; v1.8.3 or later)
knock init --knock-dir=./knock

# Pull all resources from Knock (--force skips confirmation prompts)
knock pull --force

# Pull a specific workflow
knock workflow pull <workflow-key> --force

# Push all resources to Knock (push never prompts)
knock push

# Push a specific workflow
knock workflow push <workflow-key>

# Push a specific email layout
knock layout push <layout-key>

# Create a workflow locally (no login needed; replace placeholder channel keys before pushing)
knock workflow new --key=<key> --name="Name" --steps=email,in_app_feed --force

# Test a workflow without sending real messages
knock workflow run <workflow-key> --recipients=<user-id> --data='{}' --sandbox-mode

# List channels (discover valid channel_key values before creating workflows)
knock channel list

# Guide and message type commands
knock message-type list          # Discover message type keys before creating guides
knock guide list                 # List existing guides
knock guide push <guide-key>     # Push a guide after modifying
knock guide list-groups          # Guide order and throttling (groups.json)
knock guide push --all --groups-only --environment=<env>   # Push only groups.json, e.g. after promoting guides
knock message-type push <key>    # Push a message type after modifying

# Partial commands (email design system building blocks)
knock partial list               # List existing partials
knock partial new -k <key> -n "Name" -t html --force   # Create a new partial
knock partial pull <key> --force # Pull a partial from Knock
knock partial push <key>         # Push a partial after modifying
knock partial validate <key>     # Validate a partial locally

# Archive, unarchive, and discard (workflows, guides, partials, reusable requests; audiences have archive and discard only; restore one with knock mapi)
knock workflow discard <key> --environment=<env> --force   # Drop uncommitted changes; cannot be undone
knock workflow archive <key> --environment=<env> --force   # Archives in EVERY environment, deletes the local directory
knock workflow unarchive <key> --environment=<env>         # Restores it, inactive

# Tags and preference categories (account-wide, in config/; no environment or commit)
knock tag list
knock tag pull --all --force     # Writes config/tags.json
knock preference-category push --all

# Variable commands (account-wide `vars.<key>` values; not included in knock pull/push)
knock variable list              # List variables and overrides (secret values are never shown)
knock variable set <key> --type=public --value=<value>   # Create or update a variable
knock variable pull --force      # Pull variables into variables.json
knock variable push --force      # Push variables from variables.json

# Asset commands (account-wide image hosting)
knock asset upload ./logo.png    # Upload a JPEG, PNG, or GIF and get a hosted URL
knock asset archive <asset-id> --force

# Commit a specific resource only (publishes it live when the target is production)
knock commit -m "message" --resource-type=workflow --resource-id=<key> --force

# With environments enabled, get the commit ID and promote only that commit
knock commit list --resource-type=workflow --resource-id=<key>
knock commit promote --only=<commit-id> --force

# Broadcasts (not included in knock pull/push)
knock broadcast push <key> --environment=<env>
knock broadcast run <key> --recipient=<user-id> --environment=<env> --sandbox-mode   # Test with one user

# Call any Management API endpoint
knock mapi list --search <text>
knock mapi <path> --describe     # Show params without sending
knock mapi <path>

# Run a prompt with the Knock agent (not available on temporary accounts)
knock agent "<prompt>" --response-only

# Undo a commit with a new commit (discards uncommitted changes to that resource)
knock commit revert <commit-id> --environment=<env> --force
```

### Key concepts

- **knockDir**: The directory where Knock resources are stored (configured in knock.json). `knock.json` can also set `include` and `exclude` key lists per resource directory to limit bulk pulls and pushes
- **Resource types**: workflows, layouts, guides, message-types, translations, partials, audiences, reusable-requests, goals, schemas, tags, preference categories, broadcasts, warehouse syncs
- **Variables and assets**: Account-wide, with no branch or commit. `knock variable` commands use a single `variables.json` file, and `knock pull`/`knock push` skip both. Secret variable values are never returned or written locally
- **Tags and preference categories**: Account-wide, with no environment, branch, or commit. `knock pull`/`knock push` include them in `config/`, except that `knock push --branch` skips them unless `--include-config` is passed
- **Guides vs workflows**: Guides are for lifecycle messaging (banners, modals); workflows are for notifications. A workflow's `in_app_guide` step makes a recipient eligible for a guide
- **Template modes**: Visual blocks (default for new emails) vs HTML (only when explicitly requested)
- **Variable namespaces**: `data` (trigger payload), `vars` (environment variables), `recipient`, `actor`, `tenant`

### Important patterns

1. **Use `--force` on commands with prompts** - Many CLI commands (`new`, pull, commit, promote, revert, activate, archive, discard) display interactive confirmation prompts. Always pass `--force` to skip them in automated/agent contexts. Without it, a `new` command can create nothing and still exit 0. `--force` skips the CLI's prompt, not the user's approval: get that first for anything that publishes, sends, or deletes.
2. **Push after every change** - Local edits stay local until pushed. No push = no update in Knock.
3. **File path references use `@` suffix**: `"content@": "visual_blocks/1.content.md"`
4. **Paths are relative to containing file**: Don't double the step directory
5. **Always use `data.` for trigger payload values**, not `vars.`
6. **Read existing files before modifying** to preserve structure
7. **Discover channel keys before creating workflows** - Run `knock channel list` to get valid `channel_key` values
8. **Discover message type keys before creating guides** - Run `knock message-type list` to get valid message type keys
9. **Scope every commit when working on a single resource** - Use `--resource-type` and `--resource-id`; on a production-only account, that commit publishes the resource live. When environments are enabled, use `knock commit promote --only=<commit-id>` to promote only that commit. Never run promotion commands on a production-only account.

## Best practices summary

1. **Pull before editing** - Sync latest changes before making modifications
2. **Push after modifying** - Local changes are not persisted to Knock until explicitly pushed
3. **Read before writing** - Understand existing structure to avoid data loss
4. **Use correct namespaces** - `data` for dynamic payload, `vars` for environment constants
5. **Visual blocks by default** - Use visual blocks for new emails; preserve existing mode when editing
6. **Verify paths** - File references are relative to the containing file
7. **Test changes** - Validate workflows after pushing changes
8. **Hand over temporary accounts** - If you created the account with `knock signup`, give the user the claim link and code, and tell them when Knock deletes the account
9. **Respect the account's environment model** - On a production-only account, leave pushed changes as drafts unless the user asks to publish; a scoped commit publishes live. Only use branches and promotion when `knock environment list` shows that environments are enabled.
