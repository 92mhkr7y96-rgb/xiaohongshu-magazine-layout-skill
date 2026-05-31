# Language Composition

Use this reference when choosing Chinese, English, or Chinese-English bilingual text for Xiaohongshu layouts.

## Language Modes

### `zh-main`

- Use Chinese for title, subtitle, section labels, body copy, and CTA.
- Use tiny English only as optional metadata if it improves the magazine feeling.
- Best for: practical notes, product recommendations, knowledge cards, local lifestyle.

### `zh-main-en-metadata`

- Use Chinese for the main title and subtitle.
- Use English for metadata, issue labels, dates, place, mood, category, or tiny captions.
- Best default for high-end minimalist and literary Xiaohongshu layouts.
- Example structure:
  - Title: `城市里的一点安静`
  - Subtitle: `8张照片，排成一篇短篇`
  - Metadata: `CITY PORTRAIT / 08`

### `bilingual-editorial`

- Use Chinese as the emotional title and English as a quiet parallel line, or the reverse when the user asks for English-first.
- Keep the two languages separated by scale, line break, or position. Do not interleave every phrase.
- Best for: brand, travel, portfolio, fashion-lite, exhibitions, city portrait, design notes.

### `en-main-zh-note`

- Use English as the main title.
- Use Chinese as subtitle, body explanation, or CTA.
- Best for: international brand tone, English mood words, portfolio covers, fashion/editorial concepts.
- Avoid if the target reader needs fast practical scanning.

### `en-only`

- Use English for all visible cover text and structure.
- Best for: English portfolio, global brand examples, design mockups.
- For Xiaohongshu publishing, add a Chinese body summary unless the user requests English-only everywhere.

## Cover Text Rules

- Use one dominant title language. The secondary language should be 35%-60% of the title size.
- Keep Chinese title to 6-14 characters when possible.
- Keep English title to 2-5 words when possible.
- Use English metadata as uppercase, tiny, and sparse: `ISSUE 01`, `CITY WALK`, `DAILY NOTES`, `PORTRAIT STUDY`.
- Avoid decorative random English words that do not add information.
- Avoid translating every line. Translate only the title, subtitle, or section labels when the bilingual structure needs it.

## Bilingual Pairing Patterns

### Emotional Chinese + Editorial English

- Title: `把午后留白`
- English metadata: `AFTERNOON NOTES / 02`
- Use for literary daily photos and warm lifestyle notes.

### English Mood + Chinese Explanation

- Title: `SLOW WEEKEND`
- Subtitle: `一个人待着，也可以很丰盛`
- Use for mood-led, lifestyle, and travel posts.

### Chinese Practical + English Category

- Title: `让照片更有呼吸感`
- Metadata: `PHOTO LAYOUT GUIDE`
- Use for tutorials, checklists, and design tips.

### Place-Based Bilingual

- Title: `京都的雨天`
- Metadata: `KYOTO / RAIN WALK`
- Use for travel, city walks, cafes, exhibitions, and hotels.

## Body Copy Rules

- For Xiaohongshu, keep body copy Chinese by default for clarity and save-worthiness.
- Use English section labels only when they act like magazine chapter markers: `01 MOOD`, `02 DETAIL`, `03 ROUTE`.
- If writing English body copy, keep sentences short and natural. Avoid stiff translationese.
- If using both languages in body copy, give Chinese the explanation role and English the atmosphere role.

## Typography Rules

- Pair Chinese and English by contrast: Chinese title can be expressive; English metadata should be small, clean, and spaced normally.
- Do not use more than two font personalities in one design.
- Align bilingual lines to the same spine unless intentionally creating an editorial offset.
- Keep punctuation restrained. Prefer `/`, `.`, or small caps metadata over heavy brackets and decorative symbols.
- Do not mix too many capitalization styles. Pick uppercase metadata or sentence-case subtitle, not both everywhere.

## Automatic Selection

- If the user writes mostly Chinese and does not specify language, use `zh-main-en-metadata`.
- If the user asks for "英文感", "ins风", "杂志英文", or "English title", use `en-main-zh-note` or `bilingual-editorial`.
- If the user asks for "中英双语", "中英混排", or "bilingual", use `bilingual-editorial`.
- If the uploaded image contains a clear place, date, street, exhibition, product, or category cue, use English metadata for that cue.
- If the note is practical, tutorial, or product-heavy, keep the main title Chinese.

## Required Output For Language Tasks

Include:

- `语言模式`: selected mode and reason.
- `封面文字`: title, subtitle, metadata, and alternate bilingual option.
- `正文语言`: body language, section label language, CTA language.
- `混排规则`: scale relationship, alignment, spacing, capitalization, and punctuation.
