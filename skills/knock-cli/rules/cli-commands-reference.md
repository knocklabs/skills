---
title: CLI commands reference
description: Reference for Knock CLI commands including pull, push, and resource management
tags:
  - knock
  - cli
  - commands
  - temporary-account
  - pull
  - push
  - workflow
  - resources
  - variables
  - assets
  - archive
  - tags
  - preference-categories
  - branches
  - mapi
  - agent
category: knock-cli
last_updated: 2026-12-29
---

# CLI commands reference

## Core concepts

### Interactive prompts and the `--force` flag

Many Knock CLI commands display interactive confirmation prompts that require user input. This is critical for AI agents and automated scripts, because commands will hang or default to "no" if input is not provided. A command that defaults to "no" can still exit 0, so check that it did what you asked. The workflow, guide, partial, and reusable-request `archive` and `discard` commands, `knock audience discard`, `knock broadcast archive` and `cancel`, `knock commit revert`, and `knock mapi` instead fail in a terminal that is not interactive, with `Could not show the confirmation prompt because this is not an interactive terminal. Pass --force to skip it.`

**Commands that prompt for confirmation (and support `--force`):**

| Command | Prompt | When |
|---------|--------|------|
| `knock workflow pull <key>` | `Create a new workflow directory? (y/N)` | When the local directory doesn't exist yet |
| `knock layout pull <key>` | `Create a new email layout directory? (y/N)` | When the local directory doesn't exist yet |
| `knock guide pull <key>` | `Create a new guide directory? (y/N)` | When the local directory doesn't exist yet |
| `knock message-type pull <key>` | `Create a new message type directory? (y/N)` | When the local directory doesn't exist yet |
| `knock partial pull <key>` | `Create a new partial directory? (y/N)` | When the local directory doesn't exist yet |
| `knock pull`, and `knock <resource> pull --all` | `Pull latest … into <directory>?` | Every time. It overwrites the contents of the directory, so check for local edits you haven't pushed |
| `knock commit promote` | Confirmation prompt | When promoting changes between environments |
| `knock commit` | Confirmation prompt | When committing changes |
| `knock commit revert <commit-id>` | Confirmation prompt | When reverting a commit. `--force` is required with `--json` |
| `knock workflow activate` | Confirmation prompt | When activating/deactivating a workflow |
| `knock guide activate` | Confirmation prompt | When activating/deactivating a guide |
| `knock workflow archive <key>`, `knock guide archive <key>`, `knock partial archive <key>`, `knock reusable-request archive <key>` | Confirmation prompt | When archiving. `--force` is required with `--json` |
| `knock goal archive <key>`, `knock goal clone <key> <new-key>` | Confirmation prompt | Every time. Without a terminal, they do nothing and still exit 0 |
| `knock audience archive <key>` | Confirmation prompt | When archiving an audience. Without a terminal, it cancels instead of failing, so always pass `--force` |
| `knock workflow discard <key>`, `knock guide discard <key>`, `knock partial discard <key>`, `knock reusable-request discard <key>`, `knock audience discard <key>` | Confirmation prompt | When discarding uncommitted changes. `--force` is required with `--json` |
| `knock tag pull`, `knock preference-category pull` | Confirmation prompt | Every time. With `--all`, the file is overwritten |
| `knock variable pull` | Confirmation prompt | When pulling all variables into `variables.json`, or removing an entry that is not in Knock |
| `knock variable push` | Confirmation prompt | When pushing variables (unlike other `push` commands) |
| `knock variable delete <key>` | Confirmation prompt | When deleting a variable or clearing an environment override |
| `knock asset archive <asset-id>` | Confirmation prompt | When archiving an asset. `--force` is required with `--json` |
| `knock workflow new`, `knock guide new`, `knock message-type new`, `knock layout new`, `knock partial new`, `knock audience new`, `knock reusable-request new`, `knock broadcast new` | Create or overwrite the directory | Every time. Without `--force` or a terminal, they create nothing and still exit 0. Also pass the flags in the next table |
| `knock branch switch <slug>`, `knock branch merge <slug>`, `knock branch rebase <slug>`, `knock branch delete <slug>` | Confirmation prompt | When creating `.knockbranch` or updating `.gitignore` (`switch`), or every time (the others) |
| `knock broadcast send <key>`, `knock broadcast cancel <key>`, `knock broadcast archive <key>` | Confirmation prompt | Every time. `--force` is required with `--json`. Only send after the user approves |
| `knock broadcast pull`, `knock warehouse-sync pull` | Directory creation prompts | When the local directory doesn't exist yet, or with `--all` |
| `knock mapi <path>` | Confirmation prompt | For deletes, archives, and one-way actions such as commit, promote, and send |
| `knock signup` | Confirmation prompt | When creating a temporary account. `--force` is required with `--json`, or without a terminal |

**Handling prompts:** Pass `--force` to skip all confirmation prompts. Always use `--force` when running commands from agents or automated scripts:

```bash
# Pull without confirmation prompts
knock workflow pull <workflow-key> --force
knock pull --force

# Commit one workflow without prompts
knock commit -m "message" \
  --resource-type=workflow --resource-id=<workflow-key> --force

# With environments enabled, promote only that commit without prompts
knock commit promote --only=<commit-id> --force
```

**Commands that ask for input, and the flags that answer it:**

`--force` does not answer these questions. Pass the flags listed here, plus `--force` for the `new` commands.

