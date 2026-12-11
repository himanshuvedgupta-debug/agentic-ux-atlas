# 4. Transform: acting on existing content

"Can it change this thing I already have?" Prompt actions that take existing content as input. The common rule: show what changed, and keep the original one step away.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Refine output (Response refinement) | One-click follow-ups on a result: shorter, longer, simpler, more formal | Any text output | Refining without showing the difference | KUX Refine output, [PG](https://aiuxplayground.com/pattern/response-refinement) |
| Expand | Lengthens content or adds depth | Drafts and outlines | Padding; expand with substance, not adjectives | SoA Expand |
| Summary | Distils content to its essence | Long documents, threads, calls | Summaries that drop the one exception that mattered | SoA Summary |
| Synthesis | Reorganises scattered information into a clear structure | Research, notes, interviews | Inventing structure the data doesn't support | SoA Synthesis |
| Restructure | Uses existing content as the base for something new (notes into a plan) | Turning work products into other work products | Losing the source link | SoA Restructure |
| Restyle | Changes style without changing structure | Brand alignment, tone shifts | Altering facts while restyling | SoA Restyle |
| Transform (modality) | Changes form: text to audio, image to text, doc to slides | Repurposing content | Quality drop the user doesn't notice | SoA Transform |
| Describe | Breaks content into its parts and proposes a prompt that would recreate it | Learning to prompt; image tools | Treating the description as fact | SoA Describe |
| Translate (Instant translation) | Switches output language in one step | Global products | Machine tone in sensitive messages | [PG](https://aiuxplayground.com/pattern/lang-toggle) |
| Chained action | One action that runs several prompt steps in sequence | Repeatable multi-step jobs | Failure in step 2 hidden until the end | SoA Chained action |
| ★ Regenerate (Full result regeneration) | Produces a new answer to the same request | Low-stakes generation | Losing the previous answer; keep a carousel | SoA Regenerate, AIP Full Result Regeneration, [PG](https://aiuxplayground.com/pattern/regen-carousel) |
| Partial regeneration (Inpainting) | Regenerates only a selected part of a result | Long documents, images, code | Seams between old and new parts | AIP Partial Regeneration, SoA Inpainting, [PG](https://aiuxplayground.com/pattern/inpainting) |
| Magic edit | Transforms a selected passage in place | Editors | No undo | [PG](https://aiuxplayground.com/pattern/magic-edit) |
| Auto tagging | Proposes tags or categories from content for the user to accept | Content libraries, tickets, assets | Applying tags without review | [PG](https://aiuxplayground.com/pattern/auto-tag) |
| Review summary | Pros, cons and themes drawn from many reviews or comments | Commerce, feedback analysis | Hiding minority but serious issues | [PG](https://aiuxplayground.com/pattern/review-summary) |
| Prompt to UI (Component variants) | Generates editable interface from a text prompt, often in several variants | Design and prototyping tools | Output that ignores the design system | [PG](https://aiuxplayground.com/pattern/prompt-ui), [PG](https://aiuxplayground.com/pattern/component-variants) |
| Style transfer | Restyles a whole layout in a chosen visual look | Design and image tools | Losing content legibility | [PG](https://aiuxplayground.com/pattern/style-transfer) |
| Style interpolation | Blends between styles with a control | Creative exploration | Hard-to-reproduce results; save the blend | [PG](https://aiuxplayground.com/pattern/style-interpolation) |
| Theme generation | Creates colour systems and palettes from a prompt or image | Branding and design systems | Palettes that fail contrast; check them | [PG](https://aiuxplayground.com/pattern/theme-gen) |
| Text-to-image controls | Aspect, style, quality and seed controls around image generation | Image tools | Too many controls up front | [PG](https://aiuxplayground.com/pattern/text-to-image-controls) |
| Image upscaling | Increases resolution with AI | Image and print workflows | Invented detail in faces and text | [PG](https://aiuxplayground.com/pattern/image-upscaling) |
| Background removal | Cuts the subject out automatically | Commerce, design, photo | Rough edges on hair and glass | [PG](https://aiuxplayground.com/pattern/background-removal) |
| Object removal | Removes a selected object and fills the gap | Photo editing | Edits that change meaning (evidence, documents) | [PG](https://aiuxplayground.com/pattern/object-removal) |

**Sector example.** An edtech authoring tool lets teachers select a paragraph and choose Simplify for year 7, Add a worked example, or Translate to Hindi, each shown as a tracked change the teacher accepts.
