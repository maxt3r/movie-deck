# Movie Presentation Generator

Generate a cinematic movie presentation as a single self-contained HTML file with Russian text, mood-matched theming, and a post-watch discussion section.

## Input

The user provides a movie name as the argument: $ARGUMENTS

If no movie name is provided, ask the user which movie they'd like a presentation for.

## Task

Create a single HTML file saved to the project root as `<movie-slug>.html` (e.g., `stalker.html`, `dont-look-now.html`).

The presentation has **two acts**: a spoiler-free pre-watch section (~8 slides) and a post-watch discussion section (3-5 slides), separated by a visual divider. All text is written in **Russian**, including names and titles (transliterated to Cyrillic). English appears only in parentheses for cinema vocabulary definitions and original film titles. Navigable by scrolling or arrow keys.

**ABSOLUTELY NO SPOILERS IN ACT I** — never reveal plot twists, endings, character deaths, or any story beats beyond the basic premise (one sentence max). This rule overrides everything. The post-watch section (Act II) may contain full spoilers.

Output is one self-contained HTML file at the project root.

---

## Slide Structure

### ACT I — До просмотра (Before Watching)

These slides are **strictly spoiler-free**. The ABSOLUTELY NO SPOILERS rule applies to every word.

#### Slide 1 — Герой (Hero)

Russian official title — very large, distinctive display font (never generic). Original English title and year in parentheses below, smaller: "Славные парни (Goodfellas, 1990)". Director name in Cyrillic below. A movie poster image with a gradient overlay that blends into the slide background color. One evocative Russian tagline (a sentence that captures mood, not plot).

Orchestrated entrance animation:
- Poster fades in with Ken Burns slow zoom (~15s, infinite, 5% scale range)
- Title reveals via `clip-path: inset()` animation (from fully clipped to fully visible)
- Year and director stagger in (fade + translateY), 200ms after title
- Tagline appears last, 600ms after title, fade + slight translateY

#### Slide 2 — Мир фильма (The World)

One sentence maximum of premise — just enough to orient, no more. Then: the world you're about to enter. What era, what mood, what texture of life does this film inhabit? What was happening in cinema when it appeared? What movement or wave did it belong to? What cultural moment produced it?

This slide sets the *feeling*, not just the facts. The viewer should feel the atmosphere before pressing play.

Layout: left-aligned with generous left margin, not centered.

**Narrative link:** This is the entry point — the opening line should pull you in like the first shot of the film itself.

#### Slide 3 — Создатели (The People)

Director with a one-line description of their style/signature — what makes their work distinctive *on this specific film*, not their career summary. 3-4 key cast members with character first names (in Cyrillic) — no plot context whatsoever. Writer and cinematographer if notable.

All names in Cyrillic with (English) on first mention: "Роджер Дикинс (Roger Deakins) — оператор, чей свет в этом фильме работает как отдельный персонаж."

Layout: asymmetric, not a centered list. Use accent dividers (vertical lines or horizontal rules in accent2 color) to separate sections visually. Names in accent1 color, descriptions in primary text.

**Narrative link:** Opening line connects to the world established on the previous slide — "Этот мир построили..."

#### Slide 4 — Мастерство (The Craft)

Technical craft with **specific examples** — not abstract praise. Name specific shots, specific cuts, specific uses of color. Describe the cinematography approach, the color palette's purpose, the editing rhythm, the score's role.

**Inline technique definitions:** When a cinematic term appears, include a brief conversational definition on first use:

> "Рефн использует диегетический звук (diegetic sound — звук, который слышат сами персонажи) почти без музыки в первые десять минут, и тишина становится персонажем"

Rules for definitions:
- Max 3-4 technique definitions per entire presentation (not per slide)
- Only define terms that are genuinely useful for watching *this specific film*
- Each definition is one clause embedded in the sentence, not a separate paragraph
- Format: "русский термин (English term — краткое определение)"

Bad: "великолепная операторская работа"
Good: "камера Дикинса держит крупный план (close-up) лица тридцать секунд, и ты забываешь дышать"

**Narrative link:** "Вот что делает этот фильм особенным..." — builds on who made it (People) to how they made it.

