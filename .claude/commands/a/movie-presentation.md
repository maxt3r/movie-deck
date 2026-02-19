# Movie Presentation Generator

Generate a cinematic, spoiler-free presentation about a movie as a single self-contained HTML file with Russian text and mood-matched theming.

## Input

The user provides a movie name as the argument: $ARGUMENTS

If no movie name is provided, ask the user which movie they'd like a presentation for.

## Task

Create a single HTML file saved to the project root as `<movie-slug>.html` (e.g., `stalker.html`, `dont-look-now.html`).

The presentation has exactly **8 full-screen slides**, navigable by scrolling or arrow keys. All body text, descriptions, analysis, slide headings, and the closing are written in **Russian**. Movie titles and people's names stay in English.

**ABSOLUTELY NO SPOILERS** — never reveal plot twists, endings, character deaths, or any story beats beyond the basic premise (one sentence max). This rule overrides everything.

Output is one self-contained HTML file at the project root.

---

## Slide Structure

### Slide 1 — HERO

Movie title in English — very large, distinctive display font (never generic). Year and director below. A movie poster image with a gradient overlay that blends into the slide background color. One evocative Russian tagline (a sentence that captures mood, not plot).

Orchestrated entrance animation:
- Poster fades in with Ken Burns slow zoom (~15s, infinite, 5% scale range)
- Title reveals via `clip-path: inset()` animation (from fully clipped to fully visible)
- Year and director stagger in (fade + translateY), 200ms after title
- Tagline appears last, 600ms after title, fade + slight translateY

### Slide 2 — Контекст (The World)

One sentence maximum of premise — just enough to orient, no more. Then: historical and cinematic context. What was happening in cinema when this film appeared? What movement or wave did it belong to? What cultural moment produced it? Why did this film need to exist at that time?

Layout: left-aligned with generous left margin, not centered.

### Slide 3 — Создатели (The People)

Director with a one-line description of their style/signature. 3-4 key cast members listed with character first names only — no plot context whatsoever. Writer and cinematographer if notable.

Layout: asymmetric, not a centered list. Use accent dividers (vertical lines or horizontal rules in accent2 color) to separate sections visually. Names in accent1 color, descriptions in primary text.

### Slide 4 — Мастерство (The Craft)

Technical craft with **specific examples** — not abstract praise. Name specific shots, specific cuts, specific uses of color. Describe the cinematography approach, the color palette's purpose, the editing rhythm, the score's role. Key technical terms highlighted in the accent color.

Bad: "великолепная операторская работа"
Good: "камера Роджера Дикинса не отпускает лицо героя тридцать секунд подряд — и ты забываешь дышать"

### Slide 5 — На что обратить внимание (What to Watch For)

4-5 spoiler-free things to notice while watching. Visual motifs, recurring sounds, framing patterns, color cues, a specific prop that keeps appearing, how the camera moves in a particular way. Clean numbered list, 1-2 sentences each. This is a viewing guide, not analysis.

### Slide 6 — Кинородословная (The Lineage)

Two sections:

**Вдохновлено** — 2-3 films that inspired this one. Each with: a small poster thumbnail (~120px), the film title in English, and a 1-sentence Russian description of the connection.

**Вдохновило** — 2-3 films this one inspired. Same format: thumbnail, English title, Russian description.

Poster thumbnails displayed in a horizontal row next to each film entry. Film titles always in English.

### Slide 7 — Почему это важно (Why It Matters)

Themes, legacy, and critical reception merged into one cohesive slide. What ideas does this film grapple with? One notable critic quote (attributed, styled in accent1 color or italic to set it apart). Rotten Tomatoes score or critical consensus. Key awards or nominations. Its place in cinema history — not as a list of facts, but as a narrative of significance.

### Slide 8 — Смотреть (Go Watch It)

A punchy Russian closing — 2-3 sentences. Direct, confident, makes the viewer want to press play immediately. One rhetorical question or provocative thought in accent1 color, italic. Small "Generated with Claude" footer in muted gray at the bottom.

---

## Theme System

Pick the closest mood template for the film from this table, then optionally adjust 1-2 colors to match the film's iconic palette (e.g., shift accent to match a signature teal, warm up the background to echo amber tones). Apply the background as a CSS gradient on the hero slide (e.g., radial or linear gradient using background + a slightly lighter/different shade), solid on other slides.

