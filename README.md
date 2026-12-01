# Lanesra OS

<p align="center">
  <a href="https://lanesraos.com/demo/foundry"><img src="media/readme-foundry.png" alt="Lanesra OS Agent Foundry — build, govern, observe and improve named AI agents, with eval scores and a live optimization run, in the online demo" width="900"></a>
</p>

<p align="center"><em>The <strong>Agent Foundry</strong> — design, govern, observe and improve AI agents on data you control. Try it live: <a href="https://lanesraos.com/demo/foundry">Agent Foundry demo →</a></em></p>

<table align="center">
  <tr>
    <td align="center" width="50%"><a href="https://lanesraos.com/demo"><img src="media/readme-screenshot.png" alt="Lanesra OS sales workspace dashboard on sample data" width="100%"></a><br><em>Sales workspace — <a href="https://lanesraos.com/demo">Standard demo →</a></em></td>
    <td align="center" width="50%"><a href="https://lanesraos.com/demo/warehouse"><img src="media/readme-warehouse.png" alt="Lanesra OS warehouse operations app with Process Lanes in progress" width="100%"></a><br><em>Warehouse app (Process Lanes) — <a href="https://lanesraos.com/demo/warehouse">Warehouse demo →</a></em></td>
  </tr>
</table>

<p align="center"><em>Three live demos — no install, no account. <a href="https://lanesraos.com/demos">See all →</a></em></p>

