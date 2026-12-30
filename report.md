# Frontend guild: direction for the agent era

Dec 28, 2026 · @Tzoor Rozental

## Executive summary

The frontend guild will set the organization’s tooling and standards for agent-centric frontend work, using the remit it already has: templates, CI direction, standards, design system integration, docs and migrations.

Agents change frontend work in four distinct ways, and each needs its own standards and owners:

1. **Agents build.** Coding agents write and change our code. The guild makes the codebase agent-ready.
2. **Agents use.** Agents operate our apps for users. The guild treats agent experience, starting with accessibility, as a standard.
3. **AI in our UI.** Chat, copilots and generative UI ship inside our products. The guild provides patterns, reference code and a security standard.
4. **UI in the AI.** Our product renders inside AI hosts such as Claude, ChatGPT, Copilot and internal agents, through MCP Apps and gen-UI. The guild provides templates, an embedded design system integration, tool and widget contracts, and CI gates.

The central architectural decision is **headless core, many surfaces**: domain logic is written once in framework-agnostic Nx libraries, and every surface (web app, MCP App, gen-UI payload, site tools) is a thin adapter. Nx module boundary rules enforce it.

The guild works by five principles: tooling over prose, adapters not winners, pilot before mandate, AI decisions expire, and headless core with many surfaces. An AI working group of 3–4 members drives the work, and the first three RFCs are headless core and Nx boundaries, the tool-design standard, and the widget framework.

## Context: how the guild operates today

The guild is a hybrid of a community and a platform team, with dedicated time and real ownership of shared assets.

| Aspect | How it works |
| --- | --- |
| Model | A mix of community of practice and platform team |
| Time | One day per week of guild work for each member |
| Cadence | A coordination meeting every two weeks |
| Members | Frontend engineers and UXI designers |
| Standards and quality | The guild sets them |
| Tech decisions | The guild makes cross-team frontend tech decisions |
| Shared assets | Project templates and CI jobs for Node.js, Nx monorepo, React and Angular |
| Design system | The guild integrates the design system, in partnership with the design system team |
| Knowledge | Knowledge sharing in meetings, docs, study materials and workshops |
| Migrations | The guild maintains code migrations |
| Output | Official documents that publish the guild’s decisions |

## Decisions on current guild operations

These decisions set how the guild runs its existing remit, before any AI-specific work.

| Area | Decision |
| --- | --- |
| CI | The guild directs CI development. DevOps maintains CI. |
| Urgent response | The guild owns nothing that needs an urgent response. |
| Support | A Jira support space takes tickets, following the organization’s custom. |
| Ownership | Each template and each doc gets a named owner and a backup. |
| Template owners | Separate owners for the React, Angular, Nx monorepo and Node.js templates. |
| Versioning | Templates and shared assets get versioning and changelogs, so teams upgrade on purpose. |
| Decision process | The guild lead proposes an RFC → decision record (DR) flow to the guild. |
| Rules as prose | Written rules cover only what tooling cannot enforce. Everything else becomes lint rules, types, generators or CI checks. |
| Design system boundary | The DS team builds components, framework wrappers and tokens, tracks adoption, and decides on breaking changes. The guild integrates the design system into templates and CI. |
| Migrations | The guild builds codemods or Nx migrations, then issues tickets to teams to run them, step by step. This pushes adoption of standards and raises the floor. |

### The RFC → decision record flow

1. A member writes an RFC: problem, proposal, alternatives, scope, migration impact.
2. The RFC is open for comments for a set window before the biweekly meeting.
3. The biweekly meeting decides: accept, reject, or revise.
4. An accepted RFC becomes a decision record and is published as an official guild document.
5. Each decision record carries a status (proposed, accepted, deprecated, superseded), an owner, a date, its scope, and the tool that enforces it, where one exists.

## The shift: four ways agents change frontend work

Agents affect frontend work in four separate ways. Each needs different standards, owners and tools, but all four land on what the guild already owns.

| Dimension | What happens | Guild’s job |
| --- | --- | --- |
| **1. Agents build** | Coding agents generate and change frontend code in our repos. | Make the codebase agent-ready: context, generators, CI gates, agent-executable migrations. |
| **2. Agents use** | Agents drive browsers, or call tools that our sites expose, on a user’s behalf. | Make agent experience a standard: accessibility, interaction contracts, site-exposed tools, action patterns. |
| **3. AI in our UI** | Chat, copilots and generative UI ship inside our own products. | Patterns before products: an AI UX pattern library, reference code, a security standard. |
| **4. UI in the AI** | Our product renders inside AI hosts (Claude, ChatGPT, Copilot, internal agents) through MCP Apps and gen-UI. | Templates, embedded design system integration, tool and widget contracts, CI gates for widgets. |

