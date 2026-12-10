# The state model for agent screens

Most AI interfaces are designed in two states, empty and done, and break in the ten between. Specify each state that can happen in the product. If a state can't happen, say why.

| State | What the person needs to see | Patterns |
| --- | --- | --- |
| Empty | What it can do here, and a good first step | Capability discovery, prompt starters, templates |
| Composing | Help shaping the request; what context is attached | Inline suggestions, attachments, prompt quality feedback, prompt enhancer |
| Clarifying | The agent's question, with choices and a sensible default | Structured clarification prompts, confirmed assumptions panel |
| Planning | The proposed steps, editable, before anything runs | Plan then execute, cost estimates, blast radius |
| Thinking | That it's working, roughly how long, and a stop | Progress steps, processing time estimates, kill switch |
| Streaming | Output arriving, stable layout, a stop | Streaming, skeleton screens |
| Working (multi-step) | Current step, tools in use, steps done, steering | Progress steps, tool usage indicators, steerability |
| Needs approval | Exactly what will happen, to whom, and whether it can be undone | Human-in-the-loop gates, smart diff, reversibility marking, time-delayed execution |
| Partial result | What finished, what didn't, and options for the rest | Safe failure states, progressive disclosure |
| Done | The result, its sources and confidence, the next actions | Citations, result actions, follow-up chips, confessions view |
| Failed | What failed, what was kept, the next best action, a human route | Safe failure states, error recovery, human handoff |
| Stopped by user | A known, safe state and how to resume | Pause and resume, checkpoints |
| Over budget or limit | Which limit, what was kept, how to continue | Hard budget ceilings, rate limit warnings |
| Running unattended | That it is acting on its own, and the way to stop it | Autonomous mode display, ambient presence, activity log |

Write the copy for Needs approval, Failed and Over budget first. These are the moments people judge the product by.
