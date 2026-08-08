---
name: create-xiaohongshu-ai-explainers
description: Plan, fact-check, script, generate, revise, and package beginner-friendly Xiaohongshu AI knowledge explainers with a consistent QIEer tomato IP. Use when the user provides AI keywords, long text, articles, files, screenshots, or mixed material and wants topic selection, concept explanation, knowledge graphics, or a multi-image Xiaohongshu post rather than a blind summary.
---

# Create Xiaohongshu AI Explainers

Turn raw AI-related material into an accurate, story-led Xiaohongshu carousel. Treat topic selection and approval as required gates before image generation.

## Load the references

- Read [references/brand-spec.md](references/brand-spec.md) before planning copy or visuals.
- Read [references/qa-checklist.md](references/qa-checklist.md) before generation, after generation, and after every edit.
- Use [assets/tomato-ip-reference.png](assets/tomato-ip-reference.png) as the recurring IP reference when generating or editing images.

## Workflow

### 1. Diagnose the input

Accept keywords, prose, articles, documents, screenshots, or mixed inputs. Separate:

- verified facts;
- author opinions;
- examples and metaphors;
- time-sensitive claims;
- noise or unsupported conclusions.

Do not immediately summarize or generate images. Decide whether the material supports one post, several posts, a narrower angle, or no post.

### 2. Research and disambiguate

For concepts, product capabilities, current events, statistics, or implementation claims, search before scripting. Prefer original papers, official documentation, and first-party sources. Cross-check important claims with at least two reliable sources when available.

Clarify a term when it has multiple meanings, an unclear scope, or conflicting definitions. Identify:

- what it is;
- why it matters;
- how it works or is used;
- where the analogy stops being accurate;
- what beginners commonly misunderstand.

Never claim that a technique guarantees correctness. Mark time-sensitive information with an as-of date.

### 3. Submit topic diagnosis

Provide:

1. one recommended topic and why it suits AI beginners;
2. the single learning outcome;
3. one or two alternate angles;
4. scope exclusions that prevent overload;
5. risks, ambiguity, or reasons not to publish.

Stop and obtain topic approval. Do not write the full carousel or generate images before approval.

### 4. Plan the carousel

Recommend the page count and provide the story spine, page-by-page copy, and central scene description.

- Simple knowledge: 4–5 pages.
- Standard concept: 6–7 pages.
- Complex topic: 8–10 pages.
- Minimum: 4 pages; no fixed maximum.

Use one core point per page. Keep primary page copy around 20–45 Chinese characters when possible. Put explanatory copy only at the top or bottom. Reserve the center for the tomato IP, characters, diagrams, or story action. Use speech bubbles only for spoken action.

Also provide:

- one recommended Xiaohongshu title;
- two alternate titles;
- a body under 200 Chinese characters that complements rather than repeats the images.

Stop and obtain approval for page count and script.

### 5. Generate the images

Use the built-in image generation workflow. Generate one clean 3:4 image per page, never a collage or contact sheet. Starting with two uncached native images, follow the active image-generation skill's delegation and concurrency guidance.

Keep a shared prompt block for every page:

- the IP reference asset;
- the exact palette and drawing style;
- the fixed corner labels and positions;
- exact copy with capitalization;
- top/center/bottom composition rules;
- invariants and avoid list.

Add only the page-specific scene and copy. Ask for exact Chinese text, but visually inspect every output because generation can misspell or alter it.

Generate at strict 3:4. Deliver at 1242 × 1656 PNG; resize proportionally after generation when the native output differs.

### 6. Inspect and revise

Open every image at high detail. Check the full set with [references/qa-checklist.md](references/qa-checklist.md). Pay special attention to:

- exact Chinese characters and `QIEer` capitalization;
- all four corner labels;
- stable tomato identity and palette;
- central divider visibility in comparison pages;
- physical coherence of books, hands, desks, arrows, and props;
- whether text enters the central story area;
- whether an edit accidentally changes unrelated content.

For targeted edits, use the current approved image as the edit target and list invariants explicitly. Save edits non-destructively as `-v2`, `-v3`, and so on until approved.

When the user gives a marked-up screenshot plus a detail crop, treat the screenshot as an annotation and the crop as a style/color reference. Apply only the requested region change.

### 7. Package the final set

Create a clean final directory containing only approved files, numbered `01` through `NN`. Copy the latest approved revision into the canonical page filename so draft versions cannot be mistaken for finals.

Verify every PNG has the same 1242 × 1656 dimensions. Deliver:

- inline previews or direct file links in order;
- the clean final directory;
- one recommended and two alternate titles;
- the final body under 200 Chinese characters;
- a concise note describing the generation route and final prompt system.

## Decision rules

- Prefer accuracy and comprehension over decoration.
- Recommend “do not publish yet” when the source is stale, weak, too broad, or irrelevant to AI.
- Use analogy first and an accurate definition second.
- Keep technical implementation details out of a beginner post unless they are the chosen topic.
- Keep source URLs off the main pages; use a short source note on the final page and source names in the body when useful.
- Never overwrite an approved original during revision.