[![License: MIT](https://img.shields.io/github/license/vikram2409-eng/Lanesra-OS)](LICENSE)
[![Latest desktop release](https://img.shields.io/github/v/release/vikram2409-eng/Lanesra-OS?include_prereleases&label=desktop%20release)](https://github.com/vikram2409-eng/Lanesra-OS/releases)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Try the demo](https://img.shields.io/badge/try%20it-online%20demo-4f7cff)](https://lanesraos.com/demo)

**Build apps. Create agents. Orchestrate everything.**

Lanesra OS is a free, open-source, self-hosted platform for building business applications — and for creating, governing, and orchestrating the AI agents that run on them. Shape the workspace itself with no-code tools: your own record types, relationships, screens, business rules, and automations. Define named AI agents with real tool access to your data, guardrailed by a policy engine and tool-call firewall, and chain agents and workflows into orchestrated pipelines with human-in-the-loop approvals. Connect it to everything else you run through an Integration Hub, or expose your data to external agents through a native MCP server. A complete sales app ships out of the box — alongside 11 ready-made industry apps you can install instead of building from scratch. Run it privately on Windows (offline, no cloud account, no licence key), share it with a small team over your local network, or try it instantly online with no install at all.

**[Try the demo](https://lanesraos.com/demo)** · **[Download](#download)** · **[Features](#features)** · **[Docs](desktop/README.md)** · **[Contributing](CONTRIBUTING.md)**

## A look inside

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="media/readme-admin.png" alt="Admin control center — settings, setup progress and recent changes across custom objects, fields, business rules, workflows, agents and integrations" width="100%"><br><em>Admin control center — configure objects, fields, rules, workflows and agents</em></td>
    <td align="center" width="50%"><img src="media/readme-object360.png" alt="Object 360 — a record-level ontology graph for one company, showing linked contacts, quotes, invoices, contracts, business rules, workflows and AI agents" width="100%"><br><em>Object 360 — every record's live relationship graph (records, rules, workflows, agents)</em></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="media/readme-admin-agents.png" alt="AI Agent Foundry — admin-defined AI agents, each with its own actions, skills, memory, guardrails, delegation and ontology scope, on a Draft/Test/Published lifecycle" width="100%"><br><em>AI Agent Foundry — named agents with actions, skills, memory, guardrails and delegation</em></td>
    <td align="center" width="50%"><img src="media/readme-admin-ontology.png" alt="Ontology Graph — the workspace data model as an interactive graph of objects, fields, relationships, rules, workflows and agents, with impact and lineage tracing" width="100%"><br><em>Ontology Graph — the whole data model as one traceable graph (impact &amp; lineage)</em></td>
  </tr>
</table>

## Features

**AI Agent Foundry — agents that run directly on your real data:**

- **Unified AI Gateway** — bring your own key (Anthropic, an OpenAI-compatible endpoint, Google Gemini, or a fully local/air-gapped model via Ollama), no markup or reselling; automatic primary → fallback → local-fallback failover, per-agent and per-workspace daily token budgets, and forced air-gapping the moment a request touches a sensitive data class you configure
- **AI Agent Foundry** — named, admin-defined AI Agents: a persona layered over a per-tool Actions checklist, a persistent Memory document the agent revises itself, a shared Skills library, operational guardrails, and delegation to other agents (depth-guarded against runaway recursion); export/import an agent or Skill as part of a Solution, exactly like a Custom Object
- **Orchestration** — chain agents into a deterministic Pipeline (sequential, consensus, or a peer-review loop); fire it manually, on a schedule, from an authenticated webhook, or as a new Workflow Automation action, with human-in-the-loop approval gates at any topology's own resume point and OTLP tracing on every run — every run lands in one unified history
- **Evaluation Harness** — a named Suite of golden test cases, each graded by an LLM-as-judge call against an Agent or Pipeline's real response, not a brittle exact-match
- **Chat Assistant** — a conversational assistant with real tool access to your records, and, for an Administrator, to the admin configuration surface itself, including an agent context primer (relationship metadata and a live platform overview) so an agent understands how your own workspace is actually built
- **Context Layer & Vector Search** — real change history for an agent's own Memory, ranked full-text search over Custom Object records (SQLite FTS5), and optional embeddings-based semantic search via your own already-configured provider — no bundled vector database
- **Agent Versioning & Approvals** — a real Draft → Test → Published → Deprecated → Disabled lifecycle per agent (a Published version is an immutable snapshot, optionally declaring a Structured Output JSON-schema contract), plus a durable, workspace-wide Approval inbox generalizing "something needs a human decision" beyond a single Pipeline step
- **Policy Engine & Tool-Call Firewall** — a Tool Registry classifying every tool (native, Connector-bridged or MCP-sourced) into one of six risk tiers, a workspace/per-agent Policy setting a require-approval threshold and blocklist on top of it, and a formalized `schema → permission → policy → approval → execute → audit` dispatch every tool call already runs through — governance in front of the same write, never a second enforcement path
- **Shared Execution Graph Runtime & Agent Teams** — a durable, checkpointed graph engine (Trigger/Condition/Action/Agent/Router/Parallel Split/Join/Approval/Delay/Transform/Loop/End nodes) now underlying every Workflow and Pipeline, resumable after a kill mid-run, plus a free-form drag-and-drop **Agent Teams** canvas to author one by hand with the same Draft → Publish lifecycle and a Runs viewer
- **Memory Architecture & Document RAG** — Session, Working and Entity memory (each scoped, TTL'd and Policy-gated) alongside an agent's own persistent Memory document, written/read via explicit `remember`/`get_memory` tool calls; Knowledge Collections and Sources are chunked, embedded and searchable via `search_knowledge`, which always returns a source citation

**MCP — connect external AI agents and scripts, or call out to theirs:**

- **Native Model Context Protocol server** — a stateless `POST /mcp` endpoint over JSON-RPC 2.0, exposing your Custom Objects, records and business logic to Claude Desktop, an IDE agent, or any MCP-capable client, authenticated with the same scoped API keys the REST API already uses
- **MCP client** — the same protocol in reverse: connect an external MCP server as a Connection, discover its tools via real `initialize`/`tools/list` JSON-RPC calls, and opt them in as agent-callable tools (read-only by default, a two-level write gate for anything destructive) through the identical Tool-Call Firewall above
- **CLI** — a companion `lanesra` command-line tool giving humans and shell scripts that same access without an agent in the loop, over the same REST API

**No-Code Platform — make it yours:**

- **Custom Objects** — define an entirely new record type (Vendors, Assets, Projects, …) with its own fields, ID format and navigation section, no code change
- **Custom Relationships** — connect any two record types (built-in or custom) with one-to-one, many-to-one or many-to-many links, including a self-referential hierarchy on one type or a polymorphic "any type" target; a related-records list appears automatically on both sides
- **Business Rules** — multi-condition AND/OR logic across 10 operators, driving require/hide/lock/set-value/block-save/show-message effects on any field, including a condition that reads a related record's own field through a relationship
- **Workflow Automation** — trigger on a status or field change, a date reached or overdue (any custom object's own date field, not just a fixed built-in set), or a schedule; create a task, assign an owner, create a related record, update a field, or post an in-app notification
- **Custom fields** with validation (min/max, length, regex) and capability flags, on every major object, built-in or custom
- **App Builder** — group a set of objects, their screens and a dashboard into one named, publishable app; grant it to roles or users as Viewer or Editor, enforced server-side on every create/edit/archive and status-lifecycle action, not just hidden in the UI
- **Theme Studio** — brand colors, typography, shape and density for the whole workspace, from 4 curated presets or from scratch, with Draft → Published → Archived versioning, rollback, and a real WCAG contrast check gating every publish

**Ontology Layer — a typed registry over every object, Palantir-style:**

- **Object Types & Link Types** — a typed registry unifying every built-in and Custom Object, with identity, a plain-English Business Glossary description where one is mapped, and every relationship it participates in as a Link Type; a read model, no new store
- **Action Types** — named, parameterized, governed write operations ("Mark Company Inactive," "Reassign Company Owner") invokable identically by a human's Quick Action button or a governed AI agent, always through the object's own real write path so a Business Rule that would block the result blocks the Action too
- **AI Agent Ontology Binding** — scope an agent to exactly the Object Types and Action Types it may touch, layered on top of the Policy Engine's risk-tier firewall, opt-in and additive so a pre-existing agent keeps running unscoped unchanged
- **Ontology Explorer** — a radial dependency graph over the Lanesra System Graph with a type-color legend that doubles as a click-to-dim filter, a floating inspector card, and a zoomed-out full-impact/full-lineage view
- **Object 360** — given one real record, see every other real record directly linked to it, its Business Unit, the Business Rules/Workflows that apply to records like it, the AI Agents scoped to act on it, and its own real activity history
- **Business Glossary & Metric definitions** — named terms and declarative metrics (aggregation, source, grain, filters, time logic), versioned with capped history and traced to their exact source via the Dependency Explorer
- **Unified Test & Evaluation Framework** — one Test Run unifying Business Rule, Workflow, Access/Security, Screen Visibility, Integration Mapping, Agent Evaluation and Agent Team Evaluation checks into a single readiness result, wrapping each type's own existing dry-run logic rather than re-implementing it

**Organization & Access Control — who owns what, and who reports to whom:**

- **Organizations & Organization Units** — a hierarchy of Organization Units (regions, divisions, teams) under one Organization per workspace, with create/edit and a move-with-impact-preview (descendant units and owned records affected, before you commit)
- **Work Teams** — named teams with time-bounded memberships; ending a membership never reassigns anything a team member owned
- **Record ownership** — every Company, Contact, Opportunity, Product, Quote, Order, Invoice, Contract, Task and Custom Object record carries a structured Owner (a user or a team) and an Owning Organization Unit, defaulted on create and changeable individually or via bulk reassignment, with a full transfer history
- **Voice-First Mode** — a PIN-gated, risk-confirmed voice channel into your records: a 4-digit Voice PIN unlocks a time-boxed session, 8 per-role capability toggles plus a Max Voice Action Level and a Processing Boundary compose with (only ever narrow, never widen) the Access Roles above, and every voice-triggered write calls the exact same service a manual edit does, so Business Rules and Workflow Automation still apply — reads and navigation execute immediately, a status/field change always shows an explicit Before → After Confirm/Reject step, and delete-class actions are hard-blocked outright. Voice-triggered AI Agents & Pipelines, multi-turn conversational context, guided step-by-step record creation, industry-specific status vocabulary, and an optional admin-opt-in LLM-backed conversational layer (an unrecognized phrasing is rewritten by your own configured provider, then fed back through the identical permission/rule/confirmation pipeline) round out the full rollout — see the [roadmap](https://lanesraos.com/roadmap) for what's proposed next
- **Access Control v1** — capability-scoped Access Roles (per-object create/read/update/delete/assign) and a Record Scope (Owner-only, Owner's Team, Owner's Org Unit and below, or Organization-wide) enforced on every create/update/delete/single-record-read across all owned objects and Custom Objects, plus list views, global search, dashboard widgets and report totals; an Access Inspector explains why a user can or can't see a given record from the identical evaluation trace enforcement itself uses

**Industry Data Model — install instead of building from scratch:**

- **Industry Data Model** — a versioned package manifest format (objects, fields, relationships, business rules, workflows, screens, reports and a dashboard, with optional sample data) installed into an existing workspace, reusing your existing Company/Contact/Task core rather than creating a parallel data model
- **App Catalog** — install one of 11 ready-made industry apps (Field Service, Property Management, Construction, Professional Services, Practice Administration, Recruitment, Real Estate, Legal Practice, Nonprofit & Association, Auto Repair, Policy Administration & Claims Management) with a validated, backed-up, transactional install
- **Lanesra Industry Foundation** (desktop only) — a shared cross-industry package (Party, Party Role, Party Relationship, Location, Asset, Agreement and more) other industry packages can optionally declare a real, enforced dependency on and relate to, instead of each reinventing its own version

**Also included:**

- **Deployment Management** — a Publisher registry, named/versioned Solutions curated from any component you've built, real export/import between workspaces, and update-with-diff — package and promote your customizations the way a real software vendor would
- **Integration Hub** — AES-256-GCM-encrypted Connections (REST/SFTP/PostgreSQL/OData/SMTP), OpenAPI-imported Connectors (a curated template gallery — OpenAI, Cohere, Slack, GitHub, SendGrid — to start from) usable as Workflow Automation actions or, once opted in, as AI Agent Foundry tools (read-only by default, write access behind a further explicit per-connector opt-in), a generic REST API with hashed/scoped API keys, HMAC-SHA256-signed Webhooks with retry, a generalized CSV data-exchange wizard, and scheduled Integration Jobs

**A complete sales app — proof, not the product:**

The platform ships with a finished sales app, so there is value on day one — and a working example of what the platform itself builds.

- **Companies, Contacts & Sales Pipeline** — connected customer records with a Kanban/list opportunity pipeline
- **Products & Services**, **Quotes**, **Orders**, **Invoices**, **Contracts**, **Tasks** — the full flexible sales lifecycle (Company → Opportunity → Quote → Order → Invoice), plus direct-quote/direct-order shortcuts
- **Dashboard & global search** with clickable, filterable KPIs
- **Reports** beyond the dashboard (revenue by month, win rate, AR aging, sales by owner), plus a simple report builder — including on custom fields and Custom Objects
- **Branding & print customization** — logo, business profile, and PDF/print output for quotes, orders and invoices
- **Admin panel**: user accounts and roles, admin-configurable ID/numbering formats per object (e.g. `CUS-000001` → `ACC-000001`), dashboard KPI picker
- Windows task reminder notifications, session inactivity auto-lock
- CSV import/export, whole-workspace backup & restore, self-service password change
- Runs fully offline — no cloud account, licence key, or mandatory internet connection

## Try it online

No install, no registration: **[lanesraos.com/demo](https://lanesraos.com/demo)**

## Download

The two editions release **separately**, each with its own tag, page and version line (ADR-0019): the desktop installer as `desktop-vX.Y.Z` and the Team Workspace Server as `team-workspace-server-vX.Y.Z`, all on [GitHub Releases](https://github.com/vikram2409-eng/Lanesra-OS/releases).

| Edition | Get it |
|---|---|
| **Desktop (Windows)** | Installer on **[GitHub Releases: desktop-v0.18.0](https://github.com/vikram2409-eng/Lanesra-OS/releases/tag/desktop-v0.18.0)** (unsigned, so Windows warns on first run) |
| **Team Workspace (server)** | `docker pull ghcr.io/vikram2409-eng/lanesra-os-server:0.18.0` ([team-workspace-server-v0.18.0](https://github.com/vikram2409-eng/Lanesra-OS/releases/tag/team-workspace-server-v0.18.0), [image page](https://github.com/users/vikram2409-eng/packages/container/package/lanesra-os-server), [setup guide](https://lanesraos.com/help/set-up-team-workspace)); `:latest` points at the newest published release |

Every release and its notes are on **[GitHub Releases](https://github.com/vikram2409-eng/Lanesra-OS/releases)**. You can also build either edition from source.

Full architecture, dev setup, and a detailed "what's here / what's deferred" breakdown live in **[`desktop/README.md`](desktop/README.md)** — read that before assuming a feature exists.

## Running it for a team (on-prem / LAN)

Lanesra OS ships in two operating modes from the same codebase:

- **Personal Workspace** — the desktop app above, single user or a shared PC
- **Team Workspace** — one machine on your network runs a small local server; everyone else opens it in a browser tab and signs in with their own account. No Docker required to try it, though a `Dockerfile`/`docker-compose.yml` are included for the recommended setup.

See **[`desktop/README.md`](desktop/README.md#two-operating-modes)** for exact commands (`cargo run` locally, or `docker compose up -d`) — this targets a local network, not the public internet; put it behind a reverse proxy with TLS if you need that.

## Repository layout

```
/                website + no-registration browser demo (this file's context)
/desktop         the Tauri + Rust + SQLite desktop app and Team Workspace
                  server - see desktop/README.md for the real technical README
```

The root of this repo is the public product website (`lanesraos.com`), a static site with a browser-only demo at `/demo` — it shares product language with the desktop edition but is a separate, simpler codebase (no backend, `localStorage`-based). It auto-deploys from `main` via Netlify.

## Public product pages

- `/platform` — What you can build with the platform, illustrated with real examples
- `/compare` — A factual market-positioning comparison
- `/download` — Desktop platform status, what's available today, and what's still planned
- `/roadmap` — Shipped, in-progress and proposed work, plus the recommended build sequence (formerly split across separate Roadmap and Backlog pages)
- `/releases` — Release-by-release updates (formerly `/changelog`)

## Previewing the website locally

The root site is a single-page app with no build step:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Contributing

Contributions are welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)** for dev setup, the branch/PR workflow, and what to verify before opening a pull request. Please report security issues privately per **[SECURITY.md](SECURITY.md)** rather than as a public issue. This project follows the **[Contributor Covenant](CODE_OF_CONDUCT.md)**.

## License

MIT — see **[LICENSE](LICENSE)**. Created by [Vikram Grover](https://vikramgrover.com).
