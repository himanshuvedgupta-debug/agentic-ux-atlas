# 3. Tune: shaping how it answers

"How do I shape how it answers?" Controls that set style, scope, model and constraints before or around generation, so people don't have to write the perfect prompt.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Parameters | Explicit constraints sent with the prompt (length, audience, format, variety) | Outputs that must meet a spec | Exposing raw model settings to non-experts | SoA Parameters |
| Style lenses (Temperature knobs, Tone sliders) | Sliders or presets for tone, formality, creativity or variety, with a preview | Writing and creative tools | A slider whose effect isn't visible; show before and after | KUX Style lenses, [PG](https://aiuxplayground.com/pattern/tone-slider) |
| Preset styles | Default looks or tones to pick from | Image, video, voice and brand tools | Presets that all look alike | SoA Preset styles |
| Saved styles | User-made presets saved for reuse | Teams with a house style | Styles nobody can find or share | SoA Saved styles |
| Voice and tone | Keeps output in the user's or brand's voice | Writing on the user's behalf | Learning a voice without consent or a way to correct it | SoA Voice and tone |
| Modes | Named settings for different contexts (draft, research, strict) that change behaviour | One product serving very different tasks | Hidden mode changes; always show the current mode | SoA Modes |
| Persona selector | Switching the assistant's role (explain simply, act as expert, reviewer) | Education, coaching, review tools | Personas that change facts, not just framing | [PG](https://aiuxplayground.com/pattern/persona-selector) |
| AI personality customisation (Agent persona profiles) | Setting the assistant's character, verbosity and style for good | Daily-use assistants | Letting personality override accuracy or safety | [PG](https://aiuxplayground.com/pattern/ai-personality-customization), AUX 8.2 |
| ★ Model selection (Model management) | Choosing the model, or a speed-versus-quality setting, with plain guidance | Products where cost, speed and quality trade off | Model names nobody understands; describe the trade-off instead | SoA Model management, [PG](https://aiuxplayground.com/pattern/model-selection-ui), AIP Model Selection |
| Filters (Scoping) | Limits sources, types or modalities the AI may use or return | Research, search and regulated content | Filters that silently drop the best answer | SoA Filters, KUX Scoping |
| Connectors | Lets the AI reference external data and apps (drive, CRM, inbox) | Assistants whose value depends on the user's data | Connecting more than the task needs; scope access | SoA Connectors |
| Output format selection | Choosing the form of the result (markdown, table, JSON, slides) | Results that feed other tools | Formats that break on long outputs | [PG](https://aiuxplayground.com/pattern/output-format-selection) |
| Thread options | Choosing to continue a thread or start fresh for each generation | Tools where earlier context can pollute new results | Users unaware the context carries over | AIP Thread Options |
| User-directed tool use and output mode | The user tells the agent which tool or output mode to use | Expert users who know the right method | Forcing the choice on everyone | AUX 3.7 |
| AI daemons | Background personas (critic, summariser, devil's advocate) that offer alternate views | Decisions and writing that benefit from challenge | Noise; let users choose which daemons run | KUX AI daemons |

**Sector example.** A fintech research assistant offers modes (Quick read, Analyst, Compliance-safe), a filter to restrict sources to filings and approved data vendors, and a plain speed/quality switch instead of model names.
