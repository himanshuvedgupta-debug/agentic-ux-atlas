# From how it's built to what the screen must show

Each engineering pattern behind an agent introduces a failure mode, and each failure mode needs something on screen. Use this table in Step 2 of the skill: find every engineering pattern the product uses, then design the UX on the right.

The engineering patterns follow the 21 agentic design patterns popularised by Antonio Gulli's book *Agentic Design Patterns*, plus the protocols now common in production.

| Built with | What it does | Failure it introduces | UX the screen needs | Families |
| --- | --- | --- | --- | --- |
| Prompt chaining | Splits a task into steps, each checking the last | An early mistake carries through every later step | Progress steps; intermediate results the user can inspect; edit request from any step | Show the work, Recover |
| Routing | Sends each request to a specialist agent or tool | Wrong route; user unsure who is answering | Agent identity per route; a clarifying question when unsure; human handoff | Identify, Approve, Recover |
| Parallelisation | Splits work across workers running at once | Partial failures; merged results that hide their origin | Per-worker status; citations or footprints back to each worker; partial result state | Show the work, Ground |
| Reflection | Drafts, critiques, revises | Endless loops; quality the user can't see | Variations or before/after; a capped revision count; confessions view | Show, Show the work |
| Tool use | Calls APIs, search, files, code | Wrong or risky tool; tool failure; overreach | Tool usage indicators; per-action autonomy; safe failure states | Delegate, Show the work, Recover |
| Planning | Breaks a goal into steps before acting | Wrong plan executed confidently | Plan then execute; confirmed assumptions panel; steerability | Approve, Delegate |
| Multi-agent collaboration | Specialist agents coordinated by a manager | Nobody knows who did what; hand-offs lose context | Orchestration graph; handover briefs; responsibility attribution | Orchestrate, Identify |
| Memory management | Stores short-term, episodic and long-term memory | Forgetting; creepiness; leaks between contexts | Memory inspector; memory scope toggle; incognito mode | Remember |
| Learning and adaptation | Improves from feedback and corrections | Learns the wrong lesson; invisible change | Feedback loops that show their effect; repair contract; versioning | Remember, Recover, Orchestrate |
| Goal setting and monitoring | Tracks progress against measurable targets | Drift from the goal; silent stalls | Progress against target; autonomy budgets; escalation thresholds | Show the work, Delegate |
| Exception handling and recovery | Retries, falls back, escalates | Silent retries; dead ends | Safe failure states; error recovery strategies; human handoff | Recover |
| Human in the loop | Pauses for a person at risky steps | Approval fatigue; slow loops | Gates only where risk is real; full context at the gate; time-delayed execution | Approve |
| Knowledge retrieval (RAG) | Grounds answers in a document store | Made-up facts; wrong or stale sources | Citations to the passage; source browser; confidence; verification next steps | Ground |
| Inter-agent communication (A2A) | Agents message and delegate to each other | Loops; unclear authority | Supervisor agent; authentication chains; fleet dashboard | Orchestrate, Identify |
| Resource-aware optimisation | Routes to cheaper or stronger models by complexity | Surprise cost, quality or speed changes | Model selection; cost estimates; running meters; hard budget ceilings | Tune, Cost and speed |
| Reasoning techniques | Chain of thought, tree of thought, debate | Slow, opaque answers | Reasoning glimpse; multiple presented options; counter-evidence | Show the work, Ground |
| Evaluation and monitoring | Tests quality, drift and cost in production | Quality decays without anyone noticing | Agent performance metrics; transparency report; feedback loops | Orchestrate, Identify |
| Guardrails and safety | Filters inputs and outputs, classifies risk | Harm, data leaks, prompt injection; false blocks | Privacy filters; caveats; clear blocked-action messages with a way forward | Remember, Ground, Recover |
| Prioritisation | Scores and reorders tasks dynamically | Important work silently deprioritised | Assignment board; visible queue order with reasons | Orchestrate |
| Exploration and discovery | Researches broadly, clusters, then narrows | Hours of work in an unexpected direction | Action plan up front; progress steps; footprints; sample response | Approve, Show the work |
| MCP (Model Context Protocol) | Standard connector to tools and data | Over-broad access through connectors | Connectors with scoped permissions and consent | Tune, Delegate |
| Long-running and background runs | Agents working for minutes or hours unattended | User leaves, comes back confused | Autonomous mode display; activity log; notifications; checkpoints | Delegate, Show the work, Recover |

## Rule of thumb from the talks

Don't add patterns up front. Build the simplest thing, watch how it fails, then add the pattern that fixes that failure, in the engine and on the screen. If it invents facts, add retrieval and citations. If it gets complex logic wrong, add a plan the user can check. If it does risky things, add a gate. If small glitches break the flow, add recovery states.
