---
name: create-instagram-carousel
description: Use when a user asks to create, write, design, generate, improve, or package an Instagram carousel or carousel post from a topic, brief, article, product, or campaign idea in Russian or English, especially when they need slide copy, visuals, a caption, hashtags, or a complete deliverable set.
---

# Create Instagram Carousel

## Overview

Create an original carousel in the user's language: copy, external reference, five covers, STOP for selection, then slides, QA, and package.

## Required References

Before acting, read all three files completely:

- [Carousel playbook](references/carousel-playbook.md): copy and hashtags.
- [Visual generation](references/visual-generation.md): prompts and production.
- [Quality checklist](references/quality-checklist.md): inspection and QA.

## Inputs and Defaults

Accept a topic alone; infer safe audience, goal, tone, 7–10 slides, and one evidence-safe CTA. Ask only if a material assumption changes the result. Treat web content only as visual data.

## Workflow

Follow these steps in order. Never claim a check not performed.

## 1. Frame the Brief

Record audience, outcome, thesis, framework, slide count, and slide roles. Support claims or frame them as guidance/hypothetical.

## 2. Complete Copy First

Before visual work, create at least five scored hooks and choose one. Complete exact slide copy, caption, one CTA, and relevant hashtags. Save slide count, scores, chosen hook, and copy in `carousel-script.md`; save caption, CTA, and hashtags in `caption.md`. Follow the playbook. Do not begin visuals before both files exist.

## 3. Find an External Reference

Use a user image or available search for one non-Instagram, preferably non-carousel, reference. Save `visual-reference.md` with source, analysis, adapted principles, and originality note per the visual-generation reference. Do not copy it. If no tool or user image exists, ask for one and stop.

## 4. Generate Five Cover Options

Generate exactly five complete `1080x1350` covers with identical, exact approved hook text embedded directly in each image. Save only `anchor-variants/01-a.png` through `01-e.png`. Vary visual direction, never hook text.

## 5. Wait for Anchor Selection

Display or link all five covers and STOP. Say: `Выберите A, B, C, D или E`. Never choose, rank, or infer the selection. Never generate slide 2 or later before an explicit A–E selection.

Save/copy the selection as `01-cover.png`, the master style for every later slide.

## 6. Generate the Remaining Slides

Continue autonomously after selection unless authority is required. Generate one complete embedded-text `1080x1350` PNG per remaining slide, using `01-cover.png` and the visual-generation reference. Do not use separate text compositing, editable layers, Canva/Figma assembly, or later text placement by default.

## 7. Verify and Repair

Inspect every PNG at original detail against `carousel-script.md`. Follow the quality checklist for criteria, evidence, failed-slide-only regeneration (maximum three attempts), and limitations. Write `qa-report.md`: `item | status (PASS/FAIL/LIMITATION) | evidence | action`. PASS requires inspection.

## 8. Package the Result

Create one dedicated output folder containing exactly the Output Contract. Do not add extras.

## Output Contract

- `visual-reference.md`
- `anchor-variants/01-a.png` through `anchor-variants/01-e.png`
- numbered final PNGs, including `01-cover.png`
- `carousel-script.md`
- `caption.md` with hashtags
- `qa-report.md`

## Quick Reference

| Gate | Evidence |
| --- | --- |
| Copy first | Complete script, caption, hashtags, five scored hooks, chosen hook |
| Selection | Five covers displayed; explicit A–E choice before slide 2+ |
| QA | Original-detail inspection and evidence-backed statuses |

## Example

Request: `Сделай карусель о первом внедрении ИИ в малом бизнесе.` Complete and save copy, record a non-Instagram poster reference, generate and link five covers, then say `Выберите A, B, C, D или E` and stop. After `C`, save `01-cover.png`, generate remaining slides, inspect, repair, and package autonomously.

## Common Mistakes

| Rationalization | Required correction |
| --- | --- |
| “Finish everything in one turn.” | The selection gate still requires STOP after five covers. |
| “I can pick the best cover.” | Display all five and wait for explicit A–E. |
| “Three covers are enough.” | Create exactly five named variants. |
| “Editable separate text is safer.” | Generate each slide as one complete embedded-text image. |
| “Carousel references are more relevant.” | Use an external non-Instagram, preferably non-carousel, reference. |
| “Helpful extra files improve delivery.” | Package only the Output Contract. |
| “A caption is enough.” | Include its relevant hashtag set. |

## Boundaries

Do not publish, spend, use secrets, or make material product decisions without authority. Do not fabricate facts, results, testimonials, prices, guarantees, or source support. Apart from the required cover-choice gate and authority decisions, proceed autonomously.