The goal is for the guild to set direction early, so the organization follows one coherent path instead of every team inventing its own, and so the organization keeps pace with the industry and can lead in it.

## Operating principles

Five principles guide every RFC and decision record in this area.

| Principle | What it means | Why |
| --- | --- | --- |
| **Tooling over prose** | Standards ship as lint rules, types, Nx generators and CI gates. Prose covers only what tooling cannot express. | Agents follow tooling far more reliably than docs. So do people under deadline pressure. |
| **Adapters, not winners** | Standardize our own interfaces (component catalog, tool definitions). Keep bindings to external protocols thin and swappable. | Protocols such as MCP Apps, A2UI and WebMCP change every few months. |
| **Pilot before mandate** | Each new practice runs in one team or app, is measured, and only then goes into the templates. | Avoids org-wide churn on unproven approaches. |
| **AI decisions expire** | Every AI-related decision record carries a review date, six months by default. | Keeps decisions current in a fast-moving field. |
| **Headless core, many surfaces** | Domain logic is written once in framework-agnostic libraries. Each surface is a thin adapter. | Each new surface (MCP App, gen-UI, site tools) then needs no rewrite. |

## Dimension 1: agents build

The guild makes the codebase agent-ready, so coding agents produce code that meets our standards by default. This is where the guild gets the most value today.

| Initiative | What it involves | Owner |
| --- | --- | --- |
| Agent context in every template | AGENTS.md (or equivalent) files that point to the guild’s standards, plus rules per stack: React, Angular, Nx, Node.js. Maintained like any other template file. | Template owners |
| Generators as the agent’s API | Nx generators for common tasks (new feature library, new page). A deterministic generator beats instructions, so agents use it instead of improvising. | Template owners |
| Design system served to agents | Components, props and tokens exposed to agents over MCP or similar, so agents use the design system instead of inventing markup. | Guild, with the DS team |
| MCP servers in the dev setup | Nx, Angular CLI, Storybook and Figma have shipped or tested MCP and AI integrations. The guild evaluates them and adds the useful ones to the dev setup. | Guild |
| Stricter CI gates | Types, accessibility, bundle budgets, design system usage, test coverage. More generated code means more pressure on quality gates. | Guild directs, DevOps maintains |
| Agent-executable migrations | Migration tickets carry the exact codemod or `nx migrate` command, how to verify the result, and what “done” means, so a coding agent can do the work. | Guild |
| Machine-readable decisions | Decision records carry structured front matter (status, scope, rule, enforcing tool). Agents can read them, and the guild can audit compliance automatically. | Guild |
| Evals | A small benchmark of typical tasks (add a form, add a route, use component X) run against the templates. It measures how well agents work in our stack. | AI working group |

Agent-executable migration tickets build directly on the existing migration plan: the guild still builds the codemods and issues tickets, but the tickets are now written for agents as well as people.

## Dimension 2: agents use

Accessibility is agent readability: agents read the accessibility tree, so the guild’s accessibility standard now serves two audiences and gains a second business case.

| Initiative | What it involves | Status |
| --- | --- | --- |
| Interaction contracts | Semantic HTML, real labels, roles and states, predictable forms, clear error states, no hover-only interactions, stable test IDs where needed. | Standard |
| Site-exposed tools | WebMCP and similar efforts let a page register tools for in-browser agents. Pilot in one app, with a decision record that has a review date rather than a mandate. | Pilot |
| Agent action policy | Which actions an agent may take for a user, confirmation before destructive actions, auth and audit trails. | Security owns the policy. The guild builds the frontend patterns. |

## Dimension 3: AI in our UI

Patterns come before products: the guild and UXI designers define shared AI UX patterns before teams each build their own chat box and loading states.

### AI UX pattern library

Co-owned with UXI designers. Every pattern ships in both React and Angular, built on the design system.

- Streaming responses and partial states
- Showing uncertainty
- Citations and sources
- Human-in-the-loop approval
- Undo
- Feedback
- Error and refusal states

### Reference implementation

A working AI chat and generative UI example in the React and Angular templates, wired to the organization’s AI gateway. Teams copy working code, not docs.

### Generative UI from the design system

Models compose UI from a known component catalog instead of emitting raw HTML. The catalog is described by schemas. The DS team owns the catalog. The guild builds the renderer and puts it into the templates.

### Security standard

Model output is untrusted input.

- Sanitize everything rendered from model output.
- Sandbox third-party UI in iframes.
- Handle prompt injection in rendered content.
- Keep secrets out of the client.

