# Generative UI and the agent protocols

Generative UI is when the agent decides, at run time, what interface to show. It is a spectrum: more freedom gives more flexible answers and less control over brand, accessibility and safety.

| Approach | How it works | Use when | Trade-off |
| --- | --- | --- | --- |
| **Controlled** | Each tool call maps to a fixed, designed component (a tool returns flight data, the app renders the flight card) | Known, repeated answer types; brand-critical surfaces | Only as flexible as the components you designed |
| **Declarative** | The agent composes a layout from an approved component catalogue, sent as data (for example A2UI JSON) and rendered by the app's own components | Varied answers that must still look and behave like the product | Layout varies between runs; slower than controlled |
| **Open-ended** | The agent writes UI code (HTML, React) that runs in a sandbox | Prototyping, one-off visualisations, internal tools | Least consistent; needs sandboxing; hard to make accessible |

**Default to controlled for core flows, declarative for answers with many shapes, open-ended only for exploration.**

## The protocols, one line each

| Protocol | Connects | What it means for design |
| --- | --- | --- |
| MCP (Model Context Protocol) | Agents to tools and data; can also return small embedded apps (MCP apps) | Every connector is a permission to design: scope, consent, revoke |
| A2A (Agent to Agent) | Agents to other agents | Hand-offs and responsibility must be visible (Orchestrate family) |
| AG-UI (Agent User Interaction) | An agent backend to any front end (web, Slack, mobile) through a standard event stream | The same agent can appear in many surfaces; design states once, render per surface |
| A2UI | Declarative UI the agent sends to the app, rendered from a locked catalogue | Design the catalogue: components, variants, states and which data each accepts |

## Designing for declarative generative UI

1. Define the catalogue: the components the agent may use, each with variants and states.
2. Write each component's contract: what data it takes, the minimum and maximum content, empty and error states.
3. Give the agent composition rules (what goes first, how many cards, when to use a table).
4. Test with the agent across many prompts and review layouts in bulk, as you would review a template system.
5. Keep approval, payment and destructive actions in controlled components, never generated.
