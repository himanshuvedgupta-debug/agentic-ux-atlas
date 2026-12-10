# 13. Orchestrate: many agents and the people overseeing them

"How do many agents work together, and who oversees them?" Patterns for multi-agent systems and for operating fleets of agents in an organisation.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Orchestration graph (Agent orchestration) | A visual of which agents are working, waiting or done, and how work flows between them | Multi-agent tasks | Diagrams that are pretty but not actionable | AUX 7.1, [PG](https://aiuxplayground.com/pattern/agent-orchestration) |
| Supervisor agent | An agent that monitors others and flags or stops bad behaviour, reporting to a person | Fleets and long-running systems | A supervisor nobody supervises | AUX 7.3 |
| ★ Agent handover briefs | A readable summary passed when work moves between agents or to a person | Multi-step pipelines; human hand-offs | Hand-offs that lose the constraints | AUX 7.4 |
| Assignment board and work queues | A board of tasks assigned to agents and people with status | Operations teams mixing agent and human work | Agents grabbing work people should own | AUX 7.5 |
| Escalation and fallback routing | Rules for where work goes when an agent fails or is unsure | Any multi-agent or support system | Loops between agents | AUX 7.6 |
| Agent marketplace | Browse and install pre-built agents | Platforms with many agents | Installing agents with broad access by default | [PG](https://aiuxplayground.com/pattern/agent-marketplace) |
| Agent versioning | Versions and A/B tests of agent configurations | Teams improving agents | Changing behaviour without telling users | [PG](https://aiuxplayground.com/pattern/agent-versioning) |
| Agent performance metrics | Success rate, time and volume per agent against targets | Teams responsible for agent quality | Metrics that reward looking done | [PG](https://aiuxplayground.com/pattern/agent-performance-metrics) |
| Fleet health dashboard | One view of all agents' health, errors and load | Organisations running many agents | Green dashboards hiding quiet failures | AUX 10.1 |
| Risk and policy heatmaps | Where risk and policy breaches concentrate across agents | Governance and compliance teams | Heatmaps without drill-down | AUX 10.2 |
| Workflow and policy template library | Approved, reusable workflows and policies for agents | Scaling agents safely across teams | Templates that drift from policy | AUX 10.4 |

**Sector example.** An insurance claims platform shows an orchestration graph per claim (intake agent, document agent, fraud check, adjuster), hand-over briefs at each step, and a fleet dashboard where operations can pause the fraud agent across all claims at once.
