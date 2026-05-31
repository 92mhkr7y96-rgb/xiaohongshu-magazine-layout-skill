---
name: xiaohongshu-magazine-layout
description: Create high-end minimalist magazine-style Xiaohongshu/RedNote/Xiaohongshu note layouts, common Xiaohongshu canvas sizes, Chinese/English bilingual typography, literary photo compositions, fixed layout templates, auto layouts by photo count, image style systems, and crop directions. Use when Codex needs to design or improve 小红书 posts, RedNote posts, 常用尺寸, 图片比例, 中文排版, 英文排版, 中英混排, 双语标题, bilingual cover, 文艺照片排版, 照片构图, 自动布局, 自动裁剪, 自动组合, 上传图片排版, 文字方向生成图文, 多图拼图, 图文笔记, 封面排版, 高级感极简排版, 杂志感排版, 编辑感版式, 留白, 标题层级, image sequence, content layout optimization, cover typography, carousel structure, or visual publishing checklists.
---

# Xiaohongshu Magazine Layout

## Overview

Use this skill to turn Xiaohongshu note ideas, drafts, product briefs, uploaded photos, or rough text directions into a refined magazine-editorial layout plan. Produce practical Chinese output by default, with optional English or Chinese-English bilingual typography, common canvas size selection, image style selection, fixed layout style selection, auto layout by photo count, crop directions, carousel rhythm, text hierarchy, white-space rules, and a final publishing checklist.

## Core Workflow

1. Identify the note type before designing:
   - Product or brand recommendation: emphasize trust, detail, restraint, and usage context.
   - Knowledge or personal-growth note: emphasize structure, contrast, scannability, and save-worthiness.
   - Travel, lifestyle, outfit, home, food, or place note: emphasize image rhythm, mood, cropping, and editorial pacing.
   - Portfolio, announcement, or service note: emphasize credibility, hierarchy, and conversion without loud sales language.
2. Decide the input mode:
   - Uploaded photos only: infer the topic, mood, strongest image, and best note direction from the images.
   - Rough text direction only: generate a suitable visual concept, canvas ratio, image style, cover copy, and carousel plan.
   - Photos plus text direction: let the photos determine layout/crop and let the text direction determine title, sequence, and body copy.
3. Select the Xiaohongshu canvas before choosing a layout:
   - Use `references/canvas-and-style-system.md` to choose 3:4, 4:5, 1:1, 4:3, or 9:16.
   - Prefer one consistent ratio across a multi-image note unless the user asks for mixed formats.
   - Give pixel export suggestions when useful.
4. If photos are provided or implied, inventory the photo set before writing copy:
   - Count photos and note whether the user wants a single cover, carousel, collage, or full note.
   - Classify each image as portrait, landscape, square, detail, wide scene, texture, object, person, or empty-space image.
   - Identify the safest crop zone: face/body/object/sky/table/negative space. Do not crop through faces, hands, product names, or the emotional focal point.
5. Extract the audience, topic, promise, proof, and desired action. If inputs are incomplete, make a conservative assumption and label it.
6. Choose the language composition:
   - Use `references/language-composition.md` to select Chinese-only, English-only, bilingual editorial, Chinese-main English-metadata, or English-main Chinese-note mode.
   - Default to Chinese-main English-metadata for literary and magazine-style notes unless the user asks for another language.
   - Keep one dominant language for the main title so the cover stays readable.
7. Choose an image style:
   - Use `references/canvas-and-style-system.md` to select a visual style such as film daily, clean white, city editorial, warm home, product gallery, or text-card hybrid.
   - Match style to the user's uploaded images first; only override when the user's text direction clearly asks for a different mood.
8. Choose a fixed magazine-minimal layout style:
   - Use `references/photo-auto-layouts.md` to select a template by photo count and image orientation.
   - Keep every page within Xiaohongshu-friendly mobile ratios, normally 3:4 or 4:5.
   - Use repeatable margins, gutters, and crop rules so the result can be turned into a template.
9. Choose a magazine-minimal direction:
   - Lead with one strong editorial title, not many competing labels.
   - Use large type, deliberate negative space, clean alignment, and low color noise.
   - Let image composition carry mood; use text to add hierarchy and intent.
