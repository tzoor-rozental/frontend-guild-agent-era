# Conversation transcript

The full conversation that produced this repo: the user's messages and Claude's replies, in order. Tool calls and internal reasoning are left out; where Claude worked with tools, a short note says what it did.

---

## User

what is a frontend guild in enterprise orgs?

---

## Claude

A **frontend guild** is a group of engineers from different teams who share an interest in frontend work. They meet regularly to coordinate standards, share knowledge, and make cross-cutting frontend decisions. Membership is usually voluntary, and it doesn't replace anyone's reporting line.

#### Where the term comes from

The idea became widely known through **Spotify's "squads, tribes, chapters, guilds" model** (around 2012):

- **Squad:** a small cross-functional product team (frontend, backend, design, PM).
- **Chapter:** people with the same skill inside one tribe, often with a shared line manager.
- **Guild:** a looser community of interest that spans the whole company. Anyone can join.

In practice, many enterprises now say "guild" for any cross-team community of practice, whether or not they follow the Spotify model.

#### Why it exists

In a large org, frontend engineers are spread across dozens of product teams. Without coordination you get:

- 5 different state-management libraries
- 3 button components that look almost the same
- inconsistent accessibility, performance and testing practices
- the same problems solved over and over in different places

The guild is the horizontal layer that pulls this back together.

#### What it typically does

| Area | Examples |
|---|---|
| **Standards** | Linting/formatting configs, TypeScript strictness, code review guidelines, folder conventions |
| **Tech decisions** | Framework choice, build tooling (Vite, Turbopack), monorepo strategy, micro-frontends or not, RFC/ADR process |
| **Shared assets** | Design system and component library (often with a design-system team), shared hooks/utils, starter templates |
| **Quality** | Accessibility baselines, Core Web Vitals budgets, browser support matrix, testing strategy |
| **Knowledge sharing** | Demos, lightning talks, brown-bag sessions, internal newsletters, a Slack channel |
| **Onboarding & growth** | Frontend onboarding docs, mentoring, career-ladder input for frontend skills |
| **Migrations** | Coordinating upgrades (React major versions, moving off a legacy framework) across teams |

#### How it usually runs

- **Cadence:** a meeting every week or two, plus async discussion in Slack or Teams.
- **Leadership:** one or more volunteer leads or facilitators, often staff or principal engineers. Sometimes a rotating chair.
- **Decision-making:** usually an RFC process. Someone proposes a change, the guild discusses it, and it gets adopted as a recommendation or a standard.
- **Time allocation:** in healthier orgs, members get explicit time for guild work (for example 10%). Elsewhere it's "on top of your day job."

#### Guild vs. platform team

These two often get confused:

- A **guild** is a *community*. It's voluntary, has influence rather than authority, and owns no backlog or roadmap of its own.
- A **frontend platform / design-system team** is a *real team*. It's staffed and funded, and it owns and maintains shared infrastructure and libraries.

A common setup is for the guild to decide what's needed, while the platform team builds and maintains it.

#### Common failure modes

- **No authority:** it makes recommendations that product teams ignore under deadline pressure.
- **No time:** members are fully booked on product work, so guild work happens late or not at all.
- **Talk shop:** meetings turn into status updates or debates and produce no decisions.
- **Ivory tower:** it's dominated by a few senior people and becomes gatekeeping instead of enabling.
- **Fading out:** strong early enthusiasm, then attendance drops after a few months.

What makes it work: leadership backing, a clear charter, a lightweight but real decision process (RFCs/ADRs), concrete deliverables like shared configs and templates, and time allocated in sprint planning.

If you're thinking about starting or joining one, I can draft a charter or an RFC template.

---

## User

I was recently chosen to lead the frontend guild in my organization. we run guilds as a mix of community and platform. we get a day  a week for guild work. we meet every two weeks to coordinate. we include engineers and uxi designers, we set standards and quality, make tech decisions, manage shared project templates and ci jobs for nodejs, nx monorepo, react and angular, manage design system integration in partnership with the design system team, share knowledge in meetings, manage docs, study materials and workshops, and maintain code migrations. we publish official documents that share our decisions.

---

## Claude

Congrats. That's a well-resourced guild: a day a week, a regular meeting, designers in the room, and real ownership of templates and CI. That puts you well ahead of the "volunteer talk shop" model. It also means you're running a small platform team with a rotating, part-time staff, which brings its own problems.

#### What your setup implies

