# 小红书杂志极简排版 Skill

`xiaohongshu-magazine-layout` 是一个 Codex skill，用来为小红书 / RedNote 图文笔记生成高级感、极简、杂志编辑感的排版方案。它可以根据上传图片或一句大概文字方向，自动组合尺寸、图像风格、语言模式、封面标题、组图节奏、裁剪方案和正文结构。

适合这些任务：

- 文艺照片、小红书人像、城市漫步、旅行、咖啡馆、家居、生活方式图文排版
- 根据照片数量自动选择固定排版模板
- 为上传图片生成自动裁剪锚点和避裁区域
- 中文、英文、中英混排封面与正文结构
- 小红书常用尺寸、封面标题、组图顺序、发布前检查

## Preview

| Single editorial cover | Diptych layout | Mini magazine carousel |
| --- | --- | --- |
| ![Single editorial portrait cover](assets/examples/portrait-single-editorial-cover.png) | ![Portrait diptych layout](assets/examples/portrait-diptych-breath.png) | ![Portrait mini magazine carousel](assets/examples/portrait-mini-magazine-carousel.png) |
| `single-editorial-cover` | `diptych-breath` | `mini-magazine-carousel` |
| 单张人物封面，强调留白和标题安全区 | 人物主图 + 细节图，适合两张图讲故事 | 7-9 张人物照片，适合固定杂志网格 |

## Style Library

这个 skill 内置多种小红书常用图像风格。用户只需要上传图片或输入大概方向，skill 会自动选择合适风格。

| Style | 中文说明 | 适合内容 | 视觉关键词 |
| --- | --- | --- | --- |
| `film-daily` | 胶片日常感 | 人像、咖啡、书、街角、生活碎片 | 低对比、柔和颗粒、自然光 |
| `city-editorial` | 城市编辑感 | 街拍、建筑、展览、书店、通勤 | 炭黑、银灰、玻璃、街道线条 |
| `clean-white-gallery` | 白色画廊感 | 护肤、香水、器物、花、极简穿搭 | 米白、软阴影、干净产品构图 |
| `warm-home-essay` | 温暖居家随笔 | 家居、做饭、阅读、植物、晨昏日常 | 奶油色、木质、亚麻、窗光 |
| `travel-postcard` | 旅行明信片感 | 城市漫步、酒店、岛屿、美术馆、路线 | 宽景、地点标签、浅蓝或沙灰 |
| `monochrome-portrait` | 单色人像感 | 人物写真、作品集、情绪封面 | 黑白/低饱和、强阴影、少文字 |
| `knowledge-card-minimal` | 极简知识卡 | 干货、清单、设计教学、成长笔记 | 编号、细线、清晰层级 |
| `soft-commercial` | 克制商业质感 | 产品种草、服务介绍、品牌内容 | 真实使用场景、细节、低营销感 |

## Layout Templates

根据照片数量自动选择固定模板：

| Photo count | Template | 用途 |
| --- | --- | --- |
| 1 | `single-editorial-cover` | 单张强图封面 |
| 2 | `diptych-breath` | 主图 + 细节图 |
| 3 | `triptych-quiet` | 一张主图 + 两张辅助图 |
| 4 | `gallery-grid-2x2` | 均衡四宫格或一大三小 |
| 5 | `archive-five` | 封面 + 四张碎片细节 |
| 6 | `storyboard-six` | 完整图文故事 |
| 7-9 | `mini-magazine-carousel` | 小型杂志组图 |
| 10+ | `edited-photo-essay` | 先筛选，再做照片专题 |

## Canvas Sizes

支持小红书常用比例：

| Ratio | Suggested pixels | 推荐场景 |
| --- | --- | --- |
| `3:4` | `1080x1440` / `1242x1660` | 默认图文、照片笔记、知识卡、旅行、人像 |
| `4:5` | `1080x1350` | 信息流封面、人物、生活方式、产品图 |
| `1:1` | `1080x1080` | 物件特写、方形拼图、简洁 quote |
| `4:3` | `1440x1080` | 横向风景、室内、建筑、桌面场景 |
| `9:16` | `1080x1920` | 沉浸竖图、全身人像、故事感视觉 |

## Language Modes

支持中文、英文和中英混排：

| Mode | 用法 |
| --- | --- |
| `zh-main` | 全中文为主，适合实用内容 |
| `zh-main-en-metadata` | 中文标题 + 英文杂志 metadata，默认高级感模式 |
| `bilingual-editorial` | 中英双语编辑感排版 |
| `en-main-zh-note` | 英文主标题 + 中文说明 |
| `en-only` | 全英文封面或作品集示例 |

## How To Use

安装后，在 Codex 里显式调用：

```text
Use $xiaohongshu-magazine-layout 我上传了 7 张城市人像，想做「周末独处感」小红书图文。请自动判断尺寸、图像风格、排版模板、裁剪方案，并使用中文主标题 + 英文 metadata。
```

只上传图片时：

```text
Use $xiaohongshu-magazine-layout 我只上传了几张人物照片，请自动判断尺寸、图像风格、封面标题和组图排版。
```

只有文字方向时：

```text
Use $xiaohongshu-magazine-layout 我想做一篇关于「周末独处感」的小红书图文，没有照片，请帮我生成适合的图片风格、拍摄方向和排版结构。
```

中英混排时：

```text
Use $xiaohongshu-magazine-layout 为这组城市人像做中英混排封面，中文主标题，英文做杂志 metadata。
```

## Output Example

```text
定位：城市人像 / 文艺生活方式 / 适合收藏的照片叙事
输入判断：上传照片 + 文字方向混合模式
尺寸选择：4:5，1080x1350，适合人物封面和小红书信息流
语言组合：zh-main-en-metadata，中文主标题 + 英文 metadata
图像风格：city-editorial + film-daily
固定样式：mini-magazine-carousel，适合 7-9 张人物照片
封面方案：城市里的一点安静 / CITY PORTRAIT 08
自动裁剪：封面锚定上半身与街道路口线条；细节页保留手、侧脸、衣角、窗影
组图节奏：封面 → 街景建立 → 人物近景 → 手部细节 → 影子/窗户 → 情绪停顿 → 收藏页
```

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
cp -R xiaohongshu-magazine-layout ~/.codex/skills/
```

Restart Codex or start a new thread so the skill can be discovered.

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