| Command | Behavior |
|---------|----------|
| `knock init` | Asks for the resources directory. Pass `--knock-dir=<dir>` to skip it (v1.8.3 or later; on earlier versions, write `knock.json` directly). It has no `--force`. If a `knock.json` already exists, there is no need to run `knock init`. |
| `knock login` | Opens a browser window for authentication. Must be run manually by the user. |
| `knock headless claim` | Asks for an email. Pass `--email` to skip the prompt. Without a terminal, `--email` is required. |
| `knock workflow new`, `knock broadcast new` | Name, key, and steps. Pass `--name`, `--key`, and `--steps` (comma-separated, such as `email,in_app_feed`). |
| `knock guide new` | Name, key, and message type. Pass `--name`, `--key`, and `--message-type`. |
| `knock message-type new`, `knock layout new` | Name and key. Pass `--name` and `--key`. |
| `knock partial new`, `knock audience new` | Name, key, and type. Pass `--name`, `--key`, and `--type`. |
| `knock branch create` | Asks for a slug. Pass it as an argument: `knock branch create <slug>`. |
| `knock agent` | Starts a chat when run without a prompt. Pass the prompt as an argument. |
| `knock variable new` | Prompts only when it creates `variables.json`. Pass `--force` to skip the prompt. `--key` and `--type` are required. |

**Commands that never prompt (safe for direct execution):**

- All `list` commands with `--json`. Without it, they ask about paging when there is more than one page (see "List every page")
- All `get` commands
- `knock goal new`
- All `push` commands (`knock workflow push <key>`, `knock push`, etc.), except `knock variable push`
- All `validate` commands (`knock workflow validate <key>`, etc.)
- All `unarchive` commands (`knock workflow unarchive <key>`, `knock guide unarchive <key>`, `knock partial unarchive <key>`, `knock reusable-request unarchive <key>`, `knock broadcast unarchive <key>`)
- `knock whoami`
- `knock headless status`
- `knock headless claim` when you pass `--email`
- `knock workflow run` (trigger), `knock broadcast run`, and `knock warehouse-sync run`
- `knock agent` when you pass a prompt, and `knock feedback`
- Pull commands for a single key when its local directory already exists (updates in place without prompting)

### List every page

`list` commands for resources return one page at a time, up to 100 entries. Without a terminal, only the first page is printed, so a key that is missing from the output may be on a later page. Use `--json` and follow the cursor before you decide that a resource doesn't exist:

```bash
knock workflow list --json --limit=100
knock workflow list --json --limit=100 --after=<page_info.after from the previous page>
```

### Push required after changes

Local edits to Knock resources (workflows, layouts, partials, etc.) are not synced to Knock until you push. Always run the appropriate push command after modifying files—otherwise Knock continues using the previous version.

### Resource types

The Knock CLI manages several resource types:

| Resource | Description | Command prefix |
|----------|-------------|----------------|
| `workflow` | Notification workflows | `knock workflow` |
| `layout` | Email layout templates | `knock layout` |
| `guide` | In-app guides (lifecycle messaging) | `knock guide` |
| `message-type` | Message type schemas for guides | `knock message-type` |
| `channel` | Notification channels | `knock channel` |
| `translation` | Localization files | `knock translation` |
| `partial` | Reusable template partials | `knock partial` |
| `audience` | Audience definitions | `knock audience` |
| `reusable-request` | Reusable HTTP requests that workflows can reference | `knock reusable-request` |
| `goal` | Goals | `knock goal` |
| `broadcast` | Broadcasts | `knock broadcast` |
| `warehouse-sync` | Syncs from a data warehouse into Knock | `knock warehouse-sync` |
| `warehouse` | Connected data warehouses (read only) | `knock warehouse` |
| `source` | Data sources (read only) | `knock source` |
| `branch` | Branches off the development environment | `knock branch` |
| `schema` | Item schemas for users, tenants, and objects | `knock schema` |
| `commit` | Version control for changes | `knock commit` |
| `variable` | Account-wide variables (`vars.<key>`) | `knock variable` |
| `asset` | Account-wide image assets | `knock asset` |
| `tag` | Account-wide tags | `knock tag` |
| `preference-category` | Account-wide preference categories | `knock preference-category` |

### Global options

These options work with most commands:

| Option | Description |
|--------|-------------|
| `--environment` | Target environment slug. When omitted, uses the account's default environment |
| `--branch` | Slug of the branch to use. When omitted, uses the branch in `.knockbranch`, if `knock branch switch` set one |
| `--service-token` | Service token for authentication |
| `--region` | Region the account is in: `us` or `eu`. EU accounts need this, or `KNOCK_REGION`, with a service token |
| `--help` | Show help for the command |

`knock --help` lists every command, and `knock <command> --help` shows its flags.

Flags are matched by full name, so use `--environment=<env-slug>` rather than a short alias.

To override the resources directory, use `--knock-dir` on `knock pull` and `knock push`. Resource subcommands take their own directory flag instead, such as `--workflows-dir` on `knock workflow pull` and `--layouts-dir` on `knock layout pull`.

## Pulling resources

