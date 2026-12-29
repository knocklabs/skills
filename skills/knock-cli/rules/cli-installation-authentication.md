---
title: CLI installation and authentication
description: How to install the Knock CLI and authenticate using service tokens, dashboard accounts, or temporary accounts
tags:
  - knock
  - cli
  - installation
  - authentication
  - service-token
  - agent-registration
  - temporary-account
  - setup
category: knock-cli
last_updated: 2026-12-29
---

# CLI installation and authentication

## Installation

### Prerequisites

The Knock CLI requires Node.js 22 or later (v1.5.1 to v1.8.2 require Node.js 24), or can be installed via Homebrew on macOS.

Keep `@latest` in the npm command below. Without it, npm can install an older version that supports the installed Node.js but has no `knock signup`.

### Installation methods

**Using npm (recommended):**

```bash
npm install -g @knocklabs/cli@latest
```

**Using Homebrew (macOS):**

```bash
brew install knocklabs/tap/knock
```

**Verify installation:**

```bash
knock --version
```

### Expectation for agents

When working with a project that uses Knock, the CLI should already be installed. If the `knock` command is not available:

1. First attempt to install it using `npm install -g @knocklabs/cli@latest`
2. If npm is not available, try Homebrew on macOS
3. If installation fails, inform the user that the Knock CLI needs to be installed

### Important: Interactive prompts and the `--force` flag

Many Knock CLI commands use interactive prompts (y/N confirmations, multi-step wizards, browser-based auth). These prompts will cause commands to hang or default to "no" if not handled.

**For agents and scripts:** Most commands that prompt support a `--force` flag that skips all confirmation prompts. Always use `--force` when running commands non-interactively:

```bash
knock workflow pull <workflow-key> --force
knock pull --force
knock commit -m "Update workflow" --resource-type=workflow --resource-id=<workflow-key> --force
```

Always pass `--force` to the `new` commands too, along with their other flags (e.g., `--key`, `--name`, and `--steps` on `knock workflow new`). Without `--force` and without a terminal, `knock workflow new` and the other `new` commands that confirm the directory create nothing and still exit 0.

`knock init` and `knock login` don't support `--force`. For `knock init`, pass `--knock-dir=<dir>` (v1.8.3 or later; on earlier versions, write `knock.json` directly). `knock login` needs a person in a browser.

See the CLI commands reference (`rules/cli-commands-reference.md`) for a full table of which commands prompt, which support `--force`, and which are safe to run directly.

## Authentication

### Commands that work without a login

From v1.8.3, commands that only write local files run without a login or service token: `knock init`, `knock branch exit`, and every `new` command, with these limits:

- `--push` always needs a login. The command checks before it writes any files.
- `knock guide new` needs a login unless you pass `--template`, because it looks up the message type's fields.
- `knock workflow new` and `knock broadcast new` can't look up your channels, so they write placeholders such as `<EMAIL CHANNEL KEY>`. Once you're authenticated, run `knock channel list` and replace every placeholder before you push.

`knock mapi list` also works without a login. Everything else needs one, including every `validate` command, because Knock's API does the validation.

### Authentication methods

The Knock CLI supports three authentication methods:

| Method | Use it when | Can an agent complete it alone? |
|--------|-------------|---------------------------------|
| Service token | CI/CD and automation on an existing account | Yes, once a person provides the token |
| Dashboard account (`knock login`) | Local development on an existing account | No, it needs a person in a browser |
| Temporary account (`knock signup`) | The user has no Knock account | Yes. A person claims the account later |

When more than one credential is set, the CLI uses the first of these: the `--service-token` flag, `KNOCK_SERVICE_TOKEN`, the `knock login` session, then the token saved by `knock signup`.

### Method 1: Service token authentication (recommended)

Service tokens are the preferred method for automated workflows and CI/CD pipelines.

**Setting up a service token:**

1. Generate a service token from the Knock dashboard under Developer settings
2. Set the environment variable:

```bash
export KNOCK_SERVICE_TOKEN=<your-service-token>
```

**Using in commands:**

```bash
# The CLI automatically uses KNOCK_SERVICE_TOKEN if set
knock pull
```

Prefer the environment variable to the `--service-token` flag, which puts the token in every command you run.

**Best practices for service tokens:**

- Store tokens securely in environment variables or secrets management
- Use different tokens for different environments (development, staging, production)
- Rotate tokens periodically
- Never commit tokens to version control

**Accounts in the EU region:** a service token doesn't say which region its account is in, so set the region too (v1.6.5 or later):

```bash
export KNOCK_REGION=eu

# Or pass it to one command
knock pull --region=eu
```