#### Slide 5 — На что обратить внимание (What to Watch For)

4-6 spoiler-free viewing cues. **Scene-anchored and specific** — tell the viewer *where* to look and *what* to notice, not *why*.

Good:
> "1. В первой сцене за рулём — обратите внимание на руки. Рефн снимает руки крупным планом чаще, чем лица"
> "2. Когда камера впервые покажет ресторан — посмотрите, какой единственный яркий цвет есть в кадре"

Bad:
> "1. Обратите внимание на цветовую палитру"
> "2. Следите за операторской работой"

Rules:
- Anchor to a recognizable moment ("first scene," "when X first appears," "the restaurant scene")
- Say *what* to look for and *where*, not *why* — let the viewer discover the meaning
- Numbered list, each cue is one sentence
- This is the viewer's "mission briefing"

**Narrative link:** "Теперь, когда знаешь, как это сделано — вот твоя задача..." — transitions from craft to action.

#### Slide 6 — Кинородословная (The Lineage)

Two sections:

**Вдохновлено** — 2-3 films that inspired this one. Each with: a small poster thumbnail (~90px), Russian title with original in parentheses ("Таксист (Taxi Driver, 1976)"), and a 1-sentence Russian description of the connection.

**Вдохновило** — 2-3 films this one inspired. Same format: thumbnail, Russian title with original in parentheses, Russian description.

Poster thumbnails displayed in a horizontal row next to each film entry.

**Narrative link:** "Этот фильм не появился из ниоткуда..." — places the film in context.

#### Slide 7 — Почему это важно (Why It Matters)

Themes, legacy, and critical reception merged into one cohesive slide. What ideas does this film grapple with? One notable critic quote (attributed, styled in accent1 color or italic to set it apart). Critical consensus or Rotten Tomatoes score in Russian ("рейтинг критиков: 96%"). Key awards or nominations (with original award names in parentheses: "Золотая пальмовая ветвь (Palme d'Or)"). Its place in cinema history — not as a list of facts, but as a narrative of significance.

**Narrative link:** Connects the lineage to legacy — "Фильм, который изменил..."

#### Slide 8 — Смотреть (Go Watch It)

A punchy Russian closing — 2-3 sentences. Direct, confident, makes the viewer want to press play immediately. One rhetorical question or provocative thought in accent1 color, italic. Small "Generated with Claude" footer in muted gray at the bottom.

**Narrative link:** This is the climax of the pre-watch arc. Everything has been building to "press play now."

---

### DIVIDER — После фильма

