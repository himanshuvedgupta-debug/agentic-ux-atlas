# 11. Remember: memory, personalisation and data

"What does it know about me, and who controls that?" Memory makes agents useful and makes them risky. These patterns keep memory visible, editable and optional.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Memory inspector and editor (Memory, Memory management) | A place to see, edit and delete what the AI remembers, including what it inferred | Any product with long-term memory | Hidden inferences the user never agreed to | AUX 8.1, SoA Memory, [PG](https://aiuxplayground.com/pattern/memory-manage) |
| Memory scope toggle | Choose per message whether something is remembered, and where (chat, project, everywhere) | Assistants used across contexts | Memory leaking between clients or projects | [PG](https://aiuxplayground.com/pattern/memory-scope-toggle) |
| Context retention | Remembers prior interactions so people don't repeat themselves, with a reset | Repeat use | Stale context producing wrong answers | KUX Context retention |
| ★ Incognito mode | Work with the AI outside its memory | Sensitive or one-off tasks | Unclear whether incognito still trains or logs | SoA Incognito mode |
| User preference and context profiles | Stored preferences and context the user maintains (role, tone, defaults) | Personal assistants | Profiles nobody updates | AUX 8.5 |
| Agent context repository and workspace profiles | Shared context for a team or workspace that every agent uses | Team agents | One person's edit silently changing everyone's results | AUX 8.4 |
| Context portability | Moves context legibly from one app or agent to another | Hand-offs across tools | Moving more data than the next step needs | [PG](https://aiuxplayground.com/pattern/context-portability) |
| ★ Data ownership and control (Privacy and data usage controls) | Users control how their data is stored, used for training, exported and deleted | Every AI product handling personal or company data | Controls buried in legal pages | SoA Data ownership, AUX 8.3, [PG](https://aiuxplayground.com/pattern/data-ownership), KUX Data privacy controls |
| Privacy filters | Masks sensitive data in prompts, context or outputs before it reaches the model | Health, finance, HR, support | Masking that breaks the task without telling the user | [PG](https://aiuxplayground.com/pattern/privacy-blur) |
| Consent (for others' data) | Captures data about other people only with their knowledge and permission | Recorders, note-takers, wearables, meeting bots | Consent offloaded to the person who bought the tool | SoA Consent |
| Feedback loops (User-driven training, Message reactions) | Ratings and corrections that visibly improve future results | Products that learn per user or team | Feedback that changes nothing, or changes it invisibly | [PG](https://aiuxplayground.com/pattern/feedback-loops), KUX User-driven training, [PG](https://aiuxplayground.com/pattern/message-reactions) |
| Predictive assistance | Anticipates needs from context and offers help the user can accept or ignore | Assistants with rich context | Creepy precision; explain why it's suggesting this | KUX Predictive assistance |
| Assistant (proactive insights) | The AI offers insights, alerts and explanations without being asked | Monitoring and analytics | Alert fatigue; rank and batch | KUX Assistant pattern |

**Sector example.** An edtech tutor remembers that a student struggles with fractions and says so ("I'll go slower on fractions, as you asked last week"), shows that memory in a Memory panel the student and parent can edit, and offers a private mode for practice tests.
