---
title: Reusable requests
description: How to create, push, and commit reusable HTTP requests with the Knock CLI
tags:
  - knock
  - cli
  - reusable-requests
  - http-fetch
category: knock-cli
last_updated: 2026-12-29
---

# Reusable requests

A [reusable request](https://docs.knock.app/designing-workflows/fetch-function#creating-a-reusable-request) is an HTTP request that several workflows can share. It is versioned like a workflow: push it, commit it, and promote it when environments are enabled. `knock pull` and `knock push` include reusable requests.

A change takes effect in every workflow that uses the request once you commit it, so check which workflows use it before you publish.

## Create and push a reusable request

```bash
knock reusable-request new --key=<request-key> --name="Fetch user" \
  --method=get --url=https://api.example.com/users --force
knock reusable-request validate <request-key> --environment=<env>
knock reusable-request push <request-key> --environment=<env>

# Publish it, when the user asks
knock commit -m "Add fetch user request" --resource-type=reusable_request \
  --resource-id=<request-key> --environment=<env> --force
```

`new` works without a login (v1.8.3 or later). Keys are 3 to 255 characters: lowercase letters, numbers, dashes, and underscores.

## The reusable_request.json file

```json
{
  "name": "Fetch user",
  "description": "Loads a user from the API.",
  "type": "http_fetch",
  "settings": {
    "method": "get",
    "url": "https://api.example.com/users/{{ recipient.id }}",
    "headers": [
      { "key": "Authorization", "value": "Bearer {{ vars.api_key }}" }
    ]
  }
}
```

- `type` is always `http_fetch`.
- `settings` takes `method` and `url`, and optionally `body`, `headers`, `query_params`, `response_path`, and `signing_key`.
- `settings.data_input_schema` is a JSON Schema for values each workflow supplies. Read them in the request as `{{ inputs.<name> }}`.
- Keep credentials in a secret variable (`vars.<key>`), not in this file.

## Use it in a workflow

Set `reusable_step_key` to the request's key on an `http_fetch` step in `workflow.json`, and send only `settings.method`. See "Linked fetch steps" in `rules/workflow-templates.md`. In the dashboard, use **Apply template** on the fetch step.

The request must be committed first. A linked step's request can't be edited in the workflow, so change the reusable request instead.

## Other reusable request commands

```bash
knock reusable-request list --environment=<env>
knock reusable-request get <request-key> --environment=<env>
knock reusable-request pull <request-key> --environment=<env> --force
```

For `archive`, `unarchive`, and `discard`, see "Archive, unarchive, and discard" in `rules/cli-commands-reference.md`. There is no `open` command.