### Method 2: Dashboard account authentication

For local development, you can authenticate using your Knock dashboard account.

**Interactive login (requires browser — cannot be automated by agents):**

```bash
knock login
```

This opens a browser window for authentication. Once authenticated, credentials are stored locally. Because this requires browser interaction, it must be run manually by the user—agents cannot complete this flow. If the user has no Knock account, use a temporary account (method 3) or have them sign up in this same browser flow.

**Check authentication status:**

```bash
knock whoami
```

**Logout:**

```bash
knock logout
```

From v1.8.2, `knock logout` clears the `knock login` session and also removes a service token saved by `knock signup`. It leaves `KNOCK_SERVICE_TOKEN` and `--service-token` alone.

> **Warning:** Don't log out while a temporary account is unclaimed and still in use. The saved token is the only copy, and without it you can't work in the account or get a claim link. Have a person claim the account first.

### Method 3: Temporary account (agent registration)

With [agent registration](https://docs.knock.app/developer-tools/agent-registration), an agent creates a Knock account from the terminal, works in it right away, and hands it to a person to claim. Knock deletes the account and everything in it 24 hours after it is created, unless a person claims it.

Only create a temporary account when the user has no Knock account, or has asked you to sign up for them. Create it instead of sending them to sign up, and tell them they can claim it later. Do not create one for someone who already has an account: claiming it gives them a second account, and Knock does not merge the two.

For background, https://knock.app/auth.md describes agent registration over HTTP, including the current limits and deadlines. With the CLI, use the commands below, because they handle the proof of work and save the token. If signup is unavailable, have the user sign up with `knock login` instead.

**1. Check for existing credentials:**

```bash
knock whoami
```

`knock signup` saves the new token only when no other credential is set, so settle this before you sign up:

- **It succeeds:** the user already has an account. Ask whether to use it, and don't sign up unless they say no.
- **`Authentication required`** (`No token found` before v1.8.2): nothing is set. Continue to step 2.
- **Any other error:** a credential may be set but not working. If the account may be in the EU region, try `knock whoami --region=eu` first. A network error says nothing about the credential, so try again.

To clear a credential the user doesn't want to use, get their agreement, then work in this order:

1. If `KNOCK_SERVICE_TOKEN` is set, have the user unset it where it is defined and restart the agent from that environment. `knock logout` does nothing while the variable is set.
2. Run `knock headless status`. If it reports `unclaimed`, the saved token is the only access to that account, so offer a claim before you go on.
3. Run `knock logout`. It ends any `knock login` session and, from v1.8.2, removes a saved service token.
4. Run `knock whoami` again, and continue only when it reports `Authentication required`.

**2. Create the account:**

```bash
# --force skips the confirmation prompt, and is required without a terminal
knock signup --force
```

The command creates the account, waits up to two minutes for it to be ready, and saves the account's service token to your Knock config. Later commands use the token with no extra setup. Avoid `--json` here, because its output includes the token. If the status is still `provisioning`, run `knock headless status` every few seconds until it is `unclaimed`.

**3. Verify and work in the account:**

```bash
knock whoami             # Shows the account name and the service token's name
knock environment list   # New accounts start with one production environment
```

**4. Hand the account to a person:**

Ask for the email of the person who will own the account, then run:

```bash
knock headless claim --email <email>
```

The command returns a link and a six-digit code. Show the person both, keep the code apart from the link, and tell them when the account expires. They open the link, sign in or sign up with that email, and enter the code.

- The link and code last 10 minutes, and work only for the email you passed.
- Five wrong codes end the attempt. Run the command again for a new link and code, which replace the old ones. You can start three claims every 10 minutes.
- Run `knock headless status` to check for `claimed`. It accepts one request per second.

After the claim, the person owns the account, the 24-hour deadline no longer applies, and your service token keeps working. The owner can delete the token from the service tokens page in the dashboard to end your access.

**Limits of a temporary account:**

- **No dashboard access.** No one can open the account in the dashboard until a person claims it.
- **No real test emails.** Knock's [built-in email channel](https://docs.knock.app/integrations/email/knock-test) delivers only to account members, and an unclaimed account has none. Claim the account first, or run `knock workflow run` with `--sandbox-mode` to generate messages without sending them.
- **Lower usage limits.** The account is on the Free plan, and can have lower monthly limits on workflow runs and messages until it is claimed. `knock headless status --json` includes them as `usage_limits` when the API returns them.
- **Scoped token.** The token manages resources in every environment, including production. It cannot read billing information, manage members or service tokens, or delete the account. This does not change after the claim.
- **No Knock agent.** `knock agent` does not accept the token, before or after the claim. The account's owner can use it after they run `knock login`.

The commands use the name `headless` because the Management API calls these headless accounts. In conversation with the user, say "temporary account."

## Environment configuration

### Determine the account's environment model

List environments before choosing a target:

```bash
knock environment list
```

When `--environment` is omitted, Knock CLI v1.3.0 and later use the account's default environment. New accounts have one production environment until environments are enabled.

**Production-only account (one environment):**

```bash
# These target the default production environment and create drafts
knock pull
knock push

# A commit publishes the scoped draft live; run only when the user asks to publish
knock commit -m "Update workflow" \
  --resource-type=workflow --resource-id=<workflow-key> --force
```

Do not use branch or promotion commands on a production-only account. Leave pushed resources as drafts when the user has not approved publication.

**Environments enabled (multiple environments):**

```bash
knock pull --environment=<env-slug>
knock push --environment=<env-slug>
knock commit -m "Update workflow" \
  --resource-type=workflow --resource-id=<workflow-key> \
  --environment=<env-slug> --force
```

Branch commands operate in development. Promotion moves committed changes through the configured environment sequence; scope a single-resource promotion with `knock commit promote --only=<commit-id> --force`.

`push`, `commit`, and `validate` accept any available environment. Avoid `push --commit` in agent workflows because a commit may publish live when the target is production; push first, then use an explicitly scoped commit after user approval.

### Environment variables

| Variable | Description |
|----------|-------------|
| `KNOCK_SERVICE_TOKEN` | Service token for authentication |
| `KNOCK_REGION` | Region the account is in: `us` or `eu`. Same as `--region` |
| `KNOCK_API_ORIGIN` | Custom API origin (rarely needed) |

## Project initialization

Initialize your project. This doesn't need a login:

```bash
knock init --knock-dir=./knock   # --knock-dir needs v1.8.3 or later
```

This creates a `knock.json` configuration file in your project root. See the directory structure documentation for details on this file.

## Troubleshooting

### Common issues

**"Command not found: knock"**
- The CLI is not installed or not in PATH
- Try reinstalling: `npm install -g @knocklabs/cli@latest`

**"Authentication required"** (`No token found` before v1.8.2)
- No credential is set
- Set the `KNOCK_SERVICE_TOKEN` environment variable
- Or run `knock login` for interactive authentication
- Or, if the user has no Knock account, create a temporary one with `knock signup --force`

**"Invalid service token"**
- Verify the token is correct and hasn't been revoked
- Check if the token has access to the target environment
- If the account is in the EU region, pass `--region=eu` or set `KNOCK_REGION=eu`
- If the token came from `knock signup`, the temporary account may have expired. See below

**"Permission denied"**
- The authenticated user/token may lack permissions for the operation
- Verify role assignments in the Knock dashboard

**"Your service token was not saved" (after `knock signup`)**
- Another credential was already set. The output says which: a `--service-token` flag or `KNOCK_SERVICE_TOKEN`, a `knock login` session, or a token already in the Knock config
- Don't use or repeat the token in the output. Leave that account to expire; it is empty, and Knock deletes it after 24 hours
- Clear the other credential as described in "Check for existing credentials" (method 3, step 1), then run `knock signup --force` once more so the CLI saves the new token

**A temporary account expired or stopped working**
- Knock deletes an unclaimed account and its token after 24 hours. Nothing in it can be recovered, but local files from `knock pull` can be pushed to another account
- Ask the user before you create a new account
- The expired token stays in the Knock config, and `knock signup` won't replace it. Run `knock logout` to remove it before you run `knock signup --force` again. Otherwise the new token is not saved. `knock logout` also ends any `knock login` session. Before v1.8.2 it leaves the token in place, so update the CLI first

**"This endpoint is only available to tokens issued for a headless account"**
- `knock headless status` and `knock headless claim` work only with the token from `knock signup`. The CLI is using another credential, or this is a regular account that does not need a claim

**"Too many headless accounts are waiting to be claimed"**
- One network can hold a few unclaimed accounts at once. Have a person claim one, or wait for one to expire
- Do not retry in a loop. The user can also sign up in the browser with `knock login`

**`knock signup` is not a command**
- The installed CLI is too old. Update it with `npm install -g @knocklabs/cli@latest`, or `brew upgrade knocklabs/tap/knock`

### Verifying setup

Run this command to verify your setup is working:

```bash
knock whoami
```

This displays the authenticated account and user or token. Run `knock environment list` separately to list available environments.