**1. You own production-grade things with part-time people.** Shared templates and CI jobs for Node, Nx, React and Angular are things other teams depend on every day. When a CI job breaks, someone needs to respond quickly, and "whoever has their guild day on Thursday" isn't an answer. Settle these early:
- A named owner (and a backup) for each asset: each template, each CI job, the docs site.
- A support path: one channel, a triage rotation, and what "urgent" means.
- Versioning and changelogs for templates and CI, so teams can upgrade on purpose instead of being surprised.

**2. Your decisions only matter if they're legible and enforced.** Since you publish official documents, the decision process is your most important product:
- A lightweight **RFC → decision record** flow: proposal, a comment window, the biweekly meeting decides, then publish.
- Give each decision a status (proposed / accepted / deprecated / superseded), an owner, a date, and its scope (all apps, new apps only, React only, and so on).
- Wherever possible, **put standards into tooling** instead of prose: shared ESLint/TS configs, Nx generators, CI checks, lint rules for the design system. A rule that only lives in a doc gets ignored.

**3. Two frameworks means double the surface area.** React and Angular will want different answers on nearly everything: state, testing, design-system bindings, migration timelines. Decide clearly what's framework-agnostic (CI, Node, Nx structure, a11y, performance budgets, tokens) and what's per-framework. If the guild is big enough, consider a sub-lead per framework.

**4. The design system partnership needs a clear boundary.** Write down who owns what: tokens, components, framework wrappers, adoption tracking, and who decides on breaking changes. Including UXI designers is a real strength here, so use the guild as the place where design and engineering negotiate component and token changes.

**5. Migrations are where guilds burn out.** Treat each one like a project: an owner, a scope, a codemod or Nx migration where possible, a tracking board showing adoption per repo, and an end date. Keep the number running at once small.

#### First 60–90 days as a new lead

