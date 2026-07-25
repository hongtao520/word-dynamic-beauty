# Tail-frame image specification

Use the bundled image as the primary visual reference:

`../assets/victorian-botanical-typography-reference.jpg`

## Generation prompt template

```text
Use case: stylized-concept
Asset type: 16:9 botanical typography tail frame for image-to-video

Create a wide Victorian herbarium page on naturally aged yellowed parchment with subtle foxing, faded stains, worn deckled edges, paper fibers and antique archival texture.

In the center, arrange real pressed flowers, dried lavender, ferns, daisies, faded roses, leaves and delicate stems into the clearly readable exact text:

“{{TEXT}}”

Preserve the text verbatim. Keep every character complete, correctly ordered and horizontally centered in one line. Build each character over a softly raised ivory handmade torn-paper silhouette. Plants follow the original stroke structure precisely, with pale torn edges and subtle paper shadows.

Decorate the corners with restrained nineteenth-century herbarium labels, tiny illegible Latin handwriting, specimen numbers, archival stamps, old tape, botanical cards and dried fern specimens. Keep the center uncluttered.

{{ANIMAL_CLAUSE}}

Muted beige, sepia brown, dusty green, faded pink and lavender palette. Peaceful, poetic and nostalgic. Flat top-down composition, handmade pressed-botanical collage, soft natural light, high detail, 16:9.

Constraints: exact text only; correct spelling and character order; readable structure; no extra prominent text; no modern elements; no neon; no plastic flowers; no glossy 3D; no cartoon vector style; no people; no logo; no watermark.
```

Default `{{ANIMAL_CLAUSE}}`:

```text
Add several small vintage natural-history butterflies and one hummingbird in the surrounding negative space, positioned gracefully without covering the text.
```

If animals are excluded:

```text
Do not include butterflies, birds, insects or other animals.
```

## Validation

Check:

- The exact string is present once.
- No character is missing, duplicated, merged, or replaced.
- Character silhouettes remain legible beneath the plants.
- Decorative labels do not compete with the main text.
- The image has enough stable negative space for animation.
