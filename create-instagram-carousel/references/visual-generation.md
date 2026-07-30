# Visual Generation

## External Reference

Use one reference with a strong visual identity. Accept a user-supplied image, or find one outside Instagram: prefer a book cover, independent-magazine spread, vintage poster, album sleeve, package, or menu rather than another carousel. If web or image search is available, search autonomously. If it is unavailable and the user has not supplied an image, ask the user for one image and stop.

The reference is inspiration, never a source to copy. Do not reproduce its exact text, branding, logos, characters, illustrations, or composition.

## Reference Analysis

Create `visual-reference.md` before image generation. Record the source URL or user-provided filename and the extracted typography hierarchy, spacing, colour treatment, texture, visual pacing, and layout logic. State which principles are being adapted and how the resulting carousel remains original.

## Master Style

Define a master style from the documented analysis: palette, type mood, image treatment, texture, grid, rhythm, and recurring elements. It must support the approved script, not override its meaning or add copy. Treat `01-cover.png` as the visual anchor after the user selects it.

## Five Anchor Variants

After the copy-first gate has passed, generate exactly five visually distinct cover candidates. Each must use the identical, exact approved hook text and follow the master style without duplicating the source reference.

Save them only as:

- `anchor-variants/01-a.png`
- `anchor-variants/01-b.png`
- `anchor-variants/01-c.png`
- `anchor-variants/01-d.png`
- `anchor-variants/01-e.png`

Vary the visual metaphor, composition, pacing, and emphasis; do not change the hook text.

## User Selection Gate

Present all five anchor options to the user and stop. Do not choose, rank, or silently advance on the user’s behalf. Resume visual production only after the user explicitly selects one candidate. Save that chosen candidate as `01-cover.png`; it becomes the mandatory visual anchor for every later slide.

## Slide Prompt Contract

Use one complete prompt per slide. Every prompt must specify:

- `1080x1350 portrait (4:5)`;
- slide role and slide goal;
- exact visible text copied from `carousel-script.md`;
- visual direction and visual metaphor;
- composition and palette;
- typography mood and recurring elements;
- safe margins;
- forbidden elements; and
- the selected reference image (`01-cover.png`) plus the documented external reference principles.

Generate each slide as one complete illustration with its exact text embedded directly in the image. Do not plan a separate text compositor, editable text-layer workflow, or post-generation text assembly.

## Embedded Text Rules

Use only the exact visible text approved in `carousel-script.md`. Preserve spelling, punctuation, characters, and intended line integrity. Ban extra words, random letters, watermarks, fake UI, illegible microtext, and text outside safe margins. Make text mobile-legible with clear contrast and hierarchy.

## Consistency Between Slides

For slides 2 onward, use `01-cover.png` as the visual anchor and carry forward the approved palette, typography mood, texture, grid logic, and recurring elements. Each slide must still have a distinct visual metaphor appropriate to its role. Check adjacent slides for a purposeful transition rather than repeated decoration or abrupt style changes.

## Regeneration Protocol

For slides 2 onward, generate one candidate by default. Create alternatives only when QA fails or the user asks. Inspect every rendered file at original detail. Regenerate only the failed slide, with no more than three attempts. After the third failure, record a LIMITATION, tell the user what failed, and propose shorter copy.

## Output Files

The visual output package contains `visual-reference.md`, `anchor-variants/01-a.png` through `anchor-variants/01-e.png`, the selected `01-cover.png`, and numbered final PNG slides. The complete package also includes `carousel-script.md`, `caption.md`, and `qa-report.md`.

## Quick Reference

1. Complete and approve copy first.
2. Obtain and document one original, non-Instagram external reference.
3. Generate exactly five cover options with identical exact hook text.
4. Present all five and wait for explicit user selection.
5. Save the selection as `01-cover.png`.
6. Generate each later slide as a complete embedded-text illustration.
7. Inspect at original detail and regenerate only failed slides, up to three times.

## Common Mistakes

- Selecting a cover automatically or continuing before an explicit user choice.
- Making fewer or more than five anchor variants, or changing their hook text.
- Treating an Instagram carousel as the reference when a non-carousel source is available.
- Copying recognisable source branding, text, illustration, or composition.
- Separating generated art from a later text compositor.
- Claiming text accuracy or dimensions without inspecting the actual PNG.
- Regenerating the whole series when only one slide failed QA.
