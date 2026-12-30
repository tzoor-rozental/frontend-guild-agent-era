# Speaker notes

## 1. Frontend in the agent era

Ten minutes, one message: the agent shift is landing on exactly the things this guild already owns — templates, CI, standards and design system integration. If we set the direction now, the organization follows a coherent path instead of every team inventing its own. I’ll cover four dimensions of the shift, five principles for how we play, what we build in each area, who owns what, and a roadmap. I’ll end with what I need from you.

## 2. Four ways agents change frontend work

Four distinct things are happening, and it’s worth separating them because each needs different standards and owners. One: agents build — coding agents write our code. Two: agents use — they operate our apps for users. Three: AI in our UI — chat, copilots, generative UI in our products. Four, the one most people miss: UI in the AI — our product rendered inside someone else’s AI host. That last one changes where users meet us. The good news: every one of these lands on templates, CI, standards and design system integration. That’s our remit.

## 3. Five operating principles

Five principles that guide every RFC in this space. Tooling over prose — we already agreed this; with agents it matters even more, because agents obey lint rules and generators far more reliably than docs. Adapters, not winners — MCP Apps, A2UI, WebMCP are all moving; we standardize our own interfaces and keep the bindings thin. Pilot before mandate. AI decisions expire — every decision record here gets a review date. And headless core, many surfaces — the architectural principle I’ll come back to.

## 4. Make our codebase agent-ready

This is where we get the most value today. Every template ships agent context, maintained by its owner like any other file. Generators become the agent’s API — if a generator exists, agents use it. With the DS team, we serve components and tokens to agents so they don’t invent markup. CI gates get stricter, because volume goes up. Our migration tickets — which we already planned — get written so an agent can execute them. Decision records get structured front matter. And we measure: a small eval suite tells us, and leadership, how well agents work in our stack.

## 5. Agent experience is a standard

More and more traffic will be agents driving our apps. The key insight: agents read the accessibility tree. So everything we already demand for accessibility — semantic HTML, labels, roles, states — now serves two audiences. That’s a second business case for a11y. On top: interaction contracts as a standard, a pilot of site-exposed tools like WebMCP in one app, and an agent action policy where Security owns the rules and we own the frontend patterns, like confirmations and audit hooks.

## 6. Patterns before products

When we ship AI inside our own products, the risk is every team inventing its own chat box and its own way to show a loading model. So patterns come first, co-owned with our UXI designers: streaming, uncertainty, citations, approval, undo, feedback, error and refusal states — in both frameworks. Then a reference implementation in the templates, because teams copy working code. And a security standard: model output is untrusted input, full stop.

## 7. Our product, inside someone else’s AI

This is the dimension that changes distribution. Our product stops being only a destination; it becomes tools an agent calls, plus small UI moments in the conversation — a picker, a chart, an approval card. There are two rendering models. App-rendered, like MCP Apps: we ship our own bundle in a sandboxed iframe; high brand control, more security surface. Host-rendered, like A2UI: we send a declarative description and the host draws it; low control, safe by design. We’ll need both. Note: these specs and host support move fast — we verify current status before any decision record.

## 8. What the guild builds for it

Concretely, four things. An MCP App template — an Nx generator that scaffolds the server, tools and widget, already compliant with host constraints, with a local simulator so devs see what the host sees. An embedded mode of the design system, built by the DS team and integrated by us. A tool and widget contract standard — tool descriptions are effectively UX for the model. And CI gates for widgets. One open decision I want an RFC on: which framework widgets use. Full Angular in a small iframe is heavy.

## 9. Headless core, many surfaces

This is the single most important architectural decision for the next year. Keep domain logic — API clients, validation, rules, permissions — in framework-agnostic libraries. Every surface is then a thin adapter: the web app, an MCP App, a gen-UI payload, site tools for browser agents. If we don’t do this, every new surface is a rewrite. Nx gives us module boundary rules, so we enforce it in tooling. I’d like this as our first decision record.

## 10. Clear boundaries, no gaps

Same model we use today, extended. We set standards and build the integration layer. The DS team owns components, tokens, and now the embedded mode and declarative catalog. DevOps maintains CI, we direct it. A platform or AI team owns models, gateway and cost — I still need to confirm who that is here. Security and legal own policy and host approval. Product teams own their own tools and widgets, built on our templates.

## 11. Three horizons

Next quarter is foundations: agent context in every template, CI gates, migration tickets agents can run, DS access over MCP, the headless-core decision record and the tool-design standard with an MCP App prototype. Two to three quarters: patterns and pilots — the AI UX library with UXI, gen-UI reference code, the agent-readability standard, embedded DS mode, one real MCP App pilot, first evals. Beyond that: scale — WebMCP, agents running migrations, one capability on every surface, host approval, and our own docs served to agents.

## 12. What I need from you

Four asks. First, I want an AI working group of three or four people spending part of their guild day on this — talk to me after. Second, the first three RFCs: headless core, tool design, widget framework. Third, I need two pilot teams. Fourth, to our designers: the AI UX patterns are yours as much as ours. Next meeting we put the first RFCs on the table. Questions?
