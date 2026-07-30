# Quality Checklist

## Strategy and Copy-First Gate

Do not begin visual production until the complete copy package exists: final slide count, at least five hook variants, selected final hook, `carousel-script.md`, `caption.md`, and hashtags. Verify that this copy-first completion occurred before any visual artifact timestamp or production order. If evidence is missing, mark the gate FAIL or LIMITATION; never infer success.

## External Reference and Originality

Verify that `visual-reference.md` records a user filename or source URL and analyzes typography hierarchy, spacing, colour treatment, texture, visual pacing, and layout logic. Confirm the reference is outside Instagram and preferably a non-carousel object. Inspect the rendered slides for originality: no copied text, branding, logos, characters, illustrations, or composition. A similarity concern is FAIL or LIMITATION, not PASS.

## Five-Option Selection Gate

Verify all five files exist and are inspectable: `anchor-variants/01-a.png`, `01-b.png`, `01-c.png`, `01-d.png`, and `01-e.png`. Inspect that their hook text is identical and exact. Verify an explicit user selection occurred before any slides 2 onward were generated, and that the selected candidate was saved as `01-cover.png`. Without evidence of selection, mark FAIL or LIMITATION and stop downstream approval.

## Per-Slide Visual Review

Inspect every final PNG at original detail. Compare its visible text exactly with `carousel-script.md`, including spelling, punctuation, missing or extra characters, and line integrity. Review each slide for clipping, safe margins, mobile legibility, contrast, hierarchy, correct `1080x1350` dimensions, absence of extra words/random letters/watermarks/fake UI/illegible microtext, and an appropriate visual metaphor. Never claim dimensions or embedded-text accuracy without inspecting the actual files.

## Series Consistency

Compare slides against `01-cover.png` and adjacent slides. Check continuity of palette, typography mood, texture, recurring elements, grid logic, visual pacing, and style. Check that adjacent-slide logic advances the story and that slides are not mechanically duplicated. Record a concrete discrepancy and corrective action for every failure.

## Package Completeness

Require the complete package:

- `visual-reference.md`
- `anchor-variants/01-a.png` through `anchor-variants/01-e.png`
- numbered final PNGs, including `01-cover.png`
- `carousel-script.md`
- `caption.md`
- `qa-report.md`

Also verify that the caption includes its approved hashtag set. Missing, uninspectable, or ambiguous artifacts are FAIL or LIMITATION.

## QA Report Format

Record each finding as exactly this Markdown table schema:

`item | status (PASS/FAIL/LIMITATION) | evidence | action`

Use PASS only after actual inspection. Use FAIL when a criterion is not met. Use LIMITATION when inspection cannot establish the criterion or an unresolved generation limitation remains. Evidence must name the inspected file, observed result, or unavailable proof; action must name the next correction, decision, or acceptance required. Do not turn an uninspected claim into PASS.

## Quick Reference

1. Confirm copy-first evidence before visual production.
2. Inspect the external-reference record and originality.
3. Inspect all five anchor files and the explicit user-selection evidence.
4. Inspect every final PNG at original detail against `carousel-script.md`.
5. Compare cover, later slides, and adjacent-slide logic.
6. Verify the complete package and write only evidence-backed QA statuses.

## Common Mistakes

- Marking PASS because a file name exists without visual inspection.
- Comparing generated text by paraphrase instead of exact characters and punctuation.
- Approving slides 2 onward without evidence of an explicit cover selection.
- Checking only the cover and assuming later slides are consistent.
- Claiming `1080x1350` or embedded-text accuracy from a prompt rather than the actual PNG.
- Omitting a required package file or the caption hashtag set.