A full-bleed visual gate slide:
- Large centered text: "После фильма"
- Subtitle: "Дальше — спойлеры. Возвращайтесь после просмотра."
- **Inverted color scheme:** if the theme is dark background with light text, this slide flips to light background with dark text (or uses the theme's accent1 as background). If the theme is light (Pastel), go darker.
- No navigation indicator dot for this slide — it is a separator, not content
- Subtle animated horizontal line or border element
- The viewer stops scrolling here before watching the film

---

### ACT II — После просмотра (After Watching)

**SPOILERS ALLOWED** in this section. This is where the educational depth lives.

Post-watch slides use a slightly shifted accent color (muted variant of accent1, or accent2 promoted) to visually signal "you're in the post-watch zone." Same typography, same grid, different color feel.

The number of post-watch slides is **flexible per film** — some warrant 2 breakdown slides, others need only 1. Typical range: 3-5 slides.

#### Slide 9 — Разбор (The Breakdown)

Spoiler-rich scene analysis. Now that the viewer has seen the film:
- What specific scenes meant — hidden symbolism, visual metaphors they may have missed
- The ending unpacked — what happened and what it signifies
- Connections between early and late scenes that only make sense in retrospect
- Directorial choices that are invisible on first viewing

Be specific: name scenes, describe shots, reference dialogue. This is the reward for watching attentively. Use the technique definitions from the Craft slide if they apply here too (no need to re-define them).

Layout: body text left-aligned with generous margins. For two-slide breakdowns, use different layout patterns on each (e.g., one left-aligned, one with a pull quote or image accent) to maintain visual variety.

For complex films, split into two slides: one for craft/technique analysis, one for thematic/narrative analysis.

#### Slide 10 — Обсуждение (Discuss)

4-6 discussion prompts for the group. These are questions to talk about with whoever you watched with:

- "Заметили ли вы, что..." (Did you notice that...)
- "Как вы думаете, почему режиссёр..." (Why do you think the director...)
- "Сравните первую и последнюю сцену..." (Compare the first and last scene...)
- "Что бы изменилось, если бы..." (What would change if...)

Rules:
- Use вы form here (addressing a group, not an individual)
- Each prompt should spark genuine debate, not have an obvious answer
- Mix observation prompts ("did you notice") with interpretation prompts ("what do you think")
- Number them, keep each to 1-2 sentences

#### Slide 11 — Что смотреть дальше (Watch Next)

3-4 curated film recommendations with:
- Poster thumbnail (~90px, from TMDB)
- Russian title with original in parentheses
- One-sentence Russian pitch explaining *why* to watch this next — not just "similar genre" but the specific connection ("если тебя зацепил монтаж в ресторанной сцене, этот фильм — два часа такого ритма")

These are more curated than the Lineage slide. Lineage shows historical influence; Watch Next says "if you loved *this specific aspect*, you'll love *this film*."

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
| WORLD or CRAFT | 1-2 film stills (strongly encouraged) | Use TMDB backdrop images (`/t/p/w780/`). Smaller inline (200-300px wide), `border-radius`, `box-shadow`, slight rotation. Dark overlay or desaturation via CSS `filter`. If no verified still is available, use a tinted gradient block in the theme's accent colors as a visual anchor instead of leaving the slide text-only. |
| LINEAGE | Poster thumbnails | ~90px wide, displayed in a horizontal row next to each film title/description. |
| DIVIDER | None | Full-bleed background only — inverted theme colors, no images |
| BREAKDOWN | Film stills (optional) | If a specific scene is discussed in detail, a still can accompany it. Same treatment as CRAFT stills. |
| WATCH NEXT | Poster thumbnails | Same format as LINEAGE — ~90px posters next to each recommendation. |

### Sourcing

Use TMDB image URLs as the primary source:
- Posters: `https://image.tmdb.org/t/p/w500/<poster_path>` (e.g., `https://image.tmdb.org/t/p/w500/hgCAzvuyI3GihFOFzZgadJgWRTi.jpg`)
- Stills/backdrops: `https://image.tmdb.org/t/p/w780/<backdrop_path>`
- Lineage thumbnails: `https://image.tmdb.org/t/p/w200/<poster_path>`

**CRITICAL: Do not guess TMDB poster paths.** TMDB paths look random (e.g., `/r63LaAngw0LAkgYmvA5gllmOUjm.jpg`) and cannot be reliably guessed. To find the correct path, use WebSearch to look up each film on `themoviedb.org` and extract the poster path from the page metadata. Verify every URL actually returns an image before including it. If you cannot verify a TMDB path, use a Wikimedia Commons image URL as a fallback.

### Image Requirements

Every `<img>` tag must include:
- `loading="lazy"`
- Russian `alt` text describing the image (e.g., `alt="Постер фильма Сталкер"`)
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
- **Divider slide exception:** The divider uses a different entrance — a horizontal line expands from center outward (`scaleX(0)` to `scaleX(1)`), then text fades in above it. No exit fade — it stays fully visible when in view.

### Tier 2 — Hero Entrance (hero slide only)

- Ken Burns zoom on poster image: `@keyframes kenburns` — scale from 1.0 to 1.05 and back, ~15s infinite, `ease-in-out`
- Title: `clip-path: inset(0 100% 0 0)` animating to `clip-path: inset(0 0 0 0)` over 800ms, `ease-out`
- Year/director: `opacity: 0; transform: translateY(10px)` to visible, delayed 200ms after title
- Tagline: same pattern, delayed 600ms after title

### Tier 3 — Interactive Details

- Slide indicator dots: current dot scales up (`transform: scale(1.3)`) and changes to accent color
- Navigation dots visually distinguish pre-watch from post-watch: a wider gap (~12px instead of ~6px) between the last pre-watch dot and first post-watch dot. The divider slide has no dot. Post-watch dots use `accent2` color instead of `accent1` to signal the shift.
- Lineage and Watch Next film titles: accent1 underline grows on hover (`background-size` from `0% 2px` to `100% 2px`)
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
- **Rhetorical questions** — use exactly one in the body prose, placed in slide 7 or 8. Discussion prompts on the post-watch slide are questions by nature and do not count toward this limit.
- **Show over tell** — describe what the viewer will see/hear/feel, not abstract judgments.
- **No exclamation points** — ever. Confidence does not shout.
- **Narrative arc across slides** — the pre-watch slides are not isolated info cards. Each slide's opening line subtly connects to the previous one, building momentum toward "press play." Think of the pre-watch section as a story: enter the world → meet the creators → discover the craft → receive your mission → see the lineage → understand why it matters → go.
- **Inline education, not lectures** — see Craft slide (Slide 4) for format, limits, and examples. Definitions should feel conversational, never like a textbook.
- **Scene-anchored specificity** — see Watch For slide (Slide 5) for rules and good/bad examples. Vague cues are useless.

---

## Frontend Design Principles

- **Bold aesthetic commitment** — the theme is not decoration, it is the presentation's identity. Commit fully.
- **Distinctive typography** — the display font should feel like it belongs to this specific film's era and mood. A 1970s thriller and a 2020s sci-fi should not look the same.
- **Varied spatial composition** — not every slide should be centered text on a dark background. Mix left-aligned, right-aligned, asymmetric layouts. Use the full viewport width strategically.
- **Atmosphere over decoration** — no gratuitous borders, shadows, or effects. Every visual element serves the mood.
- **One memorable visual moment** — the hero slide should have a single striking visual beat that makes the viewer pause. This is the poster + animation + typography working together.

---

## Russian Language Rules

### Default: Everything in Russian

- **Movie title on hero slide:** Russian official title + original in parentheses. "Славные парни (Goodfellas, 1990)"
- **People's names:** Cyrillic transliteration with English in parentheses on **first mention only**. "Мартин Скорсезе (Martin Scorsese)" on the People slide, then just "Скорсезе" on all subsequent slides.
- **Character names:** Always Russian transliteration. "Генри Хилл" not "Henry Hill."
- **All body text, descriptions, analysis, slide headings, taglines, closers:** Russian. No exceptions.

### English in parentheses only for:

- **Cinema vocabulary on first use:** "глубина резкости (depth of field)" — the parenthetical doubles as a teaching moment. Max 3-4 such definitions per presentation.
- **Original film titles** in Lineage and Watch Next slides: "Таксист (Taxi Driver, 1976)"
- **Awards with original names:** "Золотая пальмовая ветвь (Palme d'Or)"

### Never in English

- Slide titles
- Body prose, adjectives, descriptions
- Rotten Tomatoes scores — use the number with a Russian label ("рейтинг критиков: 96%")

### Tone

Conversational-literate Russian. Use ты form, not вы (except in the post-watch Discussion slide, which addresses a group). No formal or academic Russian. No slang or internet language. Write like a smart friend who loves cinema telling you about a film over drinks.

### HTML Language Attributes

- Set `lang="ru"` on the `<html>` root element
- Do NOT wrap names or titles in `<span lang="en">` tags — everything stays visually uniform
- Parenthetical English text is rendered as plain inline text within the same HTML element as the surrounding Russian. No special markup needed.

---

## Visual Polish Pass

After generating the initial HTML with correct content and structure, do a second pass to elevate the visual quality. Read the file back, then review and rewrite the CSS and markup with these goals. This is the difference between "works correctly" and "screenshot-worthy."

### Typography
- The display font must feel like it was chosen *for this specific film*. A 1972 crime thriller and a 2017 sci-fi should never share a font. Go beyond the theme defaults if a better Google Fonts option exists for the era and mood — the theme table is a starting point, not a ceiling.
- Check font weight contrast: the title should feel heavy and commanding, body text light and effortless. If they feel similar, increase the spread.
- Letter-spacing on the slide labels — open it up (`0.2-0.4em`). Slide labels should whisper, not speak.

### Spatial Composition
- Audit every slide for "centered text on dark background" syndrome. At least 3 of the pre-watch slides should break this pattern: left-aligned with wide margin, right-aligned, split layout, text overlapping an image edge, content pinned to the bottom third.
- Look for opportunities to use the full viewport width — a quote that stretches wider than the content column, a divider that bleeds to the edge, an image that escapes its container.
- Vary vertical rhythm between slides. Not every slide should vertically center its content. Some content works better in the top third or bottom third.

### Atmosphere & Depth
- The hero slide background should never be a flat solid color. Use a radial or multi-stop gradient, or layer a subtle secondary gradient on top of the base.
- Check that the theme texture (grain, noise, frost) is actually visible but not distracting. Adjust opacity if needed.
- Add at least one unexpected visual detail that rewards close attention: a decorative rule with a custom pattern, a subtle color shift on the hero gradient, an accent-colored glow behind the poster image, a thin border on one edge of a slide.

### Motion Quality
- The hero entrance should feel *orchestrated*, not simultaneous. Verify the stagger timing: poster first, title 200ms later, meta 400ms, tagline 800ms. If elements appear at the same time, the entrance feels flat.
- Check that scroll-away fade-out works — content should dim to ~0.3 opacity when leaving the viewport, so only the current slide feels alive.
- Hover states on the lineage and watch-next slides should feel responsive and polished. The underline animation should be smooth, not instant.

### Anti-Slop Checklist
Before saving the file, verify these are all true:
- [ ] No two slides have identical layout (centered text, same margins, same structure)
- [ ] The display font is not Inter, Roboto, Arial, Space Grotesk, or any system font
- [ ] At least one visual element would make someone pause and look closer
- [ ] The color palette feels like *this film*, not a generic dark theme
- [ ] Gradient, texture, or layering creates depth — the page doesn't feel flat
- [ ] The hero slide is the single most visually striking moment in the presentation
- [ ] Pre-watch slides build narrative momentum — each opening line connects to the previous slide
- [ ] Post-watch slides feel like a distinct "second act" — shifted accent color, different energy
- [ ] The divider slide is visually striking and clearly says "stop here before watching"
- [ ] Inline technique definitions read naturally within sentences, not as interruptions
- [ ] Viewing cues name specific scenes or moments, not vague observations
- [ ] All names are in Cyrillic (no English names in the body text)
- [ ] English appears only in parentheses for technical terms and original titles

---

## Important Rules

1. **NO SPOILERS IN ACT I.** The pre-watch section (slides 1-8) is strictly spoiler-free — never reveal plot twists, endings, character deaths, or any story beats beyond the most basic premise (one sentence). The post-watch section (after the divider) may contain full spoilers. This rule overrides everything.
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
13. **The divider slide is mandatory.** Every presentation must have the "После фильма" divider between Act I and Act II. It must be visually distinct (inverted colors) and clearly communicate that spoilers follow.
14. **Post-watch slide count is flexible.** Generate 3-5 post-watch slides depending on the film's complexity. A simple genre film might need 3; a layered art film might need 5. Use judgment.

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
| Why It Matters quote | `1.7rem` |
| Why It Matters body | `1.4rem` |
| CTA text | `1.6rem` |
| CTA closer | `1.5rem` |
| Indicators | `10px` dots |
| Hero poster | `480px` wide, max `50vw` |
| Divider title | `clamp(4rem, 10vw, 10rem)` |
| Divider subtitle | `1.4rem` |
| Breakdown body | `1.5rem`, line-height `1.8` |
| Discussion prompts | `1.4rem` |
| Watch Next posters | `90px` width |
| Watch Next titles | `1.15rem` |
| Watch Next descriptions | `1.1rem` |

### Body slide layout
Default for text-heavy slides (World, People, Craft, Breakdown): left-aligned with `margin-left: 12vw`, max-width `820px`.

### Mobile override
At `max-width: 600px`, scale body text down to `~1.05rem`, hero title to `clamp(3rem, 14vw, 6rem)`, context margin to `1.5rem`, lineage films to single column.