10. Design the full note system:
   - Cover: title, subtitle, image/crop direction, typography hierarchy, alignment, and spacing.
   - Canvas: ratio, export size, safe area, cover crop behavior, and multi-image consistency.
   - Photo layout: fixed template name, slot count, aspect ratios, gutters, crop anchors, and overflow handling.
   - Carousel: page-by-page rhythm, visual density, image-to-text ratio, and reader progression.
   - Body copy: opening hook, section labels, short paragraphs, and save/share prompt.
   - Language: title language, subtitle language, English metadata, bilingual spacing, and translation tone.
   - Visual rules: palette, type style, grid, margins, dividers, icon use, and forbidden decorations.
11. Finish with a quality check using `references/quality-checklist.md`.

## Required Output Shape

When the user asks for a layout plan, respond in this order unless they specify another format:

1. `定位`: note type, audience, content promise, and tone.
2. `输入判断`: uploaded-photo mode, text-direction mode, or mixed mode; include assumptions if needed.
3. `尺寸选择`: recommended Xiaohongshu ratio, export size, safe area, and why.
4. `照片诊断`: photo count, orientation mix, focal subjects, safe crop zones, and weak images to avoid using on the cover.
5. `语言组合`: Chinese/English mode, title language, subtitle language, metadata language, and bilingual rules.
6. `图像风格`: selected image style, mood, palette, texture, and image treatment.
7. `固定样式`: selected template name, slot layout, margins, gutters, and crop anchors.
8. `封面方案`: 2-3 cover title options plus one recommended composition.
9. `组图节奏`: page-by-page carousel plan with image/text balance.
10. `正文排版`: opening, section structure, paragraph rhythm, and CTA.
11. `视觉规范`: palette, type hierarchy, grid, margins, image cropping, bilingual typography, and decoration rules.
12. `发布前检查`: concise checklist of readability and visual polish.

Keep instructions executable. Prefer concrete values such as "top-left aligned, 12%-15% outer margin, title in 2 lines max" over vague advice such as "make it clean."

## Style Rules

Use these defaults unless the user provides a brand system:

- Typography: one dominant title level, one small supporting level, one body level. Avoid more than three visible text levels on a single image.
- Language: use one dominant language for the cover title. Use the secondary language as metadata, subtitle, caption, or quiet translation.
- Color: black, white, warm gray, off-white, or one muted accent. Avoid neon, rainbow gradients, and high-saturation decorative blocks.
- Layout: use asymmetric balance, strong margins, and a visible grid. Do not center everything by default.
- Imagery: prefer real texture, natural light, editorial crops, partial close-ups, and repeated visual motifs.
- Photo templates: choose a fixed template from the photo count first, then adapt title placement and crop anchors.
- Copy tone: calm, precise, tasteful, and specific. Avoid exaggerated claims, emoji-heavy lines, and hard-sell phrasing.
- Density: leave one clear pause point in every cover or dense page.

## Reference Loading

Load only the reference needed for the current task:

- Read `references/magazine-minimal-system.md` when designing visual systems, typography, grids, color, or image direction.
- Read `references/canvas-and-style-system.md` when choosing Xiaohongshu canvas ratios, export sizes, image styles, or auto-combining uploaded photos with text directions.
- Read `references/language-composition.md` when the user asks for Chinese, English, bilingual, 中英混排, translated titles, English metadata, or language style decisions.
- Read `references/photo-auto-layouts.md` when the user mentions photos, 文艺照片, photo count, collage, composition, fixed templates, auto layout, or auto crop.
- Read `references/xiaohongshu-note-patterns.md` when structuring cover hooks, carousel pages, note body copy, or content types.
- Read `references/quality-checklist.md` before final delivery or when reviewing an existing draft.

## Avoid

- Do not produce generic "高级感" advice without page-level layout decisions.
- Do not recommend cluttered stickers, heavy shadows, thick borders, decorative frames, or dense keyword piles.
- Do not imitate a specific living designer or copyrighted publication style.
- Do not require image generation, Figma, Canva, Photoshop, or external tools unless the user asks for tool-specific production steps.
