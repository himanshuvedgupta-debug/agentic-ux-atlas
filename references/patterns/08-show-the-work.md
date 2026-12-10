# 8. Show the work: visibility and transparency

"What is it doing, and why?" Agents earn trust the way a new hire does: by showing their work until they don't need to. These patterns make progress, reasoning and actions legible.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Progress steps (Execution progress view, Status steps) | A live list of what the agent is doing now and has done, collapsible when finished | Any task over a few seconds | Fake progress; steps must be real | AUX 5.5, [PG](https://aiuxplayground.com/pattern/status-steps) |
| ★ Reasoning glimpse (Stream of thought, Chain of thought) | A readable summary of the agent's reasoning and decisions, available on demand | Analysis, coding, research, decisions | Dumping raw reasoning; summarise and let people open it | AUX 5.1, SoA Stream of thought, [PG](https://aiuxplayground.com/pattern/cot) |
| Tool usage indicators | Shows which tool or source the agent is using right now | Agents with tools and connectors | Cryptic tool names | AUX 5.3, [PG](https://aiuxplayground.com/pattern/tool-use) |
| ★ Activity timeline and audit log (Audit trail, Activity log) | A permanent, searchable record of what the agent did, when, and on whose behalf | Any agent that acts; regulated work | Logs nobody can read; write them for people | AUX 5.4, [PG](https://aiuxplayground.com/pattern/audit-trail) |
| Footprints | Lets people trace the path from prompt to result | Research and generated decisions | Traces with no links to the sources | SoA Footprints |
| Prompt details | Shows what was actually sent to the model (expanded prompt, settings, context) | Expert tools; debugging; enhanced prompts | Exposing hidden system instructions or other users' data | SoA Prompt details |
| Confessions view (post-task self-report) | After a task, the agent reports what it skipped, guessed or is unsure of | Long autonomous tasks, coding agents | Reports that bury the real problem in boilerplate | AUX 5.6 |
| Shared vision | A live view of the agent working on a shared canvas | Design, documents, browsing agents | Watching becomes mandatory; allow walking away | SoA Shared vision |
| Explanation on demand (Explainability layers) | "Why this?" opens a layered explanation, from one line to detail | Recommendations, scores, decisions about people | Explanations made up after the fact | AUX 6.5, KUX Explainability layers |

**Sector example.** A coding agent in a dev-tools product shows its steps (read 4 files, ran tests, edited auth.ts), a one-line reason per edit, and a closing self-report: "I skipped the flaky payment test and mocked the email service; check both."
