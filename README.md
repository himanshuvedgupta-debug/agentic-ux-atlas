# Agentic UX Atlas

A free Claude skill for designing AI products people trust. It covers all 290 patterns from the four main AI UX libraries, merged into one atlas of 233 entries in 16 families. It picks the patterns your product needs from how your agent is built and what it could break.

Made by [Nervure Partners](https://www.nervurepartners.com/agentic-ux-patterns/), a product design and AI studio.

## What it does

- **Design**: describe your AI feature. It profiles the agent (job, autonomy, reach, worst mistake), picks patterns by the failure each prevents, and specifies every screen state, from thinking and needs approval to failed and stopped.
- **Review**: give it a screenshot, Figma frame, URL or code. It runs a 12-check agentic UX review and returns fixes in order of risk.
- **Build**: writes the UI in your project's own design system (Claude Code), builds frames in Figma (through the Figma MCP server), or writes a ready prompt for Figma Make, Lovable, v0 or Bolt.
- **Explain**: ask what any AI UX pattern is and get a plain answer with a sector example.

## What's inside

| | |
| --- | --- |
| 16 pattern families | Start, Ask, Tune, Transform, Show, Delegate, Approve, Show the work, Ground, Recover, Remember, Identify, Orchestrate, Cost and speed, Commerce, Collaborate and voice |
| Build-to-UX map | 22 engineering patterns (planning, tool use, RAG, memory, multi-agent and more) mapped to the UX each one requires |
| Autonomy levels | Advisor, Co-pilot, Autopilot, Fleet, and the patterns each level needs |
| State model | 14 states every agent screen should handle |
| Sector playbooks | Healthcare, fintech, ecommerce, SaaS, edtech, logistics, construction and property, legal, HR, media |
| Generative UI | Controlled, declarative and open-ended UI; MCP, A2A, AG-UI and A2UI explained for designers |
| Templates | Screen spec, review report, Figma Make prompt |

## Install

**Claude Code** (all projects):

```bash
git clone https://github.com/himanshuvedgupta-debug/agentic-ux-atlas ~/.claude/skills/agentic-ux-atlas
```

Or for one project, clone it into `.claude/skills/agentic-ux-atlas` inside that project.

**Claude app (claude.ai or desktop)**: download this repository as a ZIP (Code → Download ZIP), then in Claude open Settings → Capabilities → Skills, and upload it.

**Figma**: Figma Make can't load skills. Either use Claude Code or Claude Desktop with the Figma MCP server, so Claude reads your file and builds frames with your components; or ask the skill for a Figma Make prompt and paste it into Make.

## Try it

- "Design the approval flow for an agent that pays supplier invoices."
- "Review this screenshot of our AI assistant."
- "Which patterns does a healthcare scribe need?"
- "Write a Figma Make prompt for a research agent's results screen."

## Credits

Pattern names come from [Agentic UX Patterns](https://agenticuxpatterns.com/overview) by Dustin Kirk, [AI UX Playground](https://aiuxplayground.com/patterns), [Shape of AI](https://www.shapeof.ai/) by Emily Campbell, and [AI UX Patterns](https://www.aiuxpatterns.com/patterns.html). Sector examples take their lead from [Koru UX](https://www.koruux.com/ai-patterns-for-ui-design/). All descriptions here are written fresh. See [SOURCES.md](SOURCES.md).

## License

MIT. Need your AI product's UX reviewed or built? [Talk to Nervure](https://www.nervurepartners.com/contact/).
