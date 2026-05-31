# 小红书杂志极简排版 Skill

`xiaohongshu-magazine-layout` is a Codex skill for designing high-end, minimalist, magazine-style Xiaohongshu/RedNote note layouts. It helps Codex produce common Xiaohongshu canvas sizes, Chinese/English bilingual typography, cover copy, image style systems, fixed photo layout styles, auto layouts by photo count, auto crop directions, carousel rhythm, body structure, typography hierarchy, white-space rules, color direction, and a publishing checklist.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
cp -R xiaohongshu-magazine-layout ~/.codex/skills/
```

Restart Codex or start a new thread so the skill can be discovered.

## Use

Invoke the skill explicitly:

```text
Use $xiaohongshu-magazine-layout 为我的小红书护肤品种草笔记生成高级感杂志排版方案。
```

Example prompts:

```text
Use $xiaohongshu-magazine-layout 把这篇个人成长干货改成更有编辑感的小红书图文排版。
```

```text
Use $xiaohongshu-magazine-layout 为一组京都旅行照片设计封面、组图节奏和正文结构。
```

```text
Use $xiaohongshu-magazine-layout 根据我这 7 张文艺照片自动选择固定排版样式，并给出每张图的小红书裁剪方案。
```

```text
Use $xiaohongshu-magazine-layout 我只上传了几张人物照片，请自动判断尺寸、图像风格、封面标题和组图排版。
```

```text
Use $xiaohongshu-magazine-layout 我想做一篇关于「周末独处感」的小红书图文，没有照片，请帮我生成适合的图片风格、拍摄方向和排版结构。
```

```text
Use $xiaohongshu-magazine-layout 为这组城市人像做中英混排封面，中文主标题，英文做杂志 metadata。
```

## Example Images

The `assets/examples/` folder includes three generated sample images for literary portrait Xiaohongshu layouts:

| Preview | Template | Use case |
| --- | --- | --- |
| ![Single editorial portrait cover](assets/examples/portrait-single-editorial-cover.png) | `single-editorial-cover` | One strong portrait image with title-safe negative space. |
| ![Portrait diptych layout](assets/examples/portrait-diptych-breath.png) | `diptych-breath` | One hero portrait plus one detail image for a quiet two-photo story. |
| ![Portrait mini magazine carousel](assets/examples/portrait-mini-magazine-carousel.png) | `mini-magazine-carousel` | A 7-9 photo portrait story preview with a fixed magazine grid. |

## Structure

```text
assets/
└── examples/
    ├── portrait-single-editorial-cover.png
    ├── portrait-diptych-breath.png
    └── portrait-mini-magazine-carousel.png

xiaohongshu-magazine-layout/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── canvas-and-style-system.md
    ├── language-composition.md
    ├── magazine-minimal-system.md
    ├── photo-auto-layouts.md
    ├── xiaohongshu-note-patterns.md
    └── quality-checklist.md
```

## Validate

Run the official skill validator:

```bash
python3 /Users/apple/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./xiaohongshu-magazine-layout
```

## License

MIT
