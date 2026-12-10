# 6. Delegate: autonomy and control

"How much is it allowed to do without me?" The core of agentic UX. These patterns make the agent's freedom explicit, bounded and changeable, and let people take control back at any moment.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Agent identity and role contract | States who the agent is, what it does, what it never does, and who it answers to | Every agent; first contact and settings | Marketing language instead of real limits | AUX 1.1 |
| ★ Delegation modes (Suggest, confirm, execute) | Named autonomy levels: Advisor suggests, Co-pilot drafts for approval, Autopilot acts within limits | Any agent that can change data or contact people | Vague names, or upgrading the level silently | AUX 1.2, [PG](https://aiuxplayground.com/pattern/suggest-confirm-execute) |
| ★ Per-action autonomy (Scoped permissions and tool consent, Granular consent) | Autonomy and access set per capability ("read mail: always; send mail: ask first") with scope, expiry and revoke | Agents with several tools of different risk | One app-wide switch for everything | [PG](https://aiuxplayground.com/pattern/per-action-autonomy), AUX 3.5, [PG](https://aiuxplayground.com/pattern/granular-consent) |
| Autonomy budgets | Limits an unattended run by time, actions or spend | Long or background runs | Budgets with no warning before the limit | [PG](https://aiuxplayground.com/pattern/autonomy-budgets) |
| Escalation thresholds | Automatically drops to asking first above a set risk or amount | Agents that act on money, customers or production | Thresholds set once and forgotten | [PG](https://aiuxplayground.com/pattern/escalation-thresholds) |
| ★ Kill switch, pause and resume (Interrupt and resume, Controls) | One clear control to stop or pause the agent, leaving a known state, and resume later | Every running agent | Stop that leaves half-done changes | AUX 3.1, [PG](https://aiuxplayground.com/pattern/interrupt-and-resume), SoA Controls |
| Steerability and polite interruption | The user can redirect the agent mid-task without starting again | Long tasks where intent sharpens as work appears | Redirects the agent ignores or forgets | AUX 3.4 |
| Autonomous mode display | A persistent signal that the agent is acting unattended | Autopilot and background agents | A signal so subtle nobody notices | [PG](https://aiuxplayground.com/pattern/autonomous-mode-display) |
| Ambient presence displays | Peripheral signals for agents that are listening, idle, working or waiting | Always-on assistants, devices, side panels | Constant motion that distracts | [PG](https://aiuxplayground.com/pattern/ambient-presence-displays) |
| Activation boundaries | Explicit start and stop for always-on or voice agents | Devices, voice and meeting agents | Unclear whether it is still listening | [PG](https://aiuxplayground.com/pattern/activation-boundaries) |
| Scheduled tasks | Agent work set to run at times or on a recurrence | Reports, monitoring, follow-ups | Forgotten schedules running on stale instructions | [PG](https://aiuxplayground.com/pattern/scheduled-tasks) |
| Workflow builder (Conditional logic) | A visual flow of triggers, AI steps and branches | Operations teams automating processes | Flows that only engineers can read | [PG](https://aiuxplayground.com/pattern/workflow-builder), [PG](https://aiuxplayground.com/pattern/conditional-logic) |
| Multi-step forms with AI | Adaptive forms where AI shapes the next question | Intake, applications, onboarding | Unpredictable forms that feel like a test | [PG](https://aiuxplayground.com/pattern/multi-step-forms) |
| Access and permission tiers for agents | Organisation-level tiers defining what classes of agent may do | Companies running many agents | Tiers too coarse to match real risk | AUX 10.3 |
| Multi-user awareness | Recognises who is speaking or acting and applies their permissions | Shared devices and team agents | Acting on one person's request with another's rights | [PG](https://aiuxplayground.com/pattern/multi-user-awareness) |

**Sector example.** A logistics dispatch agent runs as Co-pilot for rerouting trucks (proposes, dispatcher approves) but Autopilot for sending delay notices under a set threshold, with a visible "Autopilot on: delay notices" badge and a single pause control in the header.
