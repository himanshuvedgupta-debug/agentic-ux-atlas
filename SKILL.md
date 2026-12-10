---
name: agentic-ux-atlas
description: Designs and reviews AI-first and agentic product interfaces using one atlas that covers all 290 patterns in four public libraries (Agentic UX Patterns, AI UX Playground, Shape of AI, AI UX Patterns), merged into 233 entries in 16 families, mapped to how the agent is built, with worked examples for 10 sectors. Use when someone is designing, prototyping, building or reviewing a screen for an AI agent, co-pilot, assistant, chatbot or generative feature; asks which AI UX or agentic UX pattern to use; wants an AI feature to feel trustworthy, controllable or less like "a chatbot with buttons"; needs approval flows, autonomy levels, citations, memory controls, cost displays or error states for AI; or wants a Figma Make, Lovable or v0 prompt for an AI interface. Works in Claude Code (writes UI in the project's own design system), in Claude with the Figma MCP server (writes to the canvas), and in the Claude app (specs, reviews, prompts).
license: MIT
metadata:
  author: Nervure Partners
  site: https://www.nervurepartners.com/agentic-ux-patterns/
  repo: https://github.com/himanshuvedgupta-debug/agentic-ux-atlas
  version: 1.0.0
---

# Agentic UX Atlas

Every way an agent is built creates something a person has to see, steer or approve. Planning creates a plan to check. Tool use creates permissions. Retrieval creates sources to verify. Autonomy creates the need to stop it. This skill starts from that, not from a catalogue: it works out what the product's agent does and what it can break, then picks the patterns that cover those risks, and only those.

The atlas in `references/` covers every pattern in four public libraries, 290 in all, merged into 233 entries where they describe the same thing, written in our own words, and credited. Use the names so teams share a vocabulary, but never paste a pattern in because it exists. Every pattern on a screen must answer a failure the product can actually have.

## Pick the mode

- **Design**: a new AI feature, agent or flow. Go to "Design workflow".
- **Review**: an existing screen, screenshot, Figma frame, URL or code. Go to "Review workflow".
- **Build**: turn a design into UI. Go to "Build targets".
- **Explain**: someone asks what a pattern is or which to use. Answer from the atlas in a few lines, name the family, and give one sector example from `references/sectors.md`.

If the request is unclear, default to Design for something new and Review for something that exists.

## Step 1. Profile the agent (always)

Before choosing anything, answer these five questions, from the brief, the code or by asking. Ask at most three short questions; infer the rest and state your assumptions.

1. **Job**: what does the AI do, in one sentence, for whom?
2. **Autonomy**: Advisor (suggests only), Co-pilot (drafts, a person approves), or Autopilot (acts within limits, logged). Products often mix levels per action.
3. **Reach**: what can it read, and what can it change or send (files, money, messages, records, other people)?
4. **Worst plausible mistake**: what is the most costly thing it could get wrong, and can that be undone?
5. **Build**: which engineering patterns it uses (planning, tool use, retrieval, memory, multi-agent, reflection, routing, long runs). Use `references/build-to-ux.md` to turn each into the UX it requires.

Write this profile at the top of your answer. Everything after must trace back to it.

## Step 2. Choose patterns by failure, not by fashion

1. From the profile, list the failures that matter: wrong direction, wrong facts, irreversible action, runaway cost, silent stall, lost context, privacy breach, user doesn't know what to ask, user can't tell AI from human, and so on.
2. For each failure, pick the pattern that prevents or repairs it. Start with `references/build-to-ux.md`, then the family file in `references/patterns/`.
3. Match intensity to risk. Advisor products need wayfinding, grounding and good inputs. Co-pilots add plans, approvals and diffs. Autopilots add budgets, kill switches, audit logs, reversibility and escalation. Fleets add orchestration and governance.
4. Cut anything that answers no failure. Three patterns done well beat twelve bolted on.
5. Check the sector notes in `references/sectors.md` for regulatory or trust needs specific to the domain (health, finance, children, legal, hiring).

## Step 3. Specify every state

Agent screens fail in their in-between states. For each screen, specify the states in `references/states.md`: empty, composing, thinking, streaming, working (with steps and tools), needs input, needs approval, partial result, done, failed, stopped by user, over budget. A state that cannot happen in this product can be skipped, but say so.

## Design workflow

1. Profile the agent (Step 1).
2. Choose patterns (Step 2). Present them as a short table: failure, pattern, family, where it appears on screen.
3. Sketch the flow: entry, the main loop, the approval or review points, the exits (done, stopped, failed, handed to a person).
4. Specify each screen with `templates/screen-spec.md`, including states (Step 3) and copy for the critical moments (approval prompts, failure messages, disclosures).
5. Hand off to a build target, or stop at the spec if the user only wants design.

## Review workflow

1. Profile the agent from what you can see, and say what you inferred.
2. Run the 12 checks in `references/checklist.md`. Score each Pass, Partial or Fail with one line of evidence.
3. For every Partial or Fail, name the pattern that fixes it and the smallest change that would get it to Pass.
4. Order fixes by risk to the user, not by effort.
5. Report with `templates/review-report.md`. Keep it short enough to act on in one sitting.

## Build targets

- **Claude Code / an existing codebase**: read the project's components, tokens and styling approach first, then build the patterns with them. Never introduce a new design system for an AI feature. AI surfaces should look like the product, with restrained, consistent AI identifiers (see the Identify family), not purple gradients and sparkles.
- **Figma through the Figma MCP server**: read the file's components and variables first, build with existing components, name layers by pattern and state (for example `Approval gate / needs approval`), and put each state on its own frame.
- **Figma Make, Lovable, v0, Bolt or similar**: fill `templates/figma-make-prompt.md`. These tools cannot load skills, so the prompt must carry the profile, the patterns, the states and the copy.
- **Generative UI** (the agent renders its own UI at run time): read `references/generative-ui.md` and choose controlled, declarative or open-ended generation before designing components.

## Rules that apply everywhere

- **Show the plan before the action** when an action costs money, time, reputation or data, or cannot be undone.
- **Make checking cheap.** Agents optimise for looking done. Put diffs, sources and previews where the decision is made, not in a log nobody opens.
- **Name the autonomy level** in the interface and never raise it silently.
- **Every long or autonomous run needs a visible stop**, and stopping must leave things in a known state.
- **Failure is a designed state**: say what failed, what was kept, and the next best action.
- **The agent should see what the user sees.** If the user is looking at something, the agent's context should include it, or the UI should say it doesn't.
- **Disclose AI output** where a person could mistake it for human work or verified fact.
- **Memory is the user's.** Show it, let them edit it, let them work without it.
- **Speed is UX.** Stream, show progress, and estimate time for anything over a few seconds.

## Files

| File | Use it for |
| --- | --- |
| `references/patterns/README.md` | The 16 families, what each covers, and the source key |
| `references/patterns/01-start.md` … `16-collaborate-and-voice.md` | Every pattern: what it is, when to use it, what to watch, source |
| `references/build-to-ux.md` | Engineering pattern → failure → required UX patterns |
| `references/autonomy.md` | Advisor, Co-pilot, Autopilot, Fleet: the patterns each level needs |
| `references/states.md` | The state model for agent screens |
| `references/sectors.md` | Worked examples and starter sets for 10 sectors |
| `references/generative-ui.md` | Controlled, declarative and open-ended generative UI; MCP, A2A, AG-UI, A2UI |
| `references/checklist.md` | The 12-check review |
| `templates/` | Screen spec, review report, Figma Make prompt |
| `SOURCES.md` | The four libraries and other references, with credits |

## Credit

Pattern names come from the public libraries listed in `SOURCES.md`; all descriptions here are written fresh. When you recommend a pattern, you may point people to the original library for screenshots and demos.
