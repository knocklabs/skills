---
title: Map concepts to Knock
description: Translate existing messaging platform and custom code concepts into Knock primitives
tags:
  - migrate
  - mapping
  - concepts
category: knock-migrate-to-knock
last_updated: 2026-12-24
---

# Map concepts to Knock

Use the platform-specific tutorials when they apply:

- [Migrate from Braze](https://docs.knock.app/tutorials/migrate-from-braze)
- [Migrate from Courier](https://docs.knock.app/tutorials/migrate-from-courier)

For everything else, use this generic map and link Knock concept docs in the plan.

## Generic mapping table

| Current concept | Knock concept | Docs |
| --- | --- | --- |
| ESP / SMS / push provider config | [Channels](https://docs.knock.app/concepts/channels) | https://docs.knock.app/integrations/overview |
| Campaign, Canvas, Automation, notification definition | [Workflow](https://docs.knock.app/concepts/workflows) | https://docs.knock.app/concepts/workflows |
| One-time campaign, newsletter, blast | [Broadcast](https://docs.knock.app/concepts/broadcasts) | https://docs.knock.app/concepts/broadcasts |
| Exit conditions, exit rules, conversion exits | [Exit criteria](https://docs.knock.app/designing-workflows/exit-criteria) | https://docs.knock.app/designing-workflows/exit-criteria |
| Conversion goals | [Goals](https://docs.knock.app/concepts/goals) | https://docs.knock.app/concepts/goals |
| A/B tests, holdouts | [Experiment step](https://docs.knock.app/designing-workflows/experiment-function) | https://docs.knock.app/designing-workflows/experiment-function |
| API trigger / send call | [Trigger workflow](https://docs.knock.app/send-notifications/triggering-workflows) | https://docs.knock.app/send-notifications/triggering-workflows |
| Recipient profile | [User](https://docs.knock.app/concepts/users) | https://docs.knock.app/concepts/users |
| Content blocks / layouts | [Partials](https://docs.knock.app/template-editor/partials), email layouts | https://docs.knock.app/template-editor/overview |
| Topics / subscription categories | Workflow [categories](https://docs.knock.app/concepts/workflows#workflow-categories) + [preferences](https://docs.knock.app/preferences/overview) | https://docs.knock.app/preferences/overview |
| Lists (entity followers) | [Subscriptions](https://docs.knock.app/concepts/subscriptions) on [objects](https://docs.knock.app/concepts/objects) | https://docs.knock.app/concepts/subscriptions |
| Marketing / lifecycle segments | [Audiences](https://docs.knock.app/concepts/audiences) (can [trigger workflows on entry](https://docs.knock.app/send-notifications/triggering-workflows/audiences)) | https://docs.knock.app/concepts/audiences |
| Workspace / account branding | [Tenants](https://docs.knock.app/multi-tenancy/overview) | https://docs.knock.app/multi-tenancy/overview |
| Locale strings for notifications | [Translations](https://docs.knock.app/template-editor/translations) | https://docs.knock.app/template-editor/translations |
| CDP events | [Sources](https://docs.knock.app/integrations/sources/overview) | https://docs.knock.app/integrations/sources/overview |
| In-app bell / inbox | [Feeds](https://docs.knock.app/in-app-ui/overview) | https://docs.knock.app/in-app-ui/feeds-vs-guides |
| Hardcoded banners / paywalls | [Guides](https://docs.knock.app/concepts/guides) | https://docs.knock.app/concepts/guides |
| Liquid / Handlebars templates | Knock [Liquid](https://docs.knock.app/template-editor/reference-liquid-helpers) templates | — |

## Platform notes

### Braze

Follow the Braze tutorial mapping: campaigns/Canvases → workflows, Content Blocks → partials, custom attributes → user properties, attribute-based "tenants" → Knock tenants where appropriate.

### Courier

Follow the Courier tutorial: Automations + templates → workflows, Lists → subscriptions, Brands/tenants → Knock tenants, Topics / Preference Sections → workflow categories powering preferences.

### Customer.io / Iterable / similar

Knock runs the lifecycle automations as well as the transactional messages, so map both:

- Automated campaigns and journeys → workflows, usually triggered by [audience entry](https://docs.knock.app/send-notifications/triggering-workflows/audiences) or a source event
- One-time sends and newsletters → broadcasts
- Segments → dynamic audiences. These filter on user properties, so a segment built on event history needs a synced user property or a static audience
- Exit conditions and conversion exits → exit criteria
- Conversion goals → goals attached to the workflow
- People and attributes → users and user properties
- Subscription topics → workflow categories for preferences

Migrate API-triggered transactional messages first when they exist, because they're the easiest to verify. Then move automations one at a time, starting with onboarding. Enroll only new entrants in each Knock workflow, and let people already in the old journey finish there.

### Direct ESP / custom mailer

Each distinct message type (password reset, invite, receipt) → one workflow with an email channel step. Shared header/footer → partials + email layout. Replace direct provider SDK calls with Knock trigger calls after workflows exist.

### Slack / Teams ops alerts

Map to chat channel steps on workflows. Keep recipient logic (channel vs user) explicit in the plan.

## Per-item mapping output

For each inventory row, fill:

```markdown
### [ID] [Name]
- **Today.** …
- **Knock shape.** workflow | broadcast | guide | feed message | preference-only
- **Channels.** …
- **Trigger.** event / API / audience / schedule
- **Data to pass.** …
- **Preferences.** category or transactional exemption
- **Docs.** links
- **Migration risk.** low | medium | high — why
```