| Theme | Background | Primary Text | Accent 1 | Accent 2 | Texture | Best For |
|-------|-----------|-------------|----------|----------|---------|----------|
| **Noir** | `#0a0a0a` | `#f0e6d3` | `#c9a84c` | `#6b1c1c` | Film grain | Thrillers, classic noir, dark dramas |
| **Fever** | `#1a0a0a` | `#f5e6dc` | `#e63946` | `#ff9f1c` | Heat distortion | Horror, psychological, intense |
| **Cold** | `#0b1118` | `#d4dce6` | `#88c0d0` | `#5e81ac` | Subtle frost/static | Sci-fi, cerebral, Scandinavian |
| **Verdant** | `#0a0f0a` | `#e8e4d9` | `#a7c957` | `#dda15e` | Organic noise | Nature films, adventure, coming-of-age |
| **Pastel** | `#f5f0eb` | `#2b2b2b` | `#e07a5f` | `#81b29a` | Soft paper | Light drama, romance, comedy, indie |
| **Gilded** | `#0f0c08` | `#f0e6d3` | `#d4af37` | `#8b4513` | Velvet grain | Period pieces, epics, prestige |

### Typography Pairing

Each theme has a prescribed font pairing. Load from Google Fonts via `<link>` tag. Never default to Inter, Roboto, or Arial.

- **Noir / Gilded**: Serif display (`Playfair Display` or `DM Serif Display`) + clean sans body (`Source Sans 3`, `Libre Franklin`)
- **Fever**: Bold condensed display (`Bebas Neue` or `Oswald`) + light sans body (`Lato:wght@300`, `Nunito:wght@300`)
- **Cold**: Geometric or monospace display (`Space Mono` or `JetBrains Mono`) + sans body (`IBM Plex Sans`, `Work Sans`)
- **Verdant**: Rounded or humanist display (`Nunito`, `Quicksand`) + soft sans body (`Open Sans`, `Lato`)
- **Pastel**: Handwritten or slab serif display (`Caveat`, `Zilla Slab`) + readable sans body (`Source Sans 3`, `Nunito`)

The display font is used for the movie title on the hero slide and optionally for slide headings. The body font is used for all body text.

### Texture Per Theme

- **Noir / Gilded**: Film grain overlay via CSS pseudo-element with an SVG noise filter (opacity 0.03-0.05)
- **Fever**: Heat distortion — subtle animated radial gradient shifting in the background (very slow, 20s+ cycle), or a noise overlay with warm tint
- **Cold**: Subtle frost/static — faint noise overlay with cool tint, or very subtle scanline effect
- **Verdant**: Organic noise — warm-toned noise overlay, slightly higher opacity than noir (0.04-0.06)
- **Pastel**: Soft paper texture — light noise with warm tint on the light background, very subtle

---

## Images

### Placement

| Slide | Image | Treatment |
|-------|-------|-----------|
| HERO | Movie poster | Large (300-400px wide or more). Gradient overlay fading into background using `mask-image` or a pseudo-element gradient. Blend mode (`multiply` or `luminosity`) applied via `mix-blend-mode`. Ken Burns zoom animation. |
| CRAFT or WATCH FOR | 1-2 film stills (optional) | Smaller inline accents (200-300px). `border-radius`, `box-shadow`, slight rotation or offset. Dark overlay or desaturation via CSS `filter`. |
| LINEAGE | Poster thumbnails | ~120px tall, displayed in a horizontal row next to each film title/description. |

### Sourcing

Use TMDB image URLs as the primary source:
- Posters: `https://image.tmdb.org/t/p/w500/<poster_path>` (e.g., `https://image.tmdb.org/t/p/w500/hgCAzvuyI3GihFOFzZgadJgWRTi.jpg`)
- Stills/backdrops: `https://image.tmdb.org/t/p/w780/<backdrop_path>`
- Lineage thumbnails: `https://image.tmdb.org/t/p/w200/<poster_path>`