## Dimension 4: UI in the AI (MCP Apps, gen-UI)

Our product will increasingly run inside someone else’s AI host. It becomes a set of tools an agent calls, plus small UI moments in a conversation: a picker, a chart, a form, an approval card. The guild standardizes how teams build for this.

### Two rendering models

The organization will need both. The guild standardizes both paths so product teams don’t each pick one at random.

|  | App-rendered (MCP Apps, Apps SDK style) | Host-rendered declarative (A2UI-style gen-UI) |
| --- | --- | --- |
| What we ship | An HTML/JS bundle, run in a sandboxed iframe | A JSON description of the UI, drawn with the host’s own components |
| Brand and control | High: our components, our design system | Low: the host’s look, our structure |
| Security | Sandbox, CSP, postMessage bridge | No code runs, so safer by design |
| Best for | Rich interaction, complex visualizations | Forms, cards, lists, quick confirmations |

### What the guild builds

**MCP App template**

- An Nx generator that scaffolds an MCP server, tool definitions and a UI widget bundle.
- Build output that fits host rules: single-file or inlined assets, a CSP declaration, size budgets.
- A local host simulator in the dev setup (for example MCP Inspector or the reference hosts), so developers see what the host shows.

**Embedded design system** (the DS team builds it, the guild integrates it)

- An embedded mode: compact density, no global navigation or app chrome, small viewports.
- Support for inline, fullscreen and picture-in-picture display modes.
- Host theming: hosts pass theme information such as light or dark mode and style variables. These map onto design system tokens, so widgets look native but still recognizable.
- A declarative component catalog with schemas, so the same components can be described for host-rendered gen-UI.

**Tool and widget standards**

- Tool descriptions are UX for the model. The standard covers naming, descriptions, input schemas and error shapes.
- A clear split between what goes to the model (structured content) and what goes to the UI (display data).
- A widget–model contract: how the widget reports state back into the conversation, when it calls tools itself, and how it avoids repeating what the model already says in text.
- Conversation-native UX patterns, built with UXI: a widget is a moment in a conversation, not an app. It is designed for a quick glance, a single decision, and confirmation before any action.

**CI and quality gates for widgets**

- Contract tests for tool schemas.
- Evals that check the model picks the right tool from its description.
- Visual regression across host themes and display modes.
- Bundle-size and CSP checks.
- Security checks: no secrets in widget bundles, sanitized model-supplied content, auth through the MCP OAuth flow instead of hand-rolled tokens.

**Governance**

- Which hosts are approved, internal and external.
- Who signs off before publishing to a public app directory. Security and legal own this; the guild provides the checklist.

### Open decision: widget framework

Full React or Angular inside a small iframe widget costs a lot in bundle size. Lightweight builds or web components wrapping the design system may be the better default. This needs an RFC.

## Architecture: headless core, many surfaces

Domain logic lives once in framework-agnostic libraries, and every surface is a thin adapter on top. This is the first decision record the guild should take.

```mermaid
flowchart LR
  core["<b>Headless core</b><br/>Domain logic, written once<br/>API clients · validation and state rules · permissions<br/>Framework-agnostic Nx libraries"]
  core --> web["<b>Web app</b><br/>React or Angular, from our templates"]
  core --> mcp["<b>MCP App</b><br/>Tools plus a widget bundle for AI hosts"]
  core --> gen["<b>Gen-UI payload</b><br/>Declarative, from the DS component catalog"]
  core --> site["<b>Site tools</b><br/>WebMCP-style tools for browser agents"]
```

Nx module boundary rules enforce the split: tooling, not prose.

Without this split, every new surface is a rewrite. Nx module boundary lint rules enforce it, so the architecture is checked by tooling rather than described in a document.

## Ownership and boundaries

The guild owns standards and the frontend integration layer. Other teams keep what they already own, extended to the new surfaces.

| Who | Owns |
| --- | --- |
| **Frontend guild** | Standards, patterns, templates, CI direction, adapter libraries, the MCP App template, and frontend integration of all of these |
| **Template owners** (guild members) | The React, Angular, Nx monorepo and Node.js templates, including their agent context files |
| **Design system team** | Components, framework wrappers, tokens, adoption tracking, breaking changes, the embedded mode and the declarative component catalog |
| **DevOps** | Maintaining CI, which the guild directs |
| **Platform / AI team** | Models, AI gateway, cost, agent platform. The owning team is not yet confirmed. |
| **Security and legal** | Agent action policy, approved AI hosts, sign-off before publishing to public app directories |
| **Product teams** | Their own tools, widgets and AI features, built on the guild’s templates |
| **AI working group** (inside the guild) | Drives the AI roadmap, writes RFCs, owns the MCP App template and the tool-design standard at the start |

