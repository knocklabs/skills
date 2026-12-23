---
title: Goals
description: How to create, push, clone, attach, and archive goals with the Knock CLI
tags:
  - knock
  - cli
  - goals
category: knock-cli
last_updated: 2026-12-23
---

# Goals

A [goal](https://docs.knock.app/concepts/goals) is an outcome you want to measure, such as a user entering a paid-customers audience. Knock records a completion when a recipient meets the goal's condition, and can credit it to a workflow, broadcast, or guide that has the goal attached.

> **Warning:** Goals have no draft or commit step. `knock goal push` publishes the goal in the target environment right away, and so does `knock push` when the knock directory has a `goals/` folder. Get the user's approval before you push a goal to production.

Goals belong to one environment. They can't be promoted, and they don't exist on branches: `knock push --branch` still pushes goals straight to the environment.

## Create and push a goal

```bash
knock goal new <goal-key>          # Writes goals/<goal-key>/goal.json. No login needed (v1.8.3 or later)
knock goal validate <goal-key> --environment=<env>
knock goal push <goal-key> --environment=<env>     # Live right away
```

`new` never prompts and has no `--force`. It fails if the goal's directory already exists. The scaffold has empty `event_key` and `integration_source_key` values, so fill them in before you push.

A goal's condition uses one of two event types.

**An event from a connected source:**

```json
{
  "name": "Order completed",
  "condition": {
    "event": {
      "event_type": "integration_source",
      "integration_source_key": "<source-key>",
      "event_key": "order.completed",
      "recipient_path": "body.userId"
    }
  }
}
```

- Run `knock source list` to find the source key, and `knock mapi /sources/<source-key>/events` to see the events Knock has received.
- `recipient_path` is where the Knock user ID is in the event. It usually starts with `body`. Legacy Segment, RudderStack, and HTTP sources use `userId`.

**A user entering or leaving a dynamic audience:**

```json
{
  "name": "Customer activated",
  "condition": {
    "event": {
      "event_type": "audience",
      "audience_key": "<audience-key>",
      "event_key": "enter"
    }
  }
}
```

`event_key` is `enter` or `exit`. Static audiences are not supported.

## Attach a goal

A goal credits completions only to resources it is attached to, and there is no CLI command for attaching one. Use the resource's **Overview** tab in the dashboard, or the Management API through `knock mapi`. Run `knock mapi list --search attachment` to find the endpoints.

- An attachment goes live right away, without a commit, and belongs to one environment.
- Each workflow, broadcast, or guide can have one goal.

## Copy a goal to another environment

```bash
knock goal clone <goal-key> <new-goal-key> --environment=<env> --dest-environment=<other-env> --force
```

The clone goes live right away. It does not copy the goal's attachments. `--name` sets the new goal's name, which otherwise defaults to the new key.

## Other goal commands

```bash
knock goal list --environment=<env>
knock goal get <goal-key> --environment=<env>
knock goal pull <goal-key> --environment=<env> --force
knock goal open <goal-key> --environment=<env>              # Open in the dashboard
knock goal archive <goal-key> --environment=<env> --force   # Permanent
```

`archive` affects only that environment and can't be undone. Knock refuses it while the goal is attached to a resource. Without `--environment`, it archives the goal in the account's default environment, so always pass it. Archive doesn't delete the local copy, so remove that yourself, or a later push creates the goal again.
