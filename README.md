# Knock skills

![Knock Skills](header.png)

A collection of skills for AI coding agents working with Knock. Skills are packaged instructions and rules that extend agent capabilities for notification design, copy writing, and Knock CLI workflows.

Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available skills

### knock-setup

Sign up for Knock or connect an existing Knock account to your coding agent, discover and build notification workflows, and recommend how to trigger them from your application.

**Use when:**
- Setting up Knock in Cursor, ChatGPT, Codex, Claude, or Grok Bot
- Setting up the Knock CLI for CLI-based coding agents
- Starting without a Knock account, through agent registration and a temporary account
- Discovering high-value notification workflows from a product or codebase
- Building first workflows in Knock via MCP
- Choosing how to trigger workflows (event pipeline, HTTP data source, or API)

**Categories covered:**
- Per-tool connection: MCP for Cursor, Knock plugin for ChatGPT and Codex (in-app and Codex CLI), Claude connector, Knock CLI for other CLI-based tools, MCP URL connect for Grok Bot
- Workflow discovery and proposals
- Building workflows with Knock MCP
- Implementation approach recommendations
- Claiming a temporary account
- Wrap-up next steps and dashboard return

### knock-notification-best-practices

Comprehensive guidelines for designing, writing, and implementing effective notification systems across all channels (email, push, SMS, in-app, chat).

**Use when:**
- Writing notification copy for any channel
- Designing notification systems or workflows
- Implementing transactional or welcome emails
- Reviewing notification templates for best practices
- Choosing channels and timing for notifications

**Categories covered:**
- Channel-specific guidelines (character limits, structure, tone)
- Copy best practices (specificity, context, active voice)
- System implementation (timing, preferences, error handling, compliance)
- Template examples (signup, payment, collaboration, alerts)
- Transactional email (deliverability, componentized templates, localization)
- Welcome email patterns (founder-led, quick start, value-first)

### knock-in-app-ui

Guidance for implementing Knock in-app UI in a web app, with a focus on setting up, rendering, and debugging Knock guides in React.

**Use when:**
- Adding Knock guides to a React app for the first time
- Building guide components with `useGuide` / `useGuides`
- Debugging why a guide isn't rendering
- Wiring engagement tracking (seen, interacted, archived)

**Categories covered:**
- Feeds vs. guides product selection (framework-agnostic)
- Provider setup for guides in React (`KnockProvider`, `KnockGuideProvider`)
- Rendering guides with hooks and typed content (React)
- Debugging guides with the toolbar and triage checklist (framework-agnostic)

### knock-cli

Guidelines for working with the Knock CLI to manage workflows, templates, guides, partials, and other notification resources in a Knock project.

**Use when:**
- Setting up a new Knock project or initializing the CLI
- Creating a temporary Knock account and handing it to a person to claim
- Pulling or pushing workflows, email layouts, guides, or partials
- Modifying workflow templates (visual blocks vs HTML)
- Working with in-app guides (banners, modals, announcements)
- Creating reusable email partials for design systems
- Managing message types and their schema
- Creating, testing, and sending broadcasts
- Managing goals, reusable requests, and warehouse syncs
- Calling the Management API from the terminal

**Categories covered:**
- CLI installation and authentication (npm, Homebrew, service tokens, dashboard login, temporary accounts)
- Knock directory structure (knock.json, workflows, layouts, partials)
- CLI commands reference (pull, push, validate, run)
- Workflow templates (visual blocks, HTML mode, Liquid namespaces)
- Guides and message types (lifecycle messaging vs notifications)
- Partials (reusable blocks, input_schema, visual block editor)
- Broadcasts, warehouse syncs, goals, and reusable requests

### knock-product-messaging-strategy

Design a cross-channel product messaging system that drives activation, engagement, and retention while controlling fatigue. Operationalizes Knock's [product leader messaging manual](https://knock.app/manuals/product-leaders-guide-to-effective-notifications/the-product-leaders-guide-to-effective-notifications). Writes its full plan to a shared `knock-plan.md` file and keeps chat output minimal.

**Use when:**
- Planning lifecycle, onboarding, or retention messaging
- Auditing an existing notification program for gaps and fatigue
- Prioritizing which workflows and guides to build
- Turning product moments into a Knock-ready messaging plan