1. **Inventory:** list every asset, decision, doc and migration in flight. Mark each as owned or orphaned, and current or stale.
2. **Listen:** do short 1:1s with members, the design system team, a few consuming team leads, and your sponsor. Ask what's painful and what they'd stop doing.
3. **Write or refresh the charter:** mission, scope (and what's explicitly *out* of scope), membership, decision process, ownership model, and how the guild-day time gets used.
4. **Fix the operating rhythm:** a fixed meeting agenda (decisions → updates → demos), an RFC queue, and a quarterly roadmap with 3–5 goals.
5. **Pick one visible win:** for example, a template upgrade or a long-promised decision. That builds credibility for the harder work.
6. **Track a few metrics:** template/CI adoption, design system adoption, migration progress, time to set up a new project, CI duration. Bring them to leadership every quarter, since that's what keeps your guild day protected.

#### Things I can draft for you

- Guild **charter**
- **RFC** and **decision-record** templates
- An **ownership matrix** (RACI) for templates, CI, docs, the design system and migrations
- A **biweekly meeting agenda** template
- A **90-day plan** or a quarterly roadmap
- A **migration playbook**

Which would help most? Or tell me what's on fire right now.

---

## User

1. we direct CI development, devops maintain CI, I'll name template and docs owners and backups.
we dont own anything that requires urgent response, I did however wanted to open a jira support space for tickets as is the custom in the organization.
I plan to introduce versioning and changelogs. 
I'll suggest the RFC -> DR flow.
if we write any rules as prose, it will only be what can't be made as tooling.
there will be template owners of react and angular as well as nx monorepo and node js.
the DS team builds components, framework wrappers, tokens, adoption tracking and they decide on breaking changes, while the guild integrates the design system in the templates and CI.
Regarding migrations, I want the guild to build codemods or nx migrations and gradually issue tickets to teams to run them, thereby pushing adoption of standards and raising the floor.
the bigger issue is looking forward at the changes happening in the AI-UI and UAX spaces and figuring the role of the guild there. the way I see it, we need to set the tooling and standards for the new agent centric world to direct the organization in the best direction to stay in line and even lead in the Industry.

---

## Claude

Your plan sounds solid. Directing CI while devops maintains it, a Jira support space, owners per template, and codemods pushed out through tickets are all sensible, so I'll move on to the bigger question.

#### The frame: three ways agents change frontend work

It helps to separate these, because each needs different standards, owners and tools:

1. **Agents that build the UI:** coding agents writing and changing your frontend code.
2. **Agents that use the UI:** agents operating your apps on a user's behalf, the agent-experience side of UAX.
3. **AI inside the UI:** chat, copilots, and generative UI that your apps ship to users.

The guild fits naturally in all three, because each one comes down to standards, templates, tooling and the design system integration you already own.

#### 1. Agents that build: make the codebase agent-ready

This is where you can have the most impact today. It's also where your principle of putting rules into tooling rather than prose matters most. Agents follow lint rules, types, generators and CI gates far more reliably than they follow docs.

- **Agent context in every template:** `AGENTS.md` (or similar) files that point to the guild's standards, plus per-framework rules for React, Angular, Nx and Node. Template owners maintain them like any other template file.
- **Generators as the agent's API:** if an Nx generator exists for "new feature lib" or "new page," agents will use it instead of improvising. A deterministic generator beats a paragraph of instructions.
- **MCP servers in the dev setup:** Nx, Angular CLI, Storybook and Figma have all shipped or experimented with MCP/AI integrations. Agree with the DS team on an MCP (or similar) endpoint for components, props and tokens, so agents use the design system instead of inventing markup.
- **Stricter CI gates:** more generated code means more pressure on quality gates. Check types, a11y, bundle budgets, design-system usage and test coverage.
- **Agent-friendly migrations:** write tickets so a coding agent can do the work. Include the exact codemod or `nx migrate` command, how to verify the result, and what "done" means. That fits neatly with your floor-raising strategy.
- **Machine-readable decision records:** if decision records have structured front matter (status, scope, rule, enforcing tool), agents can read them and you can audit compliance automatically.
- **Evals:** a small benchmark of typical tasks (add a form, add a route, use component X) run against the templates. You get a measurable "how well do agents work in our stack" number, which is persuasive to leadership.

#### 2. Agents that use: agent experience as a standard

More traffic will come from agents driving browsers or calling site-exposed tools.

- **Accessibility is agent readability.** Agents read the accessibility tree. Semantic HTML, proper labels, roles and states now serve two audiences. That gives your a11y standards a second business case.
- **Stable, meaningful interaction contracts:** predictable forms, no interactions that only work on hover, clear error states, and stable test IDs where needed.
- **Site-exposed tools:** WebMCP lets a page register tools for in-browser agents, and there are similar efforts. Run a pilot in one app and write a decision record with a review date rather than a mandate.
- **Policy questions, with security:** which actions an agent may take for a user, confirmation for destructive actions, auth and audit trails. The guild defines the frontend patterns. Security owns the policy.

#### 3. AI inside the UI: patterns and generative UI

This is where your UXI designers matter most.

- **AI UX pattern library, built with design:** streaming responses, loading and partial states, showing uncertainty, citations and sources, human-in-the-loop approval, undo, feedback, and error or refusal states. Each pattern ships in both React and Angular.
- **Generative UI from the design system:** the industry is moving toward models assembling UI from a known component catalog (MCP Apps, A2UI, AG-UI and similar efforts). The scalable approach is to expose design system components as a **schema-described catalog** that agents compose, rather than letting models emit raw HTML. The DS team owns the catalog. The guild builds the renderer and puts it in the templates.
- **Security standards:** treat model output as untrusted input. That means sanitizing, sandboxing third-party UI (iframes), handling prompt injection in rendered content, and keeping secrets out of the client.
- **Reference implementation:** a working AI chat and generative UI example in the React and Angular templates, wired to the org's AI gateway. Teams copy working code, not docs.

#### How the guild should operate in this area

- **Pick adapters, not winners.** Protocols in this space change every few months. Standardize on internal interfaces (your component catalog, your tool definitions) and keep protocol bindings thin and swappable.
- **Give AI decisions review dates.** Every AI-related decision record gets a re-evaluation date, 6 months by default.
- **Pilot before you mandate.** Run each one in a single team or app, measure it, then put it into the templates.
- **Draw clear boundaries:** a platform or AI team owns models, gateways and cost. Security owns policy. The DS team owns the catalog. The guild owns frontend integration, patterns, templates and CI.
- **Consider an AI working group** inside the guild: 3–4 people who spend part of their guild day here and bring RFCs to the biweekly meeting.

#### A possible sequence

| Horizon | Focus |
|---|---|
| **Next quarter** | Agent context in all templates, DS MCP access with the DS team, generators audit, CI gates, agent-executable migration tickets |
| **2–3 quarters** | AI UX pattern library with UXI, generative UI reference implementation in both frameworks, an agent-readability standard (a11y plus interaction contracts), first evals |
| **Beyond** | A pilot of site-exposed tools, agents running routine migrations from tickets, guild docs served to agents through MCP or `llms.txt` |

My knowledge runs to mid-2026, and the protocol landscape (WebMCP, MCP Apps, A2UI and others) moves fast, so check their current status before writing it into decision records.

I can turn this into a **guild AI strategy RFC** or a one-page position paper for leadership. Want one of those?

---

## User

you should also consider, UI in the AI, as in mcp-apps and gen-ui.

---

## Claude

Agreed, and it's a separate dimension from what I covered. Earlier I described AI inside *your* apps. MCP Apps and gen-UI are the reverse: **your UI rendered inside someone else's AI host**, such as Claude, ChatGPT, Copilot, VS Code or an internal agent platform. That's arguably the bigger change, because it moves where users meet your product.

#### 4. UI in the AI: your product as tools plus embeddable UI

In this model your "app" stops being a destination. It becomes a set of **tools** that the agent calls, plus **small UI surfaces** that appear in the conversation when text isn't enough: a seat picker, a chart, a form, an approval card.

There are two main rendering models, and they pull in opposite directions:

| | **App-rendered** (MCP Apps, Apps SDK style) | **Host-rendered declarative** (A2UI style gen-UI) |
|---|---|---|
| What you ship | An HTML/JS bundle, run in a sandboxed iframe | A JSON description of UI, rendered with the host's own components |
| Brand and control | High: your components, your design system | Low: the host's look, your structure |
| Security | Sandbox, CSP, postMessage bridge | No code runs, so safer by design |
| Fits | Rich interaction, complex visualizations | Forms, cards, lists, quick confirmations |

You'll likely need both, so the guild should standardize both paths.

#### What the guild should own here

**Architecture: a headless core with many surfaces**
This is the most important principle to set early. Keep domain logic and API access in framework-agnostic libraries, and treat each surface as a thin adapter:
- the web app (React or Angular)
- an MCP server with tools and app widgets
- declarative gen-UI payloads
- site-exposed tools (WebMCP)

Nx is well suited to this. It can enforce those boundaries with module boundary lint rules, so the structure is checked by tooling instead of described in a doc.

**Templates and generators**
- An **MCP App template**: an Nx generator that scaffolds an MCP server, tool definitions and a UI widget bundle, with build output that fits the hosts' rules (single-file or inlined assets, a CSP declaration, size budgets).
- Choosing a framework for widgets needs a decision record. Full Angular or React inside a small iframe widget costs a lot in bundle size. Lightweight builds or web components wrapping the design system may be the better default.
- A local **host simulator** in the dev setup (for example MCP Inspector or the reference hosts) so developers can see their widget as an agent host shows it.

**Design system in foreign hosts** (the DS team builds it, the guild integrates it)
- An **embedded mode**: compact density, no global navigation or chrome, small viewports, and inline, fullscreen and picture-in-picture display modes.
- **Host theming:** hosts pass theme information such as light or dark mode and style variables. Map those onto design system tokens so widgets look native but still recognizable.
- A **declarative component catalog** with schemas, so the same components can be described for host-rendered gen-UI.

**Tool and widget standards**
- **Tool descriptions are UX for the model.** Standardize naming, descriptions, input schemas, error shapes, and what goes to the model versus what goes to the UI (structured content versus display data).
- **Widget–model contract:** how the widget reports state back into the conversation, when it calls tools itself, and avoiding duplicating what the model already says in text.
- **Conversation-native UX patterns, built with UXI:** a widget is a moment in a conversation, not an app. Design it for a quick glance, a single decision, and a confirmation before any action.

**CI and quality gates**
- Contract tests for tool schemas, and evals that check the model picks the right tool from its description.
- Visual regression across host themes and display modes.
- Bundle-size and CSP checks for widgets.
- Security checks: no secrets in widget bundles, sanitized model-supplied content, auth through the MCP OAuth flow instead of hand-rolled tokens.

**Governance**
- Which hosts are approved, internal and external, and who signs off before publishing to a public app directory. Security and legal should own that, with the guild providing the checklist.
- **Ownership:** product teams own their tools and widgets. The guild owns the template, adapter libraries, standards and CI. The DS team owns embedded components and the catalog.

#### Updated sequence

| Horizon | Added focus |
|---|---|
| **Next quarter** | A decision record on headless-core architecture and Nx boundaries, a tool-design standard, an MCP App template prototype with a host simulator |
| **2–3 quarters** | Embedded design system mode and host theming with the DS team, a pilot MCP App with one product team, CI gates for widgets, a declarative catalog spike |
| **Beyond** | One capability shipped across web, MCP App and gen-UI from a shared core, a host approval process, internal app directory |

This fits the guild's existing remit well. It's templates, CI, design system integration and standards, aimed at a new surface. Your AI working group could start by owning the MCP App template and the tool-design standard.

As before, MCP Apps, the Apps SDK and A2UI were moving quickly as of my mid-2026 knowledge, so check their current specs and host support before turning this into decision records.

Should I draft this as a **guild AI strategy RFC** covering all four dimensions, ready to bring to your first meeting or to leadership?

---

## User

yes, make it fit a 10 minute talk i can give the members, it can be dense

_[Claude created the slide deck.]_

---

## Claude

The deck is created. I'm writing the look and the cover now, then the remaining slides three at a time.

---

## Claude

The cover is up at https://claude.ai/artifact/7jnuwqwtB4MED2E2nEmvNa. Next are the four dimensions, the principles, and the "agents build" slide.

---

## Claude

Ten of the twelve slides are done. The last two are the roadmap and the closing ask.

---

## Claude

I've made the deck. It's 12 slides, sized for about 50 seconds each, and every slide has speaker notes you can talk from: **https://claude.ai/artifact/7jnuwqwtB4MED2E2nEmvNa**

The talk runs in this order:

1. **Cover**: Frontend in the agent era
2. **The shift**: four ways agents change frontend work (build, use, AI in UI, UI in AI)
3. **Five principles**: tooling over prose, adapters not winners, pilot before mandate, AI decisions expire, headless core with many surfaces
4. **Agents build**: making the codebase agent-ready, plus an eval suite to measure it
5. **Agents use**: "accessibility is agent readability," interaction contracts, a WebMCP pilot, an action policy
6. **AI in our UI**: the AI UX pattern library with UXI, a reference implementation, a security standard
7. **UI in the AI**: MCP Apps vs. A2UI-style gen-UI, compared side by side
8. **What the guild builds for it**: MCP App template, embedded design system, tool and widget contracts, CI gates, plus the open widget-framework decision
9. **Architecture**: a diagram of the headless core feeding four surfaces
10. **Who owns what**: guild, DS team, DevOps, platform/AI team, security, product teams
11. **Roadmap**: three horizons
12. **The ask**: AI working group, first RFCs, pilot teams, designers co-owning the patterns

**To fill in before you present:**
- Your name and the date on the cover.
- The date of your next meeting on the last slide.
- **Platform / AI team [confirm owner]** on slide 10. That's my guess at who owns models and the AI gateway, so put in the real team.

**Two things to know:**
- I didn't look at how the slides render. The ones most likely to have spacing or overflow problems are slide 8 (four cards plus a bottom strip) and slide 11 (three columns of lists). Please flip through those two.
- The notes for slide 7 remind you to check the current status of MCP Apps, A2UI and WebMCP before any of this becomes a decision record, because those specs move fast and my knowledge stops at mid-2026.

You can export it to PowerPoint or PDF from **Share › Export**.

---

## User

I also want a fully detailed report of everything we landed on

_[Claude created the report doc.]_

---

## Claude

The outline is up: [Frontend guild: direction for the agent era](https://claude.ai/artifact/17EWwrs3KNKgNjZPdKKJVx). Writing the executive summary now.

---

## Claude

Writing the current operating model and the operational decisions now.

---

## Claude

Next: the four dimensions and the operating principles.

---

## Claude

Now the first dimension: agents build.

---

## Claude

Next: AI in our UI.

---

## Claude

Now the biggest section: UI in the AI.

---

## Claude

Next: ownership, asks, and open questions. The two diagrams come last.

---

## Claude

Writing the architecture diagram now.

---

## Claude

Last part: the roadmap drawing.

---

## Claude

I wrote the full report as a doc: [Frontend guild: direction for the agent era](https://claude.ai/artifact/17EWwrs3KNKgNjZPdKKJVx). It covers everything we agreed on in this conversation, in 15 sections with an architecture diagram and a roadmap diagram. You can edit it directly or leave comments for me to revise. I checked both diagrams and they render cleanly.

Things to check before you share it:
- **Platform / AI team:** the doc says the team that owns models and the AI gateway isn't confirmed yet. It's listed as an open question and a next step.
- **MCP Apps, A2UI and WebMCP:** the doc says their current status needs checking before the first AI decision records, since my knowledge stops at mid-2026.
- **The RFC → decision record flow:** I wrote it out as five steps. The comment window and the statuses are my suggestion, so adjust them to how your guild works.

---

## User

put it all on github along with this whole conversation in a public repo
