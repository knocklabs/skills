---
title: Broadcasts
description: How to create, test, send, schedule, and cancel broadcasts with the Knock CLI
tags:
  - knock
  - cli
  - broadcasts
category: knock-cli
last_updated: 2026-12-23
---

# Broadcasts

A [broadcast](https://docs.knock.app/concepts/broadcasts) is a one-time message to an audience. The `knock broadcast` commands need v1.6.3 or later, and `cancel` needs v1.6.5.

`knock pull` and `knock push` skip broadcasts, so use these commands instead. Local files live in `broadcasts/` in the knock directory.

> **Warning:** `knock broadcast send` messages the broadcast's whole target audience. Without `--send-at` it sends immediately, and a sent broadcast can't be cancelled. Never run it, with or without `--force`, until the user has approved this broadcast, environment, and time.

## Create and push a broadcast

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

## Test a broadcast

`run` sends the current version to one user, without publishing the broadcast or messaging its audience:

```bash
# Generate the messages without sending them
knock broadcast run <broadcast-key> --recipient=<user-id> --environment=<env> --sandbox-mode

# Send a real test to one user
knock broadcast run <broadcast-key> --recipient=<user-id> --environment=<env>
```

`--tenant` sets a tenant, and `--skip-delay` skips delay steps. The flag is `--recipient`, not `--recipients` as on `knock workflow run`.

## Send, schedule, or cancel a broadcast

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

## Other broadcast commands

```bash
knock broadcast list --environment=<env>
knock broadcast get <broadcast-key> --environment=<env>     # Includes its status: draft, scheduled, or sent
knock broadcast pull <broadcast-key> --environment=<env> --force
knock broadcast open <broadcast-key> --environment=<env>    # Open in the dashboard
knock broadcast archive <broadcast-key> --environment=<env> --force
knock broadcast unarchive <broadcast-key> --environment=<env>
```

`archive` affects only the environment you pass. It also deletes the local copy, including changes you haven't pushed.
