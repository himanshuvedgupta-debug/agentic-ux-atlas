# 7. Approve: check before it acts

"Can I check before it acts?" Checkpoints that put a person's judgement exactly where a mistake would be costly, and make that judgement fast.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Plan then execute (Action plan) | The agent shows its steps before running and lets the user edit, reorder or cancel them | Multi-step or costly tasks | Plans too long to read; summarise, then expand | AUX 3.3, SoA Action plan |
| ★ Human-in-the-loop gates (Verification, Agent action review and confirm) | Approval required at named risky steps, with the full context shown at the gate | Irreversible, external, financial or reputational actions | Approving everything, which trains people to click yes | AUX 3.2, [PG](https://aiuxplayground.com/pattern/human-in-the-loop), SoA Verification, AIP Agent Action Review and Confirm |
| Sample response | A small sample of the result to confirm intent before the full run | Long or expensive generations | A sample unlike the full output | SoA Sample response |
| Draft mode | Cheap, fast exploration before a final, full-quality run | Media generation and builds | Drafts that look final | SoA Draft mode |
| ★ Sandbox preview (Dry run) | Simulates the plan and shows its effects before anything changes | Agents that write to real systems | Previews that differ from what really runs | [PG](https://aiuxplayground.com/pattern/sandbox-preview) |
| Blast radius visualisation | Shows the scope of what a run will touch (files, records, people) | Bulk edits, migrations, mass messages | Counts without names; show examples | [PG](https://aiuxplayground.com/pattern/blast-radius-visualization) |
| Reversibility marking | Tags each step as undoable, partly undoable or permanent | Plans mixing safe and permanent steps | Labelling but not changing the approval level | [PG](https://aiuxplayground.com/pattern/reversibility-marking) |
| Time-delayed execution | A few seconds to cancel before a costly or permanent action runs | Sending, paying, publishing | Delays so short they're decorative | [PG](https://aiuxplayground.com/pattern/time-delayed-execution) |
| ★ Smart diff | Highlights exactly what the AI changed, with accept and reject per change | Any edit to existing work | Whole-document replace with no diff | [PG](https://aiuxplayground.com/pattern/smart-diff) |
| Confirmed assumptions panel | Lists the assumptions the agent is making so the user can correct them before it runs | Ambiguous briefs and long tasks | A wall of trivial assumptions | AUX 4.3 |
| Structured clarification prompts (Follow up) | The agent asks targeted questions with choices when the request is unclear | Underspecified requests | Interrogating when a sensible default exists | AUX 4.1, SoA Follow up |
| Voice confirmation | Spoken yes or no before a high-stakes voice action | Voice agents that pay, send or book | Misheard confirmations; read back the details | [PG](https://aiuxplayground.com/pattern/voice-confirmation) |

**Sector example.** A healthcare documentation agent drafts the visit note and orders, but each order sits behind a gate showing the patient, the dose and the source sentence from the transcript; nothing reaches the record until the clinician approves, and changed lines show as a diff.
