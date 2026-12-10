# Autonomy levels and the patterns each needs

Trust is earned in steps, the way it is with a new colleague: show the work, then get out of the way. Name the level in the product, let people move between levels per action, and never raise a level silently.

| Level | What the agent does | Person's role | Must have | Usually add |
| --- | --- | --- | --- | --- |
| **Advisor** | Suggests, answers, drafts for reading | Decides and does | Prompt starters, citations, confidence, disclosure, refine output | Explanation on demand, variations, feedback loops |
| **Co-pilot** | Drafts actions and changes; a person approves | Reviews and approves | Everything above, plus plan then execute, human-in-the-loop gates, smart diff, undo or checkpoints, safe failure states | Confirmed assumptions panel, sandbox preview, reversibility marking |
| **Autopilot** | Acts within set limits, logs everything | Sets limits, monitors, handles exceptions | Everything above, plus per-action autonomy, autonomy budgets or spend limits, kill switch, autonomous mode display, activity log, escalation thresholds, human handoff | Time-delayed execution, confessions view, scheduled tasks |
| **Fleet** | Many agents run processes across a team or company | Governs policies and oversees | Everything above, plus agent identity and registry, orchestration graph, handover briefs, responsibility attribution, fleet health dashboard | Supervisor agent, risk and policy heatmaps, permission tiers, transparency report |

## Moving between levels

- Start new users and new capabilities at Advisor or Co-pilot. Offer an upgrade after a run of approved actions ("You've approved 20 of these without changes. Let it send them automatically?").
- Set levels per action, not per app: reading mail can be Autopilot while sending stays Co-pilot.
- Drop a level automatically above a threshold (amount, recipient count, first-time action) and say why.
- Show the current level wherever the agent acts, and in the activity log for every past action.
