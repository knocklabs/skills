---
title: Broadcasts and warehouse syncs
description: How to create, test, and send broadcasts, and how to manage warehouse syncs, with the Knock CLI
tags:
  - knock
  - cli
  - broadcasts
  - warehouse
  - warehouse-syncs
category: knock-cli
last_updated: 2026-12-23
---

# Broadcasts and warehouse syncs

`knock pull` and `knock push` skip both of these resources, so use the commands below. Both work with local files in the knock directory, like workflows do.

## Broadcasts

A [broadcast](https://docs.knock.app/concepts/broadcasts) is a one-time message to an audience. The `knock broadcast` commands need v1.6.3 or later, and `cancel` needs v1.6.5.

> **Warning:** `knock broadcast send` messages the broadcast's whole target audience. Without `--send-at` it sends immediately, and a sent broadcast can't be cancelled. Never run it, with or without `--force`, until the user has approved this broadcast, environment, and time.

### Create and push a broadcast

```bash
knock broadcast new --key=<broadcast-key> --name="Broadcast name" --steps=email --force
knock broadcast validate <broadcast-key> --environment=<env>
knock broadcast push <broadcast-key> --environment=<env>
```

- A broadcast needs at least one channel step. `--steps` takes `email`, `in_app_feed`, `sms`, `push`, and `chat`, separated by commas.
- Broadcasts support only channel, branch, and delay steps. Templates work the same way as in workflows. See `rules/workflow-templates.md`.
- Set the audience with `target_audience_key` in `broadcast.json`. Run `knock audience list` to find the key.
- Without a login (v1.8.3 or later), `new` writes placeholder channel keys such as `<EMAIL CHANNEL KEY>`. Replace them before you push.
- A broadcast lives in one environment. It isn't committed or promoted.

### Test a broadcast

`run` sends the current version to one user, without publishing the broadcast or messaging its audience:

```bash
# Generate the messages without sending them
knock broadcast run <broadcast-key> --recipient=<user-id> --environment=<env> --sandbox-mode

# Send a real test to one user
knock broadcast run <broadcast-key> --recipient=<user-id> --environment=<env>
```

`--tenant` sets a tenant, and `--skip-delay` skips delay steps. The flag is `--recipient`, not `--recipients` as on `knock workflow run`.

### Send, schedule, or cancel a broadcast

`--environment` is required on each of these. Run them only after the user approves:

```bash
# Schedule for a specific time (ISO 8601)
knock broadcast send <broadcast-key> --environment=<env> --send-at=2027-01-15T15:00:00Z --force

# Cancel a scheduled broadcast, which returns it to draft
knock broadcast cancel <broadcast-key> --environment=<env> --force

# Send to the whole audience now
knock broadcast send <broadcast-key> --environment=<env> --force
```

Prefer `--send-at` when the user is open to it, because a scheduled broadcast can still be cancelled.

### Other broadcast commands

```bash
knock broadcast list --environment=<env>
knock broadcast get <broadcast-key> --environment=<env>     # Includes its status: draft, scheduled, or sent
knock broadcast pull <broadcast-key> --environment=<env> --force
knock broadcast open <broadcast-key> --environment=<env>    # Open in the dashboard
knock broadcast archive <broadcast-key> --environment=<env> --force
knock broadcast unarchive <broadcast-key> --environment=<env>
```

`archive` affects only the environment you pass. It also deletes the local copy, including changes you haven't pushed.

## Warehouse syncs

A warehouse sync reads rows from a connected data warehouse and writes them to Knock as users, tenants, objects, audience members, or subscriptions. The commands need v1.6.1 or later.

The CLI can't connect a warehouse. `knock warehouse` has only `list` and `get`, so have the user connect one in the dashboard first.

```bash
knock warehouse list                                              # Connected warehouses and their status
knock warehouse-sync list --environment=<env>
knock warehouse-sync get <sync-key> --environment=<env>
knock warehouse-sync pull <sync-key> --environment=<env> --force
knock warehouse-sync validate <sync-key> --environment=<env>
knock warehouse-sync push <sync-key> --environment=<env>          # Saves a draft
knock warehouse-sync run <sync-key> --environment=<env>           # Run the published version now
knock warehouse-sync runs <sync-key> --environment=<env>          # Recent runs, with row counts and errors
knock warehouse-sync open <sync-key> --environment=<env>          # Open in the dashboard
```

- `push` saves a draft. To publish, add `--commit -m "message"`, only when the user asks. `knock commit` has no resource type for warehouse syncs.
- `run` uses the published version, not your draft, and writes real data to the environment.
- `push` doesn't change a sync's schedule or turn it on or off. Those settings are under `__readonly` in `warehouse_sync.json`. Change them in the dashboard.
- There is no `new` command. Pull an existing sync to use as a starting point, or create one in the dashboard.
- These commands have no `--branch` flag.
