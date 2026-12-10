# 9. Ground: sources, uncertainty and alternatives

"Can I trust this answer?" Retrieval and reasoning produce claims. These patterns tie claims to evidence and say honestly how sure the system is.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Citations (Source anchoring and grounding, Show citations) | Inline markers that link each claim to the exact source passage | Any factual or retrieved answer | Citing a source that doesn't say what the claim says; link to the passage | SoA Citations, AUX 6.1, [PG](https://aiuxplayground.com/pattern/citations), AIP Show Citations |
| References (Source browser) | A panel to inspect and manage the sources used, beside the answer | Research and enterprise search | Sources listed but not inspectable | SoA References, [PG](https://aiuxplayground.com/pattern/source-browser) |
| Knowledge graph | Shows the entities and links behind a retrieved answer | Complex domains with many related records | Pretty graphs that answer nothing | [PG](https://aiuxplayground.com/pattern/knowledge-graph) |
| ★ Confidence indicators (Confidence thermometer) | Shows how sure the system is, in words and a simple scale | Advice, extraction, classification | Fake precision ("87.3%") users can't act on | AUX 6.2, [PG](https://aiuxplayground.com/pattern/confidence-indicators) |
| Semantic highlighting of uncertainty | Highlights the specific phrases the model is unsure about | Long outputs where most is solid and a few parts aren't | Highlighting so much that it means nothing | AUX 6.3 |
| Multiple presented options | Offers two or three distinct options with trade-offs instead of one answer | Decisions where the right choice depends on the user | Options that differ only cosmetically | AUX 6.4 |
| Counter-evidence | Shows the strongest evidence against the answer | Research, investment, medical, legal | Token "however" lines | AUX 6.6 |
| Branching | Explores the reasons and consequences of a claim as a tree | Strategy, analysis, teaching | Trees too deep to follow | KUX Branching |
| ★ Verification next steps | Concrete actions to check an uncertain answer (open this contract, call this number) | High-stakes answers the AI can't fully verify | Generic "please verify" | [PG](https://aiuxplayground.com/pattern/verification-next-steps) |
| Caveat | States limits and risks of the answer or the model plainly | Advice in regulated or safety areas | Boilerplate disclaimers everyone skips | SoA Caveat |
| Bias detection | Flags output that may be biased, with a rewrite | Hiring, lending, content about people | Flagging without explaining why | [PG](https://aiuxplayground.com/pattern/bias-detection) |
| Human verified vs AI generated | Marks which parts were checked by a person and which weren't | Mixed human and AI content, especially clinical or legal | Badges without real verification behind them | KUX Human verified vs AI-generated |

**Sector example.** A legal-tech contract reviewer flags each risky clause with a citation to the clause text, a confidence word (Likely, Unclear), the counter-reading a lawyer might argue, and a next step ("Check the signed amendment of 3 March").
