---
title: Claim a temporary account
description: Hand a temporary Knock account to the user with a one-time link and code, before it is deleted
tags:
  - setup
  - cli
  - agent-registration
  - temporary-account
category: knock-setup
last_updated: 2026-12-15
---

# Claim a temporary account

Use this rule only when this setup runs in a temporary account created with `knock signup` (see `rules/connect-knock-cli.md`). Knock deletes a temporary account and everything in it 24 hours after it is created, unless a person claims it. Claiming makes that person the account's owner.

If you have not read https://knock.app/auth.md in this conversation, read it first. If its claim rules differ from this one, follow auth.md, and keep using the CLI commands below. If you cannot fetch it, continue with this rule.

If you are not sure which kind of account you are in, run `knock headless status`. It works only for an account created through agent registration, and reports `provisioning`, `unclaimed`, `claimed`, or `expired`. An error that the endpoint is only available to headless account tokens means this is a regular account: skip this rule.

## When to claim

- **Always offer it in wrap-up**, before the test send (`rules/wrap-up.md`). Knock's built-in email channel delivers only to members of the account, and an unclaimed account has no members.
- **Offer it earlier** when a step needs the Knock dashboard: opening a resource link, copying API keys, configuring channel credentials, or editing a source. The user cannot open the account in the dashboard until they claim it.
- **Any time the user asks.** The work so far stays in place.

## Claim steps

1. Ask which email should own the account. Do not guess it from git config or any other file. End as the last line, bolded:

**What email should own this Knock account?**

2. Run `knock headless claim --email <email>` only after they answer, because the link and code last 10 minutes.
3. Output the result in this shape, with the values from the command (this message is an allowed exception to the one-line rule). Keep the code apart from the link, and take the deletion time from `knock headless status`:

   ```
   Claim your Knock account to keep it. Otherwise Knock deletes it, with everything we built, at EXPIRES_AT.

   1. Open this link and sign in or sign up with EMAIL: CLAIM_URL
   2. Enter this code: USER_CODE

   The link and code last 10 minutes. After you claim the account, I keep the access I have now, and you can remove it from the service tokens page in the dashboard.
   ```

   End with this as the last line, bolded:

**Let me know once you've claimed the account, or tell me to skip it for now.**

4. When they say it is done, run `knock headless status`. Continue only when it reports `claimed`. Do not run it more than once a second, and do not poll in a loop while you wait for the user.

## If the claim does not finish

- **The link or code expired, or they entered a wrong code five times.** Run `knock headless claim --email <email>` again. The new link and code replace the old ones. You can start three claims every 10 minutes.
- **They are signed in to Knock with a different email.** The link works only for the email you passed. Have them sign in with that email, or start a new claim with the right one.
- **They already have a Knock account.** The claim adds this account next to it. Knock does not merge accounts.
- **They want to claim later.** Continue, and repeat the deletion time in the final output.
- **The account expired.** Its contents are gone. Say so in one line and ask before you run `knock signup` again.

## After the claim

- The CLI stays authenticated with the same service token. Do not run `knock login`.
- `knock whoami` still returns no user email, because the CLI uses a service token. Keep using the email from step 1.
- The 24-hour deadline no longer applies.
