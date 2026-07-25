---
name: word-dynamic-beauty
description: Generate exact-text Victorian botanical typography images and matching 5-second Jimeng image-to-video prompts in which pressed flowers grow along the lettering while butterflies and a hummingbird enter naturally. Use when the user provides Chinese or other short text and asks for “万物生长效果的文字效果”, “万物生成效果”, botanical growing text, floral typography, or a corresponding 即梦/即梦AI video prompt.
---

# Word Dynamic Beauty

Turn short text into a finished botanical-typography tail-frame image and a ready-to-paste 5-second Jimeng image-to-video prompt.

## Inputs

Extract these without asking when the user has already supplied them:

- Exact text, preserved verbatim.
- Aspect ratio; default to `16:9`.
- Video duration; default to `5 seconds`.
- Animal preference; default to several butterflies and one hummingbird in the finished image. Follow explicit requests to omit or change them.

For unusually long text, reduce character size and spacing before considering multiple lines. Ask only if a line-break choice would materially change the requested composition.

## Workflow

1. Read [references/image-style.md](references/image-style.md).
2. Inspect `assets/victorian-botanical-typography-reference.jpg` with the available image-viewing tool. Treat it as a style and composition reference, never as an edit target.
3. Use the image generation/editing capability to create one finished tail-frame image.
   - Preserve the user's text exactly.
   - Make every character readable through ivory torn-paper shapes filled with pressed botanicals.
   - Keep a static top-down, aged-herbarium composition.
   - Include butterflies and a hummingbird only when allowed by the user's request.
4. Inspect the result at full size.
   - Verify exact text, character order, legibility, single-line layout, aspect ratio, and absence of unintended words or logos.
   - If the text is wrong or illegible, make one targeted correction that preserves the composition.
5. Read [references/jimeng-video-prompt.md](references/jimeng-video-prompt.md) and instantiate it with the exact text and animal preference.
6. Return:
   - The generated tail-frame image.
   - A ready-to-paste Jimeng prompt.
   - A short note telling the user to use the image as the required tail frame/end reference.

Save final deliverables in the active workspace output directory when one is defined. Use descriptive filenames derived from the text.

## Non-negotiable image rules

- Render the exact supplied text—no substitutions, omissions, duplicated characters, translations, extra title, or prominent decorative text.
- Keep the characters horizontally centered and readable.
- Use muted beige, sepia, dusty green, faded pink, and lavender.
- Use real pressed-flower, fern, leaf, stem, and handmade torn-paper textures.
- Keep corner labels decorative and visually subordinate.
- Avoid modern graphics, neon colors, glossy 3D, plastic flowers, vector styling, people, logos, and watermarks.

## Non-negotiable animation rules

- Treat the generated image as the exact final tail frame, not the opening frame.
- Infer an opening state with the same background and blank ivory torn-paper characters.
- Move only the plants growing inside the characters and any requested butterflies or hummingbird.
- Lock every other pixel: parchment, labels, stamps, tape, corner specimens, light, shadows, crop, and camera.
- Grow continuously along existing strokes. Never pop, dissolve, rewrite, morph, or replace the text.
- Make animals enter from outside the frame; never materialize them in the center.
- End by aligning naturally and exactly with the uploaded tail frame.
