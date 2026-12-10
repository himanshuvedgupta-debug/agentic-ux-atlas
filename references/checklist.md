# The 12-check agentic UX review

Score each check Pass, Partial or Fail, with one line of evidence from the screen or code. For every Partial or Fail, name the pattern that fixes it and the smallest change that gets it to Pass. Order fixes by risk to the user.

| # | Check | Passes when | Fixed by |
| --- | --- | --- | --- |
| 1 | It's clear what the AI can do | A first-time user can say what to ask within 10 seconds | Capability discovery, prompt starters, templates |
| 2 | Asking is easy | Common tasks don't need a perfect prompt | Structured prompt, madlibs, prompt enhancer, attachments |
| 3 | The autonomy level is named | The UI says whether it suggests, drafts or acts, per action | Delegation modes, per-action autonomy, autonomous mode display |
| 4 | Risky actions are previewed | Anything costly or irreversible shows a plan, diff or preview first | Plan then execute, sandbox preview, smart diff, blast radius |
| 5 | Approvals are fast and informed | Each gate shows what, who, how much and undo-ability in one view | Human-in-the-loop gates, reversibility marking |
| 6 | Work in progress is visible | Long tasks show real steps and tools, with time estimates | Progress steps, tool usage indicators, processing time estimates |
| 7 | People can stop and steer | A stop is always one action away and leaves a known state | Kill switch, pause and resume, steerability |
| 8 | Answers are grounded | Claims link to sources; uncertainty is stated in words | Citations, confidence indicators, verification next steps |
| 9 | Failure is designed | Errors say what failed, what was kept and what's next, with a human route | Safe failure states, guided repair, human handoff |
| 10 | Mistakes can be undone | Changes can be reverted in one step | Checkpoints and restore, smart diff, edit request |
| 11 | Memory and data are controllable | Users can see, edit and switch off memory and data use | Memory inspector, incognito mode, data ownership |
| 12 | AI is disclosed and accountable | AI content is marked; actions show which agent and who approved | Disclosure, agent identity, responsibility attribution, activity log |

Add a cost check (estimates, limits) when the product bills by usage, and a consent check when it records or processes other people's data.