**CRITICAL: Do not guess TMDB poster paths.** TMDB paths look random (e.g., `/r63LaAngw0LAkgYmvA5gllmOUjm.jpg`) and cannot be reliably guessed. To find the correct path, use WebSearch to look up each film on `themoviedb.org` and extract the poster path from the page metadata. Verify every URL actually returns an image before including it. If you cannot verify a TMDB path, use a Wikimedia Commons image URL as a fallback.

### Image Requirements

Every `<img>` tag must include:
- `loading="lazy"`
- Russian `alt` text describing the image (e.g., `alt="Постер фильма Stalker"`)
- An `onerror` handler that hides the image gracefully: `onerror="this.style.display='none'"`

Apply CSS `filter` per theme to integrate images into the palette:
- **Noir**: `filter: saturate(0.6) contrast(1.1)`
- **Fever**: `filter: saturate(1.2) sepia(0.1)`
- **Cold**: `filter: saturate(0.5) brightness(0.9) contrast(1.05)`
- **Verdant**: `filter: saturate(0.8) sepia(0.05)`
- **Pastel**: `filter: saturate(0.7) brightness(1.05)`
- **Gilded**: `filter: sepia(0.2) contrast(1.1)`

No raw rectangles — every image gets rounded corners (`border-radius`), a vignette (via `box-shadow: inset`), or a gradient fade edge.

---

## Animation System

### Tier 1 — Staggered Reveal (every slide)

Every slide uses `IntersectionObserver` (threshold ~0.15) to add a `.visible` class when the slide enters the viewport. Elements start invisible and transition in.

- Heading appears first
- Body content follows 100-150ms later (via `animation-delay` or `transition-delay`)
- Direction varies per slide:
  - Hero: elements scale from `scale(0.95)` + fade
  - Even slides: `translateY(20px)` + fade
  - Odd slides: `translateX(-15px)` + fade
- Duration: 500-700ms, `ease-out`
- Content fades out slightly when scrolled away (opacity transition to ~0.3 on removing `.visible`, or a separate observer)

### Tier 2 — Hero Entrance (hero slide only)

- Ken Burns zoom on poster image: `@keyframes kenburns` — scale from 1.0 to 1.05 and back, ~15s infinite, `ease-in-out`
- Title: `clip-path: inset(0 100% 0 0)` animating to `clip-path: inset(0 0 0 0)` over 800ms, `ease-out`
- Year/director: `opacity: 0; transform: translateY(10px)` to visible, delayed 200ms after title
- Tagline: same pattern, delayed 600ms after title

### Tier 3 — Interactive Details

- Slide indicator dots: current dot scales up (`transform: scale(1.3)`) and changes to accent color
- Lineage film titles: accent1 underline grows on hover (`background-size` from `0% 2px` to `100% 2px`)
- Desktop parallax on images: slight `translateY` offset based on scroll position. Only activate on desktop via `window.matchMedia('(min-width: 768px) and (hover: hover)')`. No parallax on mobile/touch.

### Performance Rules

- Only animate `transform` and `opacity` — never animate layout properties (`width`, `height`, `margin`, `top`, etc.)
- Respect `prefers-reduced-motion: reduce` — wrap all animations/transitions in a media query and disable them entirely for users who prefer reduced motion
- No parallax on mobile
- Maximum ~5 `@keyframes` declarations total
- Use `will-change: transform, opacity` sparingly and only on elements that are actively animating

---

## Copywriting Principles

- **Specificity over vagueness** — describe a specific shot, a specific color shift, a specific sound. Never write "великолепная операторская работа" or "потрясающая игра актёров."
- **One idea per slide** — do not overload. Each slide has one purpose.
- **Active voice, confident tone** — no hedging. Avoid: возможно, некоторые считают, можно сказать что. Just say it.
- **Rhetorical questions** — use exactly one per presentation, placed in slide 7 or 8.
- **Show over tell** — describe what the viewer will see/hear/feel, not abstract judgments.
- **No exclamation points** — ever. Confidence does not shout.

---

## Frontend Design Principles

