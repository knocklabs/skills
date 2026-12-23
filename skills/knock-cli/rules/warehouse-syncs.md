---
title: Warehouse syncs
description: How to manage and run warehouse syncs with the Knock CLI
tags:
  - knock
  - cli
  - warehouse
  - warehouse-syncs
category: knock-cli
last_updated: 2026-12-23
---

# Warehouse syncs

A warehouse sync reads rows from a connected data warehouse and writes them to Knock as users, tenants, objects, audience members, or subscriptions. The commands need v1.6.1 or later.

`knock pull` and `knock push` skip warehouse syncs, so use these commands instead. Local files live in `warehouse-syncs/` in the knock directory.

## Connect a warehouse first

The CLI can't connect a warehouse. `knock warehouse` has only `list` and `get`, so have the user connect one in the dashboard first.

## Warehouse sync commands

```bash
knock warehouse list                                              # Connected warehouses and their status
knock warehouse get <warehouse-key>                               # Includes any connection error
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