## Roadmap

The roadmap runs in three phases: foundations next quarter, patterns and pilots over the following 2–3 quarters, then scale.

```mermaid
flowchart LR
  p1["<b>Foundations</b> · next quarter<br/>Agent context in all templates<br/>Generators audit<br/>Stricter CI gates<br/>Agent-ready migration tickets<br/>DS access over MCP<br/>DR: headless core, Nx boundaries<br/>Tool-design standard<br/>MCP App template prototype"]
  p2["<b>Patterns and pilots</b> · 2 to 3 quarters<br/>AI UX pattern library, with UXI<br/>Gen-UI reference in both stacks<br/>Agent-readability standard<br/>Embedded DS mode, host theming<br/>MCP App pilot with one team<br/>CI gates for widgets<br/>First template evals"]
  p3["<b>Scale</b> · beyond<br/>WebMCP pilot in one app<br/>Agents run routine migrations<br/>One capability on every surface<br/>Host approval process<br/>Internal app directory<br/>Guild docs served to agents"]
  p1 --> p2 --> p3
```

Each phase pilots first; what works moves into the templates.

Foundations come first because they help every team right away and need no external protocol to settle. Pilots in phase two decide what goes into the templates in phase three.

## Asks and next steps

The first step is an AI working group and three RFCs, brought to the next biweekly meeting.

### Asks to guild members

1. **Join the AI working group.** 3–4 people spend part of their guild day on this work and bring RFCs to every biweekly meeting.
2. **Bring the first RFCs:** headless core and Nx boundaries, the tool-design standard, and the widget framework.
3. **Volunteer a pilot.** One product team for an MCP App, and one for agent-ready templates.
4. **Designers: co-own the patterns.** The AI UX pattern library is a joint product of UXI and engineering.

### Next steps for the guild lead

- [ ] Name owners and backups for every template and doc
- [ ] Set up the Jira support space
- [ ] Introduce versioning and changelogs for templates
- [ ] Propose the RFC → decision record flow to the guild
- [ ] Form the AI working group
- [ ] Confirm which team owns models and the AI gateway
- [ ] Check the current status of MCP Apps, A2UI and WebMCP before the first AI decision records
- [ ] Give the direction talk to guild members

## Open questions and risks

### Open questions

- Which team owns models, the AI gateway and AI cost?
- What is the default framework for MCP App widgets: full React or Angular, lightweight builds, or design system web components?
- Which AI hosts, internal and external, are approved?
- What are the current specs and host support for MCP Apps, A2UI and WebMCP? These were moving fast as of mid-2026 and must be checked before any decision record.
- Which product teams will pilot the MCP App and the agent-ready templates?

### Risks

| Risk | Mitigation |
| --- | --- |
| Protocol churn makes early decisions obsolete | Adapters, not winners. Review dates on every AI decision record. |
| Two frameworks double the work | Keep framework-agnostic concerns (CI, Node.js, Nx structure, tokens, standards) shared. Separate React and Angular template owners for the rest. |
| Guild time is limited to one day a week | A small AI working group, a few roadmap goals per quarter, and pilots before mandates. |
| Standards are ignored under deadline pressure | Tooling over prose: enforce through generators, lint rules and CI gates. |
| Security exposure from rendering model output and from third-party hosts | Security standard for model output, CSP and sandbox checks in CI, Security and legal sign-off on hosts. |
| Migrations stall across teams | Codemods and Nx migrations built by the guild, agent-executable tickets, step-by-step rollout. |

## Glossary

| Term | Meaning |
| --- | --- |
| A2UI | A declarative gen-UI approach: the agent sends a JSON description of UI, and the host draws it with its own components. |
| AGENTS.md | A file in a repo that gives coding agents context: conventions, commands, where standards live. |
| Codemod | A script that rewrites code automatically, used for migrations. |
| Decision record (DR) | The published, official record of an accepted RFC: status, owner, date, scope, enforcing tool. |
| Gen-UI | Generative UI: a model composes the UI from known components at runtime. |
| Headless core | Domain logic, API clients and rules in framework-agnostic libraries, with no UI. |
| MCP | Model Context Protocol: a standard way for AI hosts to connect to tools and data. |
| MCP Apps | An MCP extension that lets a tool return interactive UI, rendered in a sandboxed iframe inside the AI host. |
| RFC | Request for comments: a proposal brought to the guild for discussion and decision. |
| UAX | The user and agent experience of our apps. |
| WebMCP | A proposal that lets a web page register tools that in-browser agents can call. |
