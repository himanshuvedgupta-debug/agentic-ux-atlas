# 10. Recover: errors, empathy and repair

"It went wrong. Now what?" Failure is a designed state, not an exception. These patterns keep people's work safe, explain what happened and get them moving again.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Safe failure states (Failure disclosure) | Says clearly that it couldn't do something, what it kept, and the best next action | Every agent; tools and APIs will fail | Pretending to succeed, or a dead-end error | AUX 9.1, [PG](https://aiuxplayground.com/pattern/failure-disclosure) |
| Error recovery strategies | Visible retry, fallback and hand-off rules when a step fails | Agents calling external services | Silent infinite retries | [PG](https://aiuxplayground.com/pattern/error-recovery-strategies) |
| Self-correction | The agent notices its own mistake and retries, showing what it fixed | Code, data and form-filling agents | Hiding that a correction happened | [PG](https://aiuxplayground.com/pattern/correction) |
| ★ Guided repair flows (Error recovery) | Step-by-step help to fix a wrong result: undo, correct, clarify | Results users will often need to correct | Making people start from scratch | AUX 9.2, KUX Error recovery |
| Repair contract | Captures what to fix as a rule so the same mistake doesn't recur | Repeated tasks for the same user or account | Rules saved without the user seeing them | [PG](https://aiuxplayground.com/pattern/repair-contract) |
| Edit request | Lets the user edit their earlier request and rerun from there | Chat and agents | Losing everything after the edited turn | AUX 4.2 |
| ★ Checkpoints and restore (Rollback and version history) | Named snapshots the user can return to in one step | Agents that edit code, documents or designs | Checkpoints that don't include everything changed | [PG](https://aiuxplayground.com/pattern/checkpoints-and-restore), AUX 3.6 |
| Branches (Thread branching) | Fork a conversation or result to try another direction, keeping the path back | Iterative creative and analytical work | Branch sprawl with no overview | SoA Branches, [PG](https://aiuxplayground.com/pattern/thread-branch) |
| Apology and remedy bundle | When the AI caused a problem, it owns it and offers a concrete fix together | Customer-facing agents | Apologies with no remedy, or grovelling | AUX 9.4 |
| Sentiment-aware response styles | Adjusts tone when the user is frustrated or upset | Support and consumer products | Fake empathy; fix the problem first | AUX 9.3 |
| ★ Human handoff (Escalation and fallback routing) | Passes the case to a person with full context when the agent can't or shouldn't continue | Support, health, finance, anything emotional or high-stakes | Hiding the human option; making users repeat themselves | [PG](https://aiuxplayground.com/pattern/human-handoff), AUX 7.6 |

**Sector example.** An ecommerce support agent that can't find a missing parcel says so plainly, shows what it checked (carrier scan, address), issues a replacement within its limit, and offers "Talk to a person" with the whole case already attached.
