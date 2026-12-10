# 5. Show: results and what you can do with them

"Where is the result, and what can I do with it?" How output appears, loads, is organised and is reused.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Streaming (Streaming results) | Shows output as it is generated, with a stop control | Any answer over about a second | Layout jumps while streaming; reserve space | [PG](https://aiuxplayground.com/pattern/streaming), AUX 5.2 |
| Skeleton screens | Shows the shape of the coming result while it loads | Structured outputs (tables, cards, charts) | Skeletons that don't match the real layout | [PG](https://aiuxplayground.com/pattern/skeleton-loader) |
| Progressive disclosure | Leads with the short answer and lets people open the detail | Research and analysis | Burying the caveat in the hidden part | [PG](https://aiuxplayground.com/pattern/progressive-disclosure) |
| ★ Rendered preview (Chat artifacts) | Generated documents, code or apps open in a live side panel | Outputs people will use, not just read | Losing the link between panel and conversation | AIP Result Rendered Preview, [PG](https://aiuxplayground.com/pattern/chat-artifact) |
| Generative UI | The AI answers with interactive components, not just text | Answers that are data, choices or forms | Inconsistent components; generate from your own catalogue (see generative-ui.md) | [PG](https://aiuxplayground.com/pattern/gen-ui) |
| Generative charts | Turns data or a request into an editable chart | Analytics and reporting | Charts without the numbers behind them | [PG](https://aiuxplayground.com/pattern/gen-chart) |
| Smart code blocks | Code with copy, run and apply actions | Developer tools | Apply without a diff | [PG](https://aiuxplayground.com/pattern/smart-code) |
| Result actions (Result options) | Context-relevant actions on each result: copy, insert, send, save | Every result that leads somewhere | A row of ten icons; show the two likely next steps | AIP Result Actions, AIP Result Options |
| Follow-up chips | Suggested next questions or actions under an answer | Conversational products | Chips that repeat what was just answered | [PG](https://aiuxplayground.com/pattern/follow-up-chips) |
| Variations (Result variations, Variation picker) | Several results side by side to pick from | Creative work; uncertain intent | Too many options; three or four is plenty | SoA Variations, AIP Result Variations, [PG](https://aiuxplayground.com/pattern/variation-grid) |
| Timeline view | Results arranged on a timeline when time is the point | Histories, schedules, incident reviews | Forcing a timeline on undated content | AIP Timeline |
| Object-oriented results | Results grouped by object or category, exposing structure | Research across many entities | Losing the narrative answer | AIP Object Oriented |
| Infinite canvas | Outputs arranged on a zoomable surface | Exploration, mood boards, mapping | No way to find things again | [PG](https://aiuxplayground.com/pattern/infinite-canvas) |
| Conversation summary | Auto-summary of a long thread | Long-running chats | Summary replacing the record | [PG](https://aiuxplayground.com/pattern/conversation-summary) |
| Output history (Thread history) | Browse and restore earlier results and threads | Iterative work | History without search | [PG](https://aiuxplayground.com/pattern/output-history), AIP Thread History |
| Conversation search, pins and tags | Search past chats, pin key messages, tag threads | Heavy daily use | Organising features nobody discovers | [PG](https://aiuxplayground.com/pattern/conversation-search), [PG](https://aiuxplayground.com/pattern/message-pinning), [PG](https://aiuxplayground.com/pattern/conversation-tags) |
| Export and share | Export as PDF, Markdown or JSON; share with permissions | Results that leave the product | Sharing private context by accident | [PG](https://aiuxplayground.com/pattern/export-conversation), [PG](https://aiuxplayground.com/pattern/output-sharing) |
| Scroll to latest | Jump-to-latest control when new output arrives off-screen | Long streams | Auto-scroll that yanks the reader | [PG](https://aiuxplayground.com/pattern/scroll-bottom) |
| Output analytics | Tracks which outputs are used, liked or shared | Teams improving prompts and features | Optimising for clicks over quality | [PG](https://aiuxplayground.com/pattern/output-analytics) |

**Sector example.** A SaaS analytics co-pilot answers "Why did churn rise?" with a one-line answer, a generated chart of churn by plan, and follow-up chips ("Show affected accounts", "Draft a win-back email"), the chart opening in a side panel the user can edit and pin to a dashboard.