**Note:** Pull commands prompt for confirmation when creating new local directories, and whenever you pull everything. Use `--force` to skip these prompts (see [Interactive prompts and the `--force` flag](#interactive-prompts-and-the---force-flag)).

### Pull all resources

Sync all resources from Knock to your local project:

```bash
knock pull --force
```

This pulls all resource types into the configured `knockDir`, including tags and preference categories, which go in the `config/` directory (see "Tag and preference category commands"). `include` and `exclude` key lists in `knock.json` limit which resources are pulled (see `rules/knock-directory-structure.md`).

For tags, preference categories, and goals, a 401 or 403 response, or a 422 saying the feature is not enabled for the account, makes `knock pull` and `knock push` warn (`Skipping <directory or file>: …`) and carry on with the rest. Any other error, and any error on another resource type, stops the command.

### Pull specific resource types

Pull only specific resource types:

```bash
# Pull only workflows
knock workflow pull --all --force

# Pull only email layouts
knock layout pull --all --force

# Pull only translations
knock translation pull --all --force

# Pull only guides
knock guide pull --all --force

# Pull only message types
knock message-type pull --all --force
```

### Pull a specific resource

Pull a single resource by its key:

```bash
# Pull a specific workflow
knock workflow pull <workflow-key> --force

# Pull a specific email layout
knock layout pull <layout-key> --force
```

**Example:**

```bash
knock workflow pull order-confirmation --force
knock layout pull default --force
```

**Note:** If the local directory already exists, pulling a single key updates it in place without prompting, so `--force` is only needed the first time. Either way, a pull overwrites local edits you haven't pushed.

### Pull options

| Option | Description |
|--------|-------------|
| `--all` | Pull all resources of this type |
| `--environment` | Target environment |
| `--hide-uncommitted-changes` | Don't include uncommitted changes |
| `--force` | Skip confirmation prompts (always use in automated/agent contexts) |

## Pushing resources

### Push all resources

Push all local resources to Knock:

```bash
knock push
```

This pushes all resources from the configured `knockDir` to Knock, starting with tags and preference categories (see "Tag and preference category commands").

On a branch, `knock push --branch=<branch-slug>` skips the `config/` directory and prints `Skipping the config directory on a branch. Pass --include-config to push it.` Pass `--include-config` only when you mean to change tags and preference categories in every environment. Goals are not branched or committed, so every `knock push`, with or without `--branch`, publishes local goals in the environment right away (see `rules/goals.md`).

`include` and `exclude` key lists in `knock.json` limit which resources are pushed (see `rules/knock-directory-structure.md`).

### Push specific resource types

Push only specific resource types:

```bash
# Push only workflows
knock workflow push --all

# Push only email layouts
knock layout push --all

# Push only translations
knock translation push --all

# Push only guides
knock guide push --all

# Push only message types
knock message-type push --all
```

### Push a specific resource

Push a single resource by its key (the directory name):

```bash
# Push a specific workflow
knock workflow push <workflow-key>

# Push a specific email layout
knock layout push <layout-key>
```

**Example:**

```bash
knock workflow push order-confirmation
knock layout push default
```

### Push options

| Option | Description |
|--------|-------------|
| `--all` | Push all resources of this type |
| `--environment` | Target environment |
| `--commit`, `-m` | Commit changes with a message after pushing |
| `--force` | Overwrite whatever is stored in Knock. This is not about prompts, since push has none, so leave it out unless the user wants to replace what is in Knock |
| `--include-config` | `knock push` only, with `--branch`: also push tags and preference categories, which changes them in every environment |

### Push and commit

To push changes and commit them in one operation:

```bash
knock workflow push order-confirmation --commit -m "Updated order confirmation template"
```

## Workflow commands

### List workflows

```bash
knock workflow list
```

### Create a new workflow

```bash
knock workflow new --key=<workflow-key> --name="Workflow name" --steps=email,in_app_feed --force
```

Without a login (v1.8.3 or later), channel steps get placeholders such as `<EMAIL CHANNEL KEY>` in `workflow.json`. Replace them with keys from `knock channel list` before you push. Pass `--push` to push right away, which needs a login.

### Pull workflow

```bash
# Pull all workflows
knock workflow pull --all --force

# Pull specific workflow
knock workflow pull <workflow-key> --force
```

### Push workflow

```bash
# Push all workflows
knock workflow push --all

# Push specific workflow
knock workflow push <workflow-key>
```

### Validate workflow

Validate workflow structure without pushing. Knock's API does the check, so this needs a login:

```bash
knock workflow validate <workflow-key>
```

### Run workflow (trigger)

Trigger a workflow for testing:

```bash
knock workflow run <workflow-key> \
  --recipients='[{"id": "user-123"}]' \
  --data='{"order_id": "12345"}'
```

This runs the latest version pushed to Knock, committed or not. It sends real messages unless you pass `--sandbox-mode`.

| Flag | Description |
|------|-------------|
| `--recipients` | Required. Comma-separated user ids, or a JSON string of recipient objects |
| `--actor` | An actor id, or a JSON string of an actor object |
| `--tenant` | A tenant id |
| `--data` | A JSON string of the trigger data |
| `--sandbox-mode` | Generate messages without sending them to the provider |
| `--skip-delay` | Skip delay steps |
| `--step-id` | Run only this channel step. Takes the step's UUID, not its `ref` |
| `--cancellation-key` | A key you can use later to cancel this run |
| `--json` | Return the result as JSON |

`--step-id`, `--cancellation-key`, and `--json` need v1.6.5 or later.

### Activate or deactivate a workflow

```bash
knock workflow activate <workflow-key> --environment=<env> --force
knock workflow activate <workflow-key> --environment=<env> --status=false --force
```

This takes effect right away in that environment, without a commit or promotion.

### Other workflow commands

```bash
knock workflow get <workflow-key>       # Display a single workflow
knock workflow open <workflow-key>      # Open in dashboard
knock workflow generate-types --output-file=types.ts   # Types for trigger data: .ts, .py, .go, or .rb
```

### Archive, unarchive, or discard a workflow

```bash
knock workflow archive <workflow-key> --environment=<env> --force
knock workflow unarchive <workflow-key> --environment=<env>
knock workflow discard <workflow-key> --environment=<env> --force
```

An unarchived workflow comes back inactive. Run `knock workflow activate` in each environment to turn it on again. See "Archive, unarchive, and discard" before running any of these.

## Email layout commands

### List email layouts

```bash
knock layout list
```

### Pull email layout

```bash
# Pull all layouts
knock layout pull --all --force

# Pull specific layout
knock layout pull <layout-key> --force
```

### Push email layout

```bash
# Push all layouts
knock layout push --all

# Push specific layout
knock layout push <layout-key>
```

### Create, validate, and view email layouts

```bash
knock layout new --key=<layout-key> --name="Layout name" --force
knock layout validate <layout-key>
knock layout get <layout-key>
knock layout open <layout-key>       # Open in dashboard
```

## Guide commands

### List guides

```bash
knock guide list
```

### Create a new guide

```bash
knock guide new -k <guide-key> -n "Guide name" -m <message-type-key> --force
```

This needs a login, to look up the message type's fields.

### Pull guide

```bash
# Pull all guides
knock guide pull --all --force

# Pull specific guide
knock guide pull <guide-key> --force
```

### Push guide

```bash
# Push all guides
knock guide push --all

# Push specific guide
knock guide push <guide-key>
```

### Validate guide

```bash
knock guide validate <guide-key>
```

### Activate or deactivate guide

```bash
knock guide activate <guide-key> --environment <env> --status true --force
knock guide activate <guide-key> --environment <env> --status false --force

# Schedule it instead (UTC). --from and --until can't be combined with --status
knock guide activate <guide-key> --environment <env> \
  --from=2027-01-15T10:00:00Z --until=2027-01-31T18:00:00Z --force
```

### Guide groups (order and throttling)

```bash
knock guide list-groups --environment=<env>                # List guide groups
knock guide get-group default --environment=<env>          # Show the display interval, preview URL, and display sequence
knock guide push --all --groups-only --environment=<env>   # Push only groups.json, not the guides
```

`knock guide pull --all` and `knock guide push --all` also pull and push `groups.json` in the guides directory. `--groups-only` requires `--all` and cannot be combined with `--commit` or `--allow-empty`. For what a guide group holds, and how to sync it after promoting guides, see `rules/guides-and-message-types.md` → "Guide order and throttling".

### Archive, unarchive, or discard a guide

```bash
knock guide archive <guide-key> --environment=<env> --force
knock guide unarchive <guide-key> --environment=<env>
knock guide discard <guide-key> --environment=<env> --force
```

An unarchived guide comes back inactive in every environment. Run `knock guide activate` in each environment to turn it on again. See "Archive, unarchive, and discard".

### Other guide commands

```bash
knock guide get <guide-key>      # Display a single guide
knock guide open <guide-key>     # Open in dashboard
knock guide generate-types --output-file types.ts  # Generate types: .ts, .py, .go, or .rb
```

## Message type commands

### List message types

```bash
knock message-type list
```

Lists all message types with their keys. Use these keys when creating guides. Message type keys are project-specific—discover them before creating guides.

### Create a new message type

```bash
knock message-type new -k <message-type-key> -n "Message type name" --force
```

### Pull message type

```bash
# Pull all message types
knock message-type pull --all --force

# Pull specific message type
knock message-type pull <message-type-key> --force
```

### Push message type

```bash
# Push all message types
knock message-type push --all

# Push specific message type
knock message-type push <message-type-key>
```

Message type push and validate accept any available environment. When `--environment` is omitted, they target the account's default environment.

To copy message types to another account without changing their versions, commit them at the semver in the local file (v1.7.1 or later):

```bash
knock message-type push --all --commit -m "Sync message types" --preserve-semver
```

`--preserve-semver` requires `--commit`, which publishes the message types, so run it only when the user asks to publish. It fails if a pulled file has no committed semver.

### Validate message type

```bash
knock message-type validate <message-type-key>
```

### Other message type commands

```bash
knock message-type get <message-type-key>   # Display a single message type
knock message-type open <message-type-key>  # Open in dashboard
```

## Channel commands

### List channels

```bash
knock channel list
```

Lists all channels configured in the project with their keys. Channel keys are project-specific—they vary per project and must be discovered, not assumed. Use the keys from this output for `channel_key` in workflow steps.

## Commit commands

Knock uses commits to publish resource drafts. Run `knock environment list` before committing:

- **One environment:** environments are not enabled. Commands default to production, and a commit publishes the scoped draft live. Do not use branches or promotion.
- **Multiple environments:** environments are enabled. A commit publishes in its target environment, and promotion moves it to the next environment in the configured sequence. Branch commands operate in development.

Always scope a commit to the resource being changed. Leave drafts uncommitted unless the user asked to publish them.

### List commits

View commit history:

```bash
knock commit list
```

Use `--resource-type` and `--resource-id` to scope the list to a specific resource. When environments are enabled, use `--environment` to list commits in a specific environment:

```bash
# List commits for a specific workflow in the account's default environment
knock commit list --resource-type=workflow --resource-id=order-confirmation

# List commits for a specific workflow in a named environment
knock commit list --resource-type=workflow --resource-id=order-confirmation --environment=staging

# List only unpromoted commits in an environment
knock commit list --no-promoted --environment=staging
```

**`knock commit list` flags:**

| Flag | Description |
|------|-------------|
| `--environment` | Target environment (defaults to the account's default environment) |
| `--resource-type` | Filter by resource type: `workflow`, `email_layout`, `guide`, `message_type`, `partial`, `translation`, `audience`, `reusable_request` |
| `--resource-id` | Filter by resource key. Must be used with `--resource-type` |
| `--[no-]promoted` | Show only promoted or unpromoted changes |
| `--since`, `--until` | Only commits created at or after, or at or before, an RFC 3339 timestamp such as `2026-01-31T09:00:00Z` |
| `--promoted-from-environment` | Only commits promoted from this environment or branch |
| `--promote-group-id` | Only commits created by one promotion. `knock commit promote` prints the id. Pass `--environment` with the environment the commits were promoted to |
| `--limit`, `--after`, `--before` | Page size and cursors |

The date and promotion filters need v1.5.2 or later. `knock commit get <commit-id>` shows a single commit.

### Create commit

Commit staged changes:

```bash
# Commit only changes for a specific resource
knock commit -m "Updated order confirmation" \
  --resource-type=workflow --resource-id=order-confirmation --force
```

Use `--resource-type` and `--resource-id` together to commit only the resource you've been working on, leaving any other uncommitted changes untouched. On a production-only account, this publishes that resource live.

**`knock commit` flags:**

| Flag | Description |
|------|-------------|
| `-m, --commit-message` | The commit message |
| `--resource-type` | Commit only changes for this resource type |
| `--resource-id` | Commit only changes for this resource key. Must be used with `--resource-type` |
| `--force` | Skip confirmation prompt |

### Promote commit

Promotion is available only when `knock environment list` shows multiple environments. Do not run promotion commands on a production-only account.

> **Warning:** `knock commit promote --to=<env>` promotes **all** unpromoted commits across all resources from the preceding environment. If you are working on a single resource and other resources have commits that aren't ready to promote, use `--only` instead (see below).

Promote all changes to a named environment:

```bash
# Promotes ALL unpromoted commits from the preceding environment — use with caution
knock commit promote --to=production --force
```

Promote a single commit to the next environment in sequence:

```bash
# Promotes only this one commit to the next environment in the account's sequence
knock commit promote --only=<commit-id> --force
```

**Important notes on `--only`:**
- `--to` and `--only` cannot be used together
- `--only` always promotes to the **next** environment in the account's sequence. You cannot specify a named destination environment with `--only`
- When a commit is promoted, it receives a **new ID** in the higher environment. The promote response includes this new commit ID, which you can pass directly to a subsequent `--only` call to continue promoting up the chain (e.g., from an intermediate environment to production)
- Alternatively, use `knock commit list --resource-type=<type> --resource-id=<key> --environment=<env>` to look up the current commit ID for a resource in any environment at any time

### Revert commit

Undo a commit by committing the resource's version from before it:

```bash
# Find the commit ID
knock commit list --resource-type=workflow --resource-id=<workflow-key> --environment=<env>

# Revert it
knock commit revert <commit-id> --environment=<env> --force
```

- `--environment` is required. It names the environment the commit is in.
- The revert is a new commit, so with environments enabled it can be promoted like any other commit.
- Any uncommitted changes to that resource are discarded.
- Most resources can only be reverted in the development environment or a branch.
- `--json` without `--force` fails with `Pass --force to revert a commit when using --json.`

## Branch commands

Branches come off the development environment, so use them only when environments are enabled.

```bash
knock branch list
knock branch create <slug>
knock branch switch <slug> --create --force      # Create it if needed, and make it the current branch
knock branch rebase <slug> --force               # Bring in changes from development
knock branch merge <slug> --no-delete --force    # Merge into development, and keep the branch
knock branch exit                                # Stop using the current branch
knock branch delete <slug> --force
```

- `switch` writes the slug to a `.knockbranch` file and adds that file to `.gitignore`. Later commands that accept `--branch` use it automatically until you run `knock branch exit`, so check for it when changes land somewhere unexpected. Branches belong to development, so run `knock branch exit` before you work in another environment. Goals, sources, and warehouse syncs ignore the current branch.
- `merge` deletes the branch afterwards unless you pass `--no-delete`, and `--force` skips that confirmation too.
- `exit` changes only the local file. It doesn't need a login (v1.8.3 or later).

## Translation commands

### Pull translations

```bash
# Pull all translations
knock translation pull --all --force

# Pull specific locale
knock translation pull <locale> --force
```

### Push translations

```bash
# Push all translations
knock translation push --all

# Push specific locale
knock translation push <locale>
```

### List, view, and validate translations

```bash
knock translation list
knock translation get <locale>
knock translation validate <locale>
```

Namespaced translations are addressed as `<namespace>.<locale>`, such as `admin.en`. `pull` and `get` return JSON unless you pass `--format=po`.

## Audience commands

### List audiences

```bash
knock audience list
```

### Create a new audience

```bash
knock audience new -k <audience-key> -n "Audience name" -t static --force
```

| Flag | Description |
|------|-------------|
| `-k`, `--key` | The audience key (directory name) |
| `-n`, `--name` | Display name |
| `-t`, `--type` | `static` or `dynamic` |
| `-d`, `--description` | Optional description |
| `-p`, `--push` | Push to Knock after creation |
| `--force` | Skip the directory confirmation prompt |

### Pull audiences

```bash
# Pull all audiences
knock audience pull --all --force

# Pull a specific audience
knock audience pull <audience-key> --force
```

### Push audiences

```bash
# Push all audiences
knock audience push --all

# Push a specific audience
knock audience push <audience-key>
```

### Validate audiences

```bash
knock audience validate <audience-key>
knock audience validate --all
```

### Other audience commands

```bash
knock audience get <audience-key>    # Display a single audience
knock audience open <audience-key>   # Open in dashboard
```

### Archive an audience

```bash
knock audience archive <audience-key> --environment=<env>
```

> **Warning:** Archiving affects **all** environments and deletes the audience's members. `--environment` is required on this command, and `--force` skips the confirmation prompt.

### Restore an archived audience

The CLI has no `knock audience unarchive` command. Use the Management API endpoint, `PUT /v1/audiences/:audience_key/unarchive`, through `knock mapi`:

```bash
knock mapi /audiences/<audience-key>/unarchive -X PUT --environment=<env>
```

- This restores the most recent archive of that key, in every environment it was archived from.
- A static audience comes back with no members, so add them again.
- Broadcasts that targeted the audience before the archive don't target it again.
- It returns a 404 when the key isn't archived, and a 422 with the code `key_in_use` when a live audience uses the key. Audiences aren't branched, so passing a branch also returns a 422: run `knock branch exit` first.

### Discard audience changes

```bash
knock audience discard <audience-key> --environment=<env> --force
```

Returns the audience to its last committed version in that environment. Audiences aren't branched, so this refuses a branch: run `knock branch exit` first. See "Archive, unarchive, and discard".

## Archive, unarchive, and discard

These commands exist for workflows, guides, partials, and reusable requests (`knock workflow archive`, `knock guide unarchive`, `knock partial discard`, `knock reusable-request archive`, and so on). Audiences have `archive` and `discard` only, but the Management API can restore an archived audience. Each one takes `--environment`, which is required.

**Archive** removes the resource from **every** environment, not only the one you pass, and frees its key for a new resource.

- Workflow, guide, partial, and reusable-request archive refuse a branch. Run `knock branch exit` first.
- For those four, if a local copy exists in the knock directory (or in `--workflows-dir`, `--guides-dir`, `--partials-dir`, or `--reusable-requests-dir`), archive deletes that directory so a later push does not create the resource again. Unpushed changes in it are lost, even with `--force`.
- `knock audience archive` does neither: it does not delete a local copy, so remove the local directory yourself so a later push does not try to create the audience again.
- Workflows, guides, partials, and reusable requests can be restored with `unarchive`. To restore an audience, use the Management API. See "Restore an archived audience".
- Goals and broadcasts also have `archive`, but it affects a single environment. A goal can't be restored. See `rules/goals.md` and `rules/broadcasts.md`.

**Unarchive** restores an archived resource by its original key, in every environment. It does not prompt, and it also refuses a branch. When a key was archived more than once, the most recent archive is restored.

**Discard** drops the uncommitted changes to a resource in one environment or branch and returns it to its last committed version. It cannot be undone, and Knock refuses it for a resource that has never been committed. `knock audience discard` refuses a branch.

Archive and discard prompt for confirmation, so pass `--force`. See "Interactive prompts and the `--force` flag" for how each one behaves without a terminal.

```bash
# Drop uncommitted edits to a workflow in development, then pull the committed version
knock workflow discard <workflow-key> --environment=development --force
knock workflow pull <workflow-key> --environment=development --force
```

## Tag and preference category commands

Tags and preference categories are account-wide. They have no environment, branch, or commit, and a push takes effect in every environment immediately. Each command group has `list`, `get`, `pull`, and `push`.

`knock pull` writes them to the `config/` directory in the knock directory, and `knock push` sends them before every other resource:

- `config/tags.json`: an object keyed by tag name, with `description` and `color`
- `config/preference_categories.json`: an array of category names. Archived preference categories are left out

```bash
knock tag list
knock tag get <tag-name>
knock tag pull --all --force                 # Overwrites config/tags.json
knock tag push --all                         # Push every tag in tags.json
knock tag push <tag-name>                    # Push one tag

knock preference-category list
knock preference-category get <category-name>
knock preference-category pull --all --force # Overwrites config/preference_categories.json
knock preference-category push --all
knock preference-category push <category-name>
```

- `pull` always prompts, so pass `--force`. `push` never prompts.
- `push` creates entries that don't exist yet and leaves entries that are missing from the file as they are. It does not delete anything.
- `knock tag push` sends both `description` and `color`. A field left out of `tags.json` is set to null, so keep both fields when editing.
- Use `--config-dir` to read or write a different directory.

## Source commands

Sources send events into Knock from tools such as Segment, Stripe, or your own app. The CLI can only read them:

```bash
knock source list --environment=<env>
knock source get <source-key> --environment=<env>
```

For a source's recent events and logs, use `knock mapi /sources/<source-key>/events` and `knock mapi /sources/<source-key>/logs`.

## Schema commands

Item schemas describe the properties of users, tenants, and objects. `knock schema` has only `pull` and `push`—there is no `get`, `list`, `new`, `open`, or `validate`.

### Pull schemas

```bash
# Pull all schemas
knock schema pull --all --force

# Pull a single item schema; item type is user, tenant, or object
knock schema pull user

# Object schemas are addressed by collection
knock schema pull object --collection=<collection-key>
```

### Push schemas

```bash
# Push all schemas
knock schema push --all

# Push a single item schema
knock schema push tenant
knock schema push object --collection=<collection-key>
```

| Flag | Description |
|------|-------------|
| `--all` | Operate on every schema in the schemas directory. Cannot be combined with an item type argument or `--collection` |
| `--collection` | Object collection key; valid only with the `object` item type |
| `--schemas-dir` | Override the schemas directory |
| `--force` | Skip the confirmation prompt (`pull` only; `push` has no `--force`) |

Schemas are not covered by the top-level `knock pull` and `knock push`. Use `knock schema pull` and `knock schema push` for them.

## Variable commands

Variables are account-wide values referenced in templates as `vars.<key>`. Each variable has a default value and optional per-environment overrides. They are not scoped to a branch, and they are not included in `knock pull` or `knock push`. Variables are saved when you push or set them, and there is no commit step.

Local variables live in a single `variables.json` file, in the knock directory when `knock.json` is present and otherwise in the current directory. Each property name is a variable key. Keys must start with a letter or underscore and contain only letters, numbers, and underscores.

```json
{
  "base_url": {
    "type": "public",
    "value": "https://example.com",
    "environment_values": { "development": "https://dev.example.com" }
  },
  "api_token": {
    "type": "secret",
    "value_set": true
  }
}
```

**Secret variables.** Knock never returns secret values. Pulled and listed secrets show only whether a value is set (`value_set`, `environment_values_set`). Do not put a secret value in `variables.json` or pass it on the command line. Set secret values with `--value-stdin` or `--value-file`, and secret environment overrides with `--environment-value-file`.

### List and get variables

```bash
knock variable list
knock variable list --environment=production   # Value that applies in one environment
knock variable list --type=secret
knock variable get <key>                        # Default value and every override
```

`--environment` on `list` filters the output. `get` does not accept `--environment`.

### Create a new variable entry

Adds an entry to the local `variables.json`. Does not push unless `--push` is passed. Pushing creates the variable only when the entry has a string `value`.

```bash
knock variable new --key=base_url --type=public --value=https://example.com --force
```

To create a secret variable, use `knock variable set <key> --type=secret --value-stdin` (see below). `knock variable new --type=secret` only writes a placeholder entry, which cannot be pushed until the variable exists in Knock.

| Flag | Description |
|------|-------------|
| `--key` | The variable key (required) |
| `--type` | `public` or `secret` (required) |
| `--value` | Default value. Public variables only |
| `--description` | Optional description |
| `--knock-dir` | Directory used to locate `variables.json` |
| `--push` | Push the entry after writing it |
| `--force` | Skip the prompt when creating the file |

### Set a variable

Creates or updates a variable in Knock directly. `--type` is required when creating a variable and must match the existing type otherwise. Pass only one of `--value`, `--value-file`, `--value-stdin`, or `--unset-value`.

```bash
# Public variable with a development override
knock variable set base_url --type=public --value=https://example.com \
  --environment-value=development=https://dev.example.com

# Secret variable (never pass the value as an argument)
printf '%s' "$API_TOKEN" | knock variable set api_token --type=secret --value-stdin

# Clear an override or the description
knock variable set base_url --unset-environment=development
knock variable set base_url --unset-description
```

| Flag | Description |
|------|-------------|
| `--value-file` | Read the default value from a file (bytes are not trimmed) |
| `--value-stdin` | Read the default value from stdin (bytes are not trimmed) |
| `--unset-value` | Clear the default value |
| `--unset-description` | Clear the description |
| `--environment-value` | `<slug>=<value>` override. Repeatable. Public variables only |
| `--environment-value-file` | `<slug>=<path>` override read from a file. Repeatable |
| `--unset-environment` | Clear the override for an environment slug. Repeatable |

### Pull and push variables

```bash
# Pull every variable, replacing variables.json
knock variable pull --force

# Update one entry
knock variable pull <key> --force

# Push every entry, or one entry
knock variable push --force
knock variable push <key> --force
```

- `pull` always fetches the full catalog and does not accept `--environment`. Without a key, entries missing from Knock are removed from the local file.
- `push` does not delete remote variables that are missing from the file. A new variable needs a string `value`, and a variable's type cannot change after creation. A `null` or omitted value is skipped, and an empty string clears it.
- Both accept `--knock-dir` to locate `variables.json`.

### Delete a variable

```bash
# Delete the variable and every override (cannot be undone)
knock variable delete <key> --force

# Clear one environment's override only
knock variable delete <key> --environment=development --force
```

## Asset commands

Assets are account-wide image files hosted by Knock. Asset commands take no environment or branch, and there are only `upload` and `archive` commands.

### Upload an asset

```bash
knock asset upload ./logo.png
knock asset upload ./logo.png --filename="Company logo"
cat ./logo.png | knock asset upload - --filename=logo.png
```

| Flag | Description |
|------|-------------|
| `--filename` | Display name. Defaults to the file name. Required when reading stdin (`-`) |
| `--mime-type` | `image/jpeg`, `image/png`, or `image/gif`. Use it when the type cannot be detected or the extension and file contents disagree |

Files must be JPEG, PNG, or GIF, between 1 byte and 5,000,000 bytes. Pass `--json` to get the asset's `id` and hosted `url` as JSON, then use the URL in templates.

### Archive an asset

```bash
knock asset archive <asset-id> --force
```

> **Warning:** Archiving applies to the whole account. The asset id must be a UUID, which `knock asset upload` prints. `--force` is required with `--json`.

## Management API requests

`knock mapi` (v1.6.5 or later) sends a request to any Knock Management API endpoint, using the CLI's own login, environment, and branch. Use a dedicated command when there is one, and `knock mapi` when there isn't.

```bash
# Find an endpoint, then read its params and body without calling it
knock mapi list --search preview
knock mapi /templates/preview -X POST --describe

# Read
knock mapi /tags
knock mapi /sources/<source-key>/events --environment=<env> --paginate

# Write: preview the request, then send it
knock mapi /templates/preview -X POST --environment=<env> --input body.json --dry-run
knock mapi /templates/preview -X POST --environment=<env> --input body.json
```

| Flag | Description |
|------|-------------|
| `-X` | HTTP method. Defaults to `GET`, or `POST` when there is a body |
| `-F key=value` | Typed body field: parses booleans, null, and integers, and reads `@file`. Nest with `name[key]`, and append with `name[]` |
| `-f key=value` | Body field that is always a string |
| `--input` | Read the JSON body from a file, or `-` for stdin |
| `-p key=value` | Query param |
| `--paginate` | Fetch every page of a list endpoint (`GET` only, 50 pages unless you set `--max-pages`) |
| `--describe` | Show the endpoint's params, body, and scope. Sends nothing |
| `--dry-run`, `--curl` | Print the request, or a curl command for it. Sends nothing |
| `--json` | Print only the response body, as compact JSON |
| `--force` | Skip the confirmation for deletes, archives, and one-way actions |

- Paths are relative to `/v1`. The command exits 1 for any response that isn't 2xx.
- Deletes, archives, and one-way actions (commit, promote, revert, send, run, cancel, discard, reset), and writes with `commit=true`, ask for confirmation, and fail without a terminal unless you pass `--force`. Get the user's approval before you force one that publishes, sends, or deletes. Other writes don't ask, so check them with `--dry-run` first.

## Knock agent

`knock agent` (v1.6.0 or later) runs a prompt with the Knock agent, which can read and change resources in the account:

```bash
knock agent "Add an email step to the welcome workflow" --environment=<env> --response-only
knock agent --session <session-id> "Now shorten the subject line"
cat prompt.txt | knock agent -
```

- Always pass a prompt. Without one, the command starts an interactive chat, and fails without a terminal.
- `--session` continues an earlier session in the same environment or branch, unless you pass another.
- `--response-only` prints only the final response, and `--json` returns the result as JSON.
- The command waits up to 30 minutes (`--timeout`, in seconds). The agent keeps running after a timeout, so check the session before you send the same prompt again.
- The agent changes resources in Knock, not local files. Pull afterwards to update your local copy.
- It does not accept the token of a temporary account. See `rules/cli-installation-authentication.md`.

## Feedback

`knock feedback` (v1.6.4 or later) sends a bug, point of friction, or feature request to the Knock team:

```bash
knock feedback "The validation error didn't name the missing variable" \
  --field type=bug --field tool="knock workflow push"
```

Ask the user before you send feedback for them. Never include secrets, personal information, or customer data.

## Initialization and configuration

### Initialize project

Create a new knock.json configuration:

```bash
knock init --knock-dir=./knock
```

This creates the configuration file and the resources directory. Without `--knock-dir`, the command prompts for the directory. The flag needs v1.8.3 or later. The command doesn't need a login.

### Whoami

Check current authentication:

```bash
knock whoami
```

With a `knock login` session, this shows the account name and the user. With a service token, including the one from `knock signup`, it shows the account name and the token's name, and no user email.

## Temporary account commands

For a user with no Knock account. Knock deletes a temporary account after 24 hours unless a person claims it. See `rules/cli-installation-authentication.md` for the full flow and limits.

### Sign up

Create a temporary account and save its service token to your Knock config:

```bash
knock signup --force
```

| Option | Description |
|--------|-------------|
| `--force` | Skip the confirmation prompt. Required with `--json`, or without a terminal |
| `--json` | Return `token`, `token_saved`, `status`, `expires_at`, and `next_step`. The output includes the service token, so avoid it where output is logged |

### Check status

```bash
knock headless status
```

Returns one of these statuses, and when the account expires. It accepts one request per second.

| Status | Meaning |
|--------|---------|
| `provisioning` | The account is still being set up. Check again in five seconds |
| `unclaimed` | The account is ready to use, and waiting for a person to claim it |
| `claimed` | A person owns the account. The service token keeps working |
| `expired` | The claim window closed, or setup did not finish. Create a new account |

### Claim

Get a link and a one-time code that a person uses to become the account's owner:

```bash
knock headless claim --email <email>
```

| Option | Description |
|--------|-------------|
| `--email` | Email of the person who will own the account. They must sign in or sign up with it |
| `--json` | Return `claim_url`, `user_code`, and `expires_at` |

The link and code last 10 minutes. Running the command again replaces them.

## Common workflows

### Initial setup

```bash
# 1. Authenticate (or run `knock signup --force` when the user has no Knock account)
export KNOCK_SERVICE_TOKEN=<your-token>

# 2. Initialize project
knock init --knock-dir=./knock

# 3. Pull existing resources (--force skips confirmation prompts)
knock pull --force
```

### Create a workflow before authenticating

From v1.8.3, you can write local files first and authenticate later:

```bash
# 1. No login needed
knock init --knock-dir=./knock
knock workflow new --key=<workflow-key> --name="Workflow name" --steps=email --force

# 2. Authenticate (see rules/cli-installation-authentication.md), then find the real channel keys
knock channel list

# 3. Replace each placeholder in workflow.json, such as <EMAIL CHANNEL KEY>, then validate and push
knock workflow validate <workflow-key>
knock workflow push <workflow-key>
```

### Discover before creating

Before creating workflows that use channels or layouts, discover the project's configuration:

```bash
# List available channel keys (use these for channel_key in workflow steps)
knock channel list

# List available email layout keys (use these for layout_key in template settings)
knock layout list
```

Before creating guides, discover available message types:

```bash
# List available message type keys (use these when creating guides)
knock message-type list

# List existing guides
knock guide list
```

Use the exact keys from this output—don't assume keys from schema examples or other projects.

### Make changes on a production-only account

Push the resource as a draft. A scoped commit publishes it live, so run the commit only after the user asks to publish:

```bash
# 1. Push your changes
knock workflow push <workflow-key>

# 2. When publication is approved, commit only this resource
knock commit -m "Updated workflow" --resource-type=workflow --resource-id=<workflow-key> --force
```

Do not use branch or promotion commands.

### Make changes with environments enabled

When working on a single resource, commit in the chosen source environment and promote only that commit:

```bash
# 1. Push and commit only the resource in the chosen source environment
knock workflow push <workflow-key> --environment=<source-env>
knock commit -m "Updated workflow" --resource-type=workflow \
  --resource-id=<workflow-key> --environment=<source-env> --force

# 2. Get the commit ID
knock commit list --resource-type=workflow --resource-id=<workflow-key> \
  --environment=<source-env>

# 3. Promote only this commit to the next environment
knock commit promote --only=<commit-id> --force

# 4. To promote further, use the new commit ID returned in step 3,
#    or look it up in the higher environment:
knock commit list --resource-type=workflow --resource-id=<workflow-key> --environment=<next-env>
knock commit promote --only=<new-commit-id> --force
```

Use `knock commit promote --to=<env>` only when the user explicitly intends to promote every pending commit across every resource.

### Sync before editing

```bash
# Always pull latest before making changes (--force skips any new directory prompts)
knock pull --force

# Make edits...

# Push the resource as a draft (push does not prompt)
knock workflow push <workflow-key>

# Commit only after publication is approved
knock commit -m "Updated workflow" \
  --resource-type=workflow --resource-id=<workflow-key> --force
```

## Error handling

### Common errors

**"Resource not found"**
- The specified key doesn't match any resource
- Verify the key matches the directory name exactly

**"Validation failed"**
- The resource has structural errors
- Check the error message for specific field issues
- Run `knock <resource> validate <key>` to see the specific structural errors
- If the error mentions `channel_key` does not exist (e.g., `'knock-in-app' does not exist`), run `knock channel list` to find valid channel keys for this project

**"Uncommitted changes exist"**
- There are pending changes that haven't been committed
- Either commit first or use `--force` if available

**"Environment not found"**
- The specified environment doesn't exist
- Check available environments in the Knock dashboard

### Debugging

Validate a local resource to surface structural errors before pushing. This needs a login:

```bash
knock workflow validate <key>
```

Pass `--json` for machine-readable output on the commands that support it — all `get` and `list` commands (including `knock guide list-groups` / `get-group`), `knock whoami`, `knock signup`, `knock headless status` / `claim`, `knock branch list` / `create` / `rebase`, `knock variable set` / `delete`, `knock asset upload` / `archive`, `knock commit revert`, `knock workflow run`, `knock agent`, `knock feedback`, `knock mapi`, `knock broadcast run` / `send` / `cancel`, `knock warehouse-sync run` / `runs`, the workflow, guide, partial, reusable-request, and broadcast `archive` / `unarchive` / `discard` commands, and `knock audience discard`. For other commands, check `--help`. This makes error details easier to inspect:

```bash
knock workflow get <key> --json
```
