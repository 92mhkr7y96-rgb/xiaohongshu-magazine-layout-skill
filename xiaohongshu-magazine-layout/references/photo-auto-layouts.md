# Photo Auto Layouts

Use this reference when a Xiaohongshu task is driven by literary photos, photo count, composition, fixed templates, auto layout, or auto cropping.

## Defaults

- Canvas: use `canvas-and-style-system.md` first. Default to 3:4 for most notes, use 4:5 for premium editorial covers, 1:1 for compact close-up grids, 4:3 for wide photos embedded in a vertical frame, and 9:16 only for immersive vertical portraits or story-like visuals.
- Safe area: keep important text and faces outside the outermost 5% of the canvas.
- Margin: use 8%-12% for photo-led covers, 6%-8% for multi-photo collages, and 12%-15% for very quiet literary layouts.
- Gutter: use 2%-3% between photo slots. Use larger gutters only for gallery-like layouts.
- Text: keep text outside the busiest photo area. Prefer title over white space, sky, wall, table, water, or shadow areas.
- Output every crop as a slot instruction: `slot`, `ratio`, `photo role`, `crop anchor`, `avoid cropping`, and `purpose`.

## Photo Diagnosis

Before choosing a template, classify each image:

- `hero`: strongest mood or subject; use for cover or largest slot.
- `wide-scene`: environment, street, room, landscape, skyline, table scene.
- `portrait-subject`: person, outfit, hand-held object, body detail.
- `detail`: texture, food close-up, product detail, hand, book, fabric, sign.
- `negative-space`: sky, wall, floor, table, water, shadow, curtain, window.
- `transition`: weaker image useful for rhythm, background, or small slot.

Choose the cover image by this order:

1. Strong mood plus clean negative space.
2. Clear subject with room for a title.
3. Best texture/detail if the note is object-led.
4. Avoid busy group photos, tilted screenshots, harsh artificial light, and images with important subject near all edges.

## Fixed Templates By Photo Count

### 1 Photo: `single-editorial-cover`

- Use when there is one strong literary image.
- Canvas: 4:5.
- Layout: full-bleed photo or photo occupying 72%-82% of canvas with one quiet text zone.
- Crop: preserve the main subject and create title space by anchoring toward the opposite side.
- Text: title top-left or lower-left; subtitle small; metadata optional top-right.

### 2 Photos: `diptych-breath`

- Use when two photos share mood, color, place, or subject.
- Canvas: 4:5.
- Layout: one large hero slot occupying 62%-70%; one smaller detail slot occupying 22%-30%.
- Crop: hero uses wide or portrait crop; detail uses square or 4:5 crop.
- Text: place title in the largest empty area, not between the two photos.
- Best for: travel, lifestyle, outfit detail, cafe, book, film-feel posts.

### 3 Photos: `triptych-quiet`

- Use when one hero image and two supporting details exist.
- Canvas: 4:5.
- Layout: hero slot 60%-66%; two stacked small slots 16%-20% each, or one horizontal strip plus two details.
- Crop: hero keeps atmosphere; small slots can crop tighter on texture.
- Text: title occupies a clean margin band or negative-space corner.
- Avoid: three equal-sized images unless the set is intentionally archival.

### 4 Photos: `gallery-grid-2x2`

- Use for balanced photo sets with similar quality.
- Canvas: 4:5.
- Layout: 2x2 grid with generous gutters, or one large slot plus three small slots when one photo is clearly strongest.
- Crop: normalize color temperature and horizon lines; keep subjects centered within each slot.
- Text: use a slim top or bottom band; avoid putting title over all four images.
- Best for: travel recap, daily fragments, outfit details, room corners.

### 5 Photos: `archive-five`

- Use when there is one cover image plus four fragments.
- Canvas: 4:5 cover; carousel pages may use 3:4 or 4:5.
- Layout: cover uses `single-editorial-cover`; inner collage uses one large vertical slot, two medium slots, two tiny texture slots.
- Crop: reserve tiny slots for details only. Do not put faces in tiny slots.
- Text: keep labels tiny, like magazine captions.

### 6 Photos: `storyboard-six`

- Use for a complete literary carousel.
- Canvas: 4:5 for cover; 3:4 or 4:5 for inner pages.
- Layout: one cover, four story pages, one summary/save page.
- Page rhythm:
  1. Cover hero image.
  2. Wide scene.
  3. Detail pair.
  4. Portrait/object focus.
  5. Quiet mood or transition.
  6. Text checklist or closing page.
- Crop: alternate wide, close, wide, close to avoid monotony.

### 7-9 Photos: `mini-magazine-carousel`

- Use for full Xiaohongshu photo essays.
- Canvas: 4:5 recommended.
- Layout: do not force all photos into one page. Use a carousel with 1-2 photos per page.
- Page rhythm:
  - Page 1: cover.
  - Pages 2-3: scene establishment.
  - Pages 4-6: detail and texture.
  - Pages 7-8: personal note, route, or method.
  - Final page: save list, map/list, or closing quote.
- Crop: choose one dominant crop style per page and keep gutters consistent.

### 10+ Photos: `edited-photo-essay`

- Use when the user provides many photos.
- Select 6-9 strongest photos first. Do not use every photo unless requested.
- Group by scene, color, or narrative beat.
- Make a cover, then build pages around contrasts: wide/detail, people/object, bright/quiet, outside/inside.
- Put overflow photos into optional alternates, not the main layout.

## Auto Crop Rules

- Face/person: anchor to eyes or upper body; never crop through eyes, mouth, fingers, or joints.
- Object/product: anchor to label or recognizable silhouette; leave 8%-12% breathing room around the object.
- Landscape/street: anchor to horizon, doorway, window, vanishing line, or brightest negative space.
- Food/table: anchor to plate edge, hand, steam, utensil, or table line; avoid cutting the main dish awkwardly.
- Architecture/interior: keep vertical lines straight when possible; crop along walls, windows, shelves, or shadows.
- Text in photo: either keep it fully visible or crop it out. Do not leave half-readable text.
- Busy image: crop tighter on one subject, or demote to a small detail slot.
- Weak image: use as background texture only if color and grain match the set.

## Output Format For Photo Layout Tasks

For every layout, include:

- `照片诊断`: photo count, orientation mix, strongest photo, weakest photo, repeated visual motif.
- `尺寸选择`: final ratio, export pixels, and multi-page consistency rule.
- `图像风格`: chosen style from `canvas-and-style-system.md`.
- `模板`: selected fixed template and why.
- `画布`: ratio, margin, gutter, safe area.
- `自动裁剪`: slot-by-slot crop anchors and avoid rules.
- `排版`: title position, subtitle position, metadata, caption style.
- `小红书适配`: cover readability, carousel rhythm, save-worthiness.