**Categories covered:**
- Data foundation and meaningful triggers
- Recipient ownership and escalation
- Channel progression, timing, and stop conditions
- Volume controls, batching, and digests
- Personalization and preference taxonomy
- Outcome + fatigue measurement and launch review
- Mapping the plan onto Knock workflows, guides, audiences, and preferences

### knock-migrate-to-knock

Investigate existing messaging infrastructure and recommend how it maps to Knock. Links Braze/Courier and core concept docs. Discovery and planning only unless the user explicitly asks to write Knock resources. Writes its inventory and phased plan to a shared `knock-plan.md` file and keeps chat output minimal.

**Use when:**
- Migrating from Braze, Courier, Customer.io, Iterable, or a custom/ESP stack
- Planning a phased cutover to Knock

**Categories covered:**
- Codebase inventory of providers, templates, and send call sites
- Platform concept mapping (campaigns, lists, topics, brands → Knock)
- Resource migration order and phased cutover plan

### knock-email-template-migration

Migrate a directory of existing email templates (HTML, MJML, React Email, or provider exports from SendGrid, Mailchimp, Braze, and others) into Knock as an editable email design system: shared chrome becomes email layouts, repeated components become partials, bodies become block-based templates, and each email gets a workflow with a documented trigger payload contract. Runs as a phased process with a durable on-disk workspace, a hard checkpoint before anything is written to Knock, and source-derived verification of every rendered template.

**Use when:**
- Moving, importing, or migrating existing email templates into Knock
- Turning an existing set of emails into reusable Knock layouts and partials
- Continuing or extending a previous template migration in the same account

**Categories covered:**
- Migration process (phases, workspace, checkpoints, build order, commit strategy)
- Analyzing source templates (format detection, chrome families, verbatim body copy, syntax families)
- Mapping variables and logic (namespace policy, Liquid translation, control flow, provider artifacts)
- Extracting layouts and partials (deduplication, block CSS strategy, isolated scope, input schemas)
- Building templates and workflows (visual blocks, HTML mode, consolidation, channel overrides)
- Verifying the migration (readback, rendered previews through the Knock MCP, visual pass, test sends, final report)

### knock-lifecycle-opportunities

Scan product code for activation, engagement, expansion, and churn signals; recommend precise lifecycle messaging opportunities. Does not modify Knock resources. Writes its opportunity briefs to a shared `knock-plan.md` file and keeps chat output minimal.

**Use when:**
- Finding onboarding, trial, invite, or win-back candidates from the codebase

**Categories covered:**
- Lifecycle signal mapping in code (signup, activation, billing, churn)
- Opportunity prioritization by growth impact
- Opportunity brief format and setup handoff

## Installation

### Cursor

```bash
npx skills add knocklabs/skills
```

Or reference skills directly by path when configuring your agent.

### Claude Code

Clone the repository and load it as a plugin:

```bash
git clone https://github.com/knocklabs/skills
claude --plugin-dir ./skills
```

This loads both the skills and the Knock MCP server, giving you access to notification best practices and Knock API tools.

## Agent registration

You don't need a Knock account to get started. Your agent can create a temporary account, build in it, and give you a link and code to claim it. Knock deletes a temporary account after 24 hours unless you claim it.

CLI-based agents that use the `knock-setup` skill offer this when you don't have an account. You can also point any agent at [knock.app/auth.md](https://knock.app/auth.md):

```
Sign up for a Knock account by following the instructions at https://knock.app/auth.md
```

Agents that connect through the Knock MCP server, plugin, or connector sign in with a browser, where you can create an account instead. Learn more in the [agent registration docs](https://docs.knock.app/developer-tools/agent-registration).

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Help me write a welcome email for new signups
```
```
Push my workflow changes to Knock
```
```
Review this notification template for best practices
```
```
Create a new partial for our email design system
```
```
Add Knock guides to my React app
```

## Skill structure

Each skill contains:
- `SKILL.md` - Human-readable guide and usage instructions (with frontmatter)
- `rules/` - Individual rule files in markdown format
- `references/` (some skills) - Tables, templates, and recipes the rules point at, read only when a step needs them

## Adding new skills

See `AGENTS.md` for detailed instructions on how to add new skills and rules to this repository.
