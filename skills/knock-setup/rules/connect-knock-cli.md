---
title: Connect the Knock CLI
description: Install and authenticate the Knock CLI for CLI-based coding agents, with an existing account or a temporary one
tags:
  - setup
  - cli
  - agent-registration
  - temporary-account
category: knock-setup
last_updated: 2026-12-23
---

# Connect the Knock CLI

**Never set up MCP on this path — not now, and not in any later step of this skill.** Do not run `claude mcp add` or `codex mcp add`, do not edit `mcp.json` or any MCP config, and do not tell the user to add a connector. Later rules mention Knock MCP tools because they are shared with the MCP path; on this path every one of those mentions means the Knock CLI equivalent, never "install MCP first."

Prerequisite: step 1 (Confirm Knock account) must already be asked and answered in this conversation, or skipped for a reason that step allows. If it hasn't been, stop and ask before continuing — do not install the CLI or start auth.

1. Install the Knock CLI ([docs](https://docs.knock.app/cli/overview)): run `npm install -g @knocklabs/cli@latest` (on macOS, `brew install knocklabs/tap/knock` also works). Skip the install if `knock --version` already succeeds. Keep `@latest`: without it, npm can install an older version that has no `knock signup` when the user's Node.js is below the CLI's minimum, which is Node.js 22. If `node --version` shows an older version, have the user upgrade Node.js, or use Homebrew on macOS.
2. Run: `npx skills add knocklabs/skills`. Skip this in ChatGPT and Codex, where the plugin provides the skills.
3. **Auth checkpoint (required — do not skip).** Authenticate one of two ways, then run `knock whoami` and wait for a successful response:
   - **The user has a Knock account** → run `knock login`. It opens a browser where the user signs in to their Knock account and authorizes the CLI. `knock whoami` then returns the account name and user id. If it fails, re-run `knock login` once, then stop and report the CLI error — do not continue.
   - **The user has no account** → follow **Users without an account** below. On a temporary account, `knock whoami` returns the account name and a service token name instead of a user id.
4. Only after step 3 succeeds: say setup is done (one short line) and continue to `discover-workflows`. Do not summarize or list installed tools/skills.

## Users without an account

Create a temporary account now, from the terminal, instead of sending the user to sign up. This applies in every tool where you can run shell commands. Do not ask for permission first: say in one line that you're creating a temporary account, that Knock deletes it after 24 hours, and that they can claim it before then to keep it. If they ask for their own account instead, use **Create an account in the browser**.

Never create a temporary account for someone who already has a Knock account. It would be a separate account, and claiming it does not merge the two.

### Create a temporary account

1. Fetch and read https://knock.app/auth.md. It is the source of truth for agent registration: if its limits, deadlines, or claim rules differ from this skill, follow auth.md. It describes the HTTP API. On this path, use the CLI commands below for the same steps, because they handle the proof of work and save the token.
   - If you cannot fetch it, continue with the steps below.
   - If it says Knock does not support agent registration, do not sign up. Use the browser flow below.
2. Run `knock whoami`. If it succeeds, the CLI is already authenticated: do not sign up. Name the account in one line and ask whether to use it. End as the last line, bolded: **Use this Knock account?**
   - If they say no, have them remove that credential first (`knock logout`, or unset `KNOCK_SERVICE_TOKEN`), because the CLI would keep using it. Run `knock headless status` before `knock logout`: if it reports `unclaimed`, this is a temporary account, and logging out deletes its only saved token. Offer to have them claim it first (`rules/claim-temporary-account.md`), and log out only if they agree to lose it.
   - `Authentication required` (`No token found` before CLI v1.8.2) means nothing is set, so continue to `knock signup --force` in the next step. Any other auth error can mean an old credential is still set, and then signup does not save the new token. Follow "A temporary account expired or stopped working" in the `knock-cli` skill's `rules/cli-installation-authentication.md` before you sign up.
3. Run `knock signup --force`. `--force` skips the confirmation prompt, which you can't answer. Do not add `--json`: it prints the service token. The command waits up to two minutes for the account to be ready. It saves the token to the user's Knock config, so later commands need no extra setup.
   - If the output says the token was **not saved**, a credential is already set. Do not repeat the token in chat or write it to a file in the project. Follow "Your service token was not saved" in the `knock-cli` skill's `rules/cli-installation-authentication.md`.
   - If the status is still `provisioning`, run `knock headless status` every few seconds until it is `unclaimed`.
   - If the `knock signup` command does not exist, update the CLI with `npm install -g @knocklabs/cli@latest` (or `brew upgrade knocklabs/tap/knock`) and try once more.
   - If signup is unavailable or rate limited, do not retry in a loop. Say so in one line and use the browser flow below.
4. Run `knock whoami` to pass the auth checkpoint. Do not run `knock login`.
5. Remember for the rest of this skill that this is a **temporary account**, and when it expires (`knock headless status` shows the time). Wrap-up hands it to the user through `rules/claim-temporary-account.md`.

While the account is unclaimed:

- The user cannot open it in the Knock dashboard. If a later step needs the dashboard (API keys, channel credentials, sources), offer the claim then instead of waiting for wrap-up.
- Knock's built-in email channel delivers to no one, because it sends only to account members.
- It is on the Free plan and can have lower monthly limits on workflow runs and messages.

### Create an account in the browser

Use this only if they ask for it, or if signup is unavailable. The `knock login` browser flow doubles as signup: they'll create their account, complete onboarding, and return here. If the redirect doesn't complete (e.g. they land on the dashboard instead), have them finish signup there, then re-run `knock login`.

## Later steps on this path

On this path, use Knock CLI commands wherever later rules reference Knock MCP tools — follow the `knock-cli` skill for pull, push, workflow, and template commands (e.g. `knock workflow run` for test sends). If a later step names an MCP tool with no matching CLI command, call the same Management API endpoint with `knock mapi` (CLI v1.6.5 or later): `execute_mapi_read` with `GET /v1/whoami` becomes `knock mapi /whoami`. Run `knock mapi list --search <text>` to find an endpoint. If there is no endpoint for it either, say so in one line and use the closest CLI command instead.

**Hard gate:** steps after Connect Knock tooling (discover, build, implement, wrap-up) are blocked until `knock whoami` has succeeded in this conversation.