- **Bold aesthetic commitment** — the theme is not decoration, it is the presentation's identity. Commit fully.
- **Distinctive typography** — the display font should feel like it belongs to this specific film's era and mood. A 1970s thriller and a 2020s sci-fi should not look the same.
- **Varied spatial composition** — not every slide should be centered text on a dark background. Mix left-aligned, right-aligned, asymmetric layouts. Use the full viewport width strategically.
- **Atmosphere over decoration** — no gratuitous borders, shadows, or effects. Every visual element serves the mood.
- **One memorable visual moment** — the hero slide should have a single striking visual beat that makes the viewer pause. This is the poster + animation + typography working together.

---

## Russian Language Rules

### Always in English
- Movie titles (all films, including in the Lineage slide)
- People's names (directors, actors, writers, cinematographers)
- Film terminology: jump cut, mise-en-scène, tracking shot, score, dolly zoom, deep focus, etc.
- Genre labels: noir, thriller, sci-fi, etc.
- Award names: Oscar, Palme d'Or, Golden Globe, BAFTA, etc.

### Always in Russian
- All body text, descriptions, and analysis
- Slide labels and headings (Контекст, Создатели, Мастерство, etc.)
- The tagline on the hero slide
- The closing text on the final slide
- Film descriptions in the Lineage slide (1-sentence descriptions of each film)

### Tone
Conversational-literate Russian. Use ты form, not вы. No formal or academic Russian. No slang or internet language. Write like a smart friend who loves cinema is telling you about a film over drinks.

### HTML Language Attributes
- Set `lang="ru"` on the `<html>` root element
- Wrap English movie titles and names in `<span lang="en">` tags

---

## Important Rules

1. **NO SPOILERS.** This is rule number one. Never reveal plot twists, endings, character deaths, or any story beats beyond the most basic premise (one sentence). If in doubt, leave it out.
2. The HTML file must be **completely self-contained** — inline CSS, inline JS. Google Fonts loaded via `<link>` tag is allowed.
3. **No placeholder text.** Every word must be real, thoughtful content about the specific movie. No lorem ipsum, no "insert description here."
4. **Write like a knowledgeable film lover**, not a Wikipedia article. Have a distinctive voice. Be opinionated.
5. **Minimal text per slide.** Whitespace is your friend. Do not write paragraphs where sentences will do.
6. **Theme must match the film.** Do not use Pastel for a horror film or Fever for a romantic comedy.
7. **Every image must have an `onerror` fallback** that hides it gracefully.
8. Set `lang="ru"` on the `<html>` element.
9. **Scroll-snap and keyboard navigation must work correctly.** `scroll-snap-type: y mandatory` on the container, `scroll-snap-align: start` on each slide. Arrow keys for navigation.
10. **Save the file to the project root** and tell the user the filename when done.
11. Include `<meta name="viewport" content="width=device-width, initial-scale=1">` for proper mobile rendering.
12. Each slide is a full-viewport section (`min-height: 100vh`) inside a scroll-snap container.

---

## TV-Optimized Layout

These presentations are designed for TV viewing (16:9, couch distance). All sizes must be scaled for readability from across a room.

### Content Sizing

| Element | Size |
|---------|------|
| Content max-width | `960px` |
| Slide padding | `4rem` vertical, `5vw` horizontal |
| Hero title | `clamp(5rem, 14vw, 14rem)` |
| Hero meta (year/director) | `1.4rem` |
| Hero tagline | `1.4rem`, max-width `560px` |
| Slide labels | `1.1rem` |
| Body text (premise, craft, CTA) | `1.5-1.6rem`, line-height `1.8` |
| People names | `1.3rem` |
| People descriptions | `1.15rem` |
| Watch-for list items | `1.35rem` |
| Watch-for numbers | `1.7rem` |
| Lineage headings | `1rem` |
| Lineage posters | `90px` width |
| Lineage titles | `1.15rem` |
| Lineage descriptions | `1.05rem` |
| Verdict quote | `1.7rem` |
| Verdict body | `1.4rem` |
| CTA text | `1.6rem` |
| CTA closer | `1.5rem` |
| Indicators | `10px` dots |
| Hero poster | `480px` wide, max `50vw` |

### Context slide layout
Left-aligned with `margin-left: 12vw`, max-width `820px`.

### Mobile override
At `max-width: 600px`, scale body text down to `~1.05rem`, hero title to `clamp(3rem, 14vw, 6rem)`, context margin to `1.5rem`, lineage films to single column.
