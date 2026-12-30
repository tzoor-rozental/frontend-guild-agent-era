# Frontend guild in the agent era

Direction for an enterprise frontend guild as agents change how frontend work is built, used and delivered. It was worked out in a conversation with Claude, in December 2026.

## What's here

| File | What it is |
| --- | --- |
| [report.md](report.md) | The full report: everything agreed on, from current guild operations to the four dimensions of the agent shift, architecture, ownership, roadmap, risks and a glossary. |
| [deck/index.html](deck/index.html) | A 12-slide, 10-minute talk for guild members. Open it in a browser to view the slides. |
| [deck/speaker-notes.md](deck/speaker-notes.md) | Speaker notes for each slide. |
| [deck/source/](deck/source/) | The slide source: one HTML file per slide, shared CSS, and the deck index. |
| [transcript.md](transcript.md) | The full conversation that produced all of this. |

## The short version

Agents change frontend work in four ways:

1. **Agents build:** coding agents write our code, so the codebase must be agent-ready.
2. **Agents use:** agents operate our apps, so accessibility becomes agent readability.
3. **AI in our UI:** chat, copilots and gen-UI ship in our products, so patterns come before products.
4. **UI in the AI:** our product renders inside AI hosts through MCP Apps and gen-UI, so the guild provides templates, an embedded design system, tool contracts and CI gates.

The central architectural decision is **headless core, many surfaces**: domain logic written once, with every surface a thin adapter, enforced by Nx module boundaries.

## Notes

- The protocol landscape (MCP Apps, A2UI, WebMCP) moves fast. Statements about it reflect knowledge up to mid-2026, so check current specs before acting on them.
- Links to claude.ai in the transcript point to the private originals and won't open for other people.
