# Canvas And Style System

Use this reference when choosing Xiaohongshu canvas sizes, image ratios, image styles, or automatic combinations from uploaded photos and rough text directions.

## Common Xiaohongshu Canvas Sizes

Prefer one consistent ratio across a multi-image note. Mixed ratios can cause inconsistent browsing rhythm or unexpected platform cropping.

| Ratio | Suggested pixels | Best for | Avoid when |
| --- | --- | --- | --- |
| `3:4` | `1080x1440` or `1242x1660` | Default cover, photo notes, product notes, knowledge cards, travel, portrait, most carousel pages | The source image is extremely wide and cannot be cropped safely |
| `4:5` | `1080x1350` | Feed-first covers, editorial portraits, lifestyle, product still life, balanced text plus photo layouts | The design needs very tall vertical storytelling |
| `1:1` | `1080x1080` | Avatar-like covers, object close-ups, grid/collage feeling, album fragments, simple quotes | Long titles, full-body portraits, tall scenes |
| `4:3` | `1440x1080` | Landscape, room, table, architecture, wide travel scenes embedded in a vertical frame | Main feed cover when vertical screen area matters |
| `9:16` | `1080x1920` | Immersive vertical photos, full-body portrait, vlog-like visual, story-style image | Dense text, multi-photo collage, notes that need quick feed readability |

Default decision:

1. Use `3:4` when unsure.
2. Use `4:5` for premium editorial covers with strong title and image balance.
3. Use `1:1` only when the image set is object-led, close-up-led, or intentionally grid-like.
4. Use `4:3` for wide photos by placing them inside a 3:4 or 4:5 canvas with paper margins, unless the user explicitly wants horizontal output.
5. Use `9:16` only for immersive vertical visual impact or full-body portrait sets.

## Safe Area And Export Rules

- Keep title, faces, hands, product labels, and key objects outside the outermost 5% of the canvas.
- Keep cover title inside the central 85%-90% of width so it remains readable after preview crops.
- Use `1080px` as the short-side baseline unless the user requests a larger export.
- For carousels, keep all pages the same ratio and close visual density.
- When source images have mixed orientations, choose the final canvas by the cover image, then fit other photos into slots.

## Image Style Library

Choose one primary style and, if needed, one secondary accent. Do not mix more than two.

### `film-daily`

- Mood: quiet, natural, diary-like, literary.
- Works for: portraits, travel, cafes, books, street corners, daily fragments.
- Visuals: soft grain, warm gray, natural light, muted contrast, imperfect but intentional framing.
- Text: small editorial metadata, calm title, short subtitle.

### `city-editorial`

- Mood: urban, restrained, cinematic.
- Works for: street portraits, architecture, commuting, exhibitions, bookstores.
- Visuals: charcoal, silver gray, glass, concrete, crosswalks, window reflections.
- Text: confident title, small English issue/date/place line.

### `clean-white-gallery`

- Mood: gallery, product, quiet luxury.
- Works for: skincare, perfume, home objects, ceramics, flowers, minimal outfits.
- Visuals: off-white paper, soft shadow, controlled product/object composition.
- Text: sparse title, thin divider, tiny captions.

### `warm-home-essay`

- Mood: intimate, soft, lived-in.
- Works for: home, cooking, reading, pets, plants, morning/evening routines.
- Visuals: cream, linen, wood, window light, soft corners, tactile detail.
- Text: gentle title, warm subtitle, page labels as diary entries.

### `travel-postcard`

- Mood: place-based, airy, collected.
- Works for: city walks, islands, hotels, museums, scenic routes.
- Visuals: wide scene plus details, map/list cues, pale blue or sand-gray accents.
- Text: place name, date, route, tiny notes.

### `monochrome-portrait`

- Mood: focused, mature, art-photo.
- Works for: personal portraits, portfolio, fashion-lite, emotional notes.
- Visuals: black/white or low-saturation color, strong shadow, face/gesture focus.
- Text: very few words, generous margin, no decorative elements.

### `knowledge-card-minimal`

- Mood: clean, useful, collectible.
- Works for: tips, frameworks, checklists, personal growth, design teaching.
- Visuals: photo plus structured text, numbered sections, thin rules, neutral paper.
- Text: readable hierarchy, clear labels, no dense paragraphs on cover.

### `soft-commercial`

- Mood: trustworthy, refined, non-pushy.
- Works for: product recommendations, service introductions, brand posts.
- Visuals: product proof, context scene, detail texture, restrained accent color.
- Text: benefit-led but calm; avoid hard-sell language.

## Auto Combination From Inputs

### Uploaded Photos Only

1. Count photos and classify orientation.
2. Choose the strongest cover image by mood plus safe title space.
3. Infer style from photo cues:
   - Street/window/concrete: `city-editorial`.
   - Warm table/book/coffee/home: `warm-home-essay` or `film-daily`.
   - Product/object/white surface: `clean-white-gallery` or `soft-commercial`.
   - Landscape/route/place: `travel-postcard`.
   - Face/gesture/shadow: `monochrome-portrait` or `film-daily`.
4. Choose canvas by cover image and intended feed impact.
5. Choose layout from `photo-auto-layouts.md`.
6. Generate title options from visible mood, place, object, or action.

### Rough Text Direction Only

1. Extract topic, audience, desired mood, and note type.
2. Choose a visual style that matches the topic.
3. Recommend an image shot list if no images exist.
4. Choose canvas and fixed layout template based on expected image count.
5. Generate cover title, subtitle, carousel structure, and body copy.

### Uploaded Photos Plus Text Direction

1. Let photos decide canvas, crop safety, and template feasibility.
2. Let text direction decide title promise, body angle, and page sequence.
3. If text and photo mood conflict, preserve the photo mood and soften the copy rather than forcing a mismatched visual style.
4. Mark assumptions and offer one alternate style only when it would materially change the result.

## Required Auto-Combination Output

For automatic composition tasks, include:

- `输入判断`: photos only, text only, or mixed input.
- `尺寸选择`: ratio, pixels, safe area, and reason.
- `语言组合`: Chinese, English, or bilingual mode from `language-composition.md`.
- `图像风格`: selected style and visual treatment.
- `模板选择`: photo-count template and layout logic.
- `自动组合`: which image or imagined shot goes to each slot/page.
- `标题与正文`: cover copy and body direction derived from the input.
