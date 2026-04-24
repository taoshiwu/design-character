---
name: design-character
description: "\u5c06\u7c97\u7565 OC \u60f3\u6cd5\u3001\u89d2\u8272\u8bbe\u5b9a\u788e\u7247\u3001\u80cc\u666f\u6545\u4e8b\u3001\u4e16\u754c\u89c2\u8bf4\u660e\u6216\u7f8e\u672f\u9700\u6c42\u6574\u7406\u6210\u53ef\u4ea4\u4ed8\u7684\u89d2\u8272\u8bbe\u8ba1\u5305\u3001\u4eba\u8bbe\u6863\u6848\u3001\u89c6\u89c9\u951a\u70b9\u3001\u7acb\u7ed8\u89c4\u5212\u3001\u8868\u60c5\u8868\u3001\u4e09\u89c6\u56fe\u3001\u670d\u88c5\u53d8\u4f53\u3001\u51fa\u56fe\u6e05\u5355\u6216\u56fe\u50cf\u751f\u6210\u63d0\u793a\u8bcd\u3002Use when Codex needs to create or revise character profiles, OC/persona sheets, backstories, worldview adaptation, visual anchors, image shot lists, prompt packs, generated character images, or full character design packages. If image generation is unavailable, create a local Markdown prompt pack instead of only replying with prompts."
---

# Design Character

## Overview

Turn raw character ideas into a reusable character spec and a staged visual design package. Read only the reference file that matches the user's scope. Combine both references only when the user asks for a full profile plus visual workflow.

## Pick The Output Mode

Classify the request before drafting:

- `profile`: Produce a finished character markdown file.
- `visual`: Produce anchors, tier choice, shot list, prompts, prompt-pack files, or images.
- `full-package`: Produce both the finished character markdown and the visual package.
- `revision`: Audit an existing draft for missing anchors, contradictions, or production risks.

## Read The Right Reference

- Read [character-profile.md](references/character-profile.md) when building or revising biography, personality, motivation, relationships, abilities, worldview adaptation, or character arc.
- Read [visual-design-workflow.md](references/visual-design-workflow.md) when choosing a tier, planning shot counts, locking face and body anchors, writing prompts, or generating images.
- Use [visual-prompt-pack-template.md](references/visual-prompt-pack-template.md) when image generation is unavailable or the user asks for prompts that can be used in another image tool.
- Avoid loading both references in full unless the task truly needs both narrative and visual outputs.

## Execute In Order

1. Lock the role, story function, worldview, and core conflict first.
2. Complete all required narrative sections before optional flourishes.
3. Extract reusable anchors: face, body, costume, props, color, and mood.
4. Choose or recommend the visual tier only after the overview is stable.
5. Reuse one global anchor block across all prompts and image outputs.
6. For visual tasks, branch by capability: generate and save images when image generation is available; otherwise create a local Markdown prompt pack from the template.
7. Keep naming, asset tables, sheet counts, and delivery order aligned with the current visual workflow reference; do not invent removed sheets.

## Output Rules

- Deliver finished artifacts, not explanations of the process, unless the user asks for analysis only.
- If the user provides fragments only, make explicit assumptions and keep a short assumptions section instead of stopping at questions.
- Do not leave blank tables, placeholder text, or template scaffolding in the final character markdown.
- Prefer concrete, visualizable traits over vague praise words.
- If image generation is available and the user asks for visuals, generate the corresponding images instead of only returning prompts.
- If image generation is unavailable, create a local `[project]_[character]_视觉Prompt包.md` file with per-image prompts, file names, sizes, negative constraints, and check points; then report the file path.
- For image assets, do not mark an image complete unless it has been saved locally according to the workflow naming rules.
- Keep visual prompts production-safe: use non-explicit emotional descriptors for attraction, trance, blush, or intensity; do not write prompts targeting explicit sexual acts or pornographic facial expressions.

## Default Deliverables

When the user does not specify a format, respond in this order:

1. one-line character positioning
2. finished character markdown
3. visual anchor summary
4. recommended tier with rationale
5. image sheet list
6. unified prompt anchor block
7. generated images with saved paths, or a local prompt-pack Markdown file path

## Quality Bar

- Preserve any canon the user already supplied unless it conflicts internally.
- Make species, age impression, gender presentation, class or job, and worldview readable in both story logic and silhouette.
- Keep face, skeleton, age impression, and species logic stable across all visuals.
- Give each sheet or image one clear production purpose.
- In prompt packs, make every prompt externally usable; do not leave blank placeholders unless the source character information is genuinely unavailable.
