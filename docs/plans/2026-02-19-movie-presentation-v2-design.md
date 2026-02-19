# Movie Presentation Generator v2 — Design Document

**Date:** 2026-02-19
**Status:** Approved

## Overview

Redesign the movie-presentation skill to produce richer, more distinctive presentations. Key changes: revised slide structure with historical context and viewing guide, movie-specific visual theming, external images, richer animations, Russian-language content, and quality standards drawn from the copywriting and frontend-design skills.

## Slide Structure (8 slides)

### 1. HERO
- Movie title in English (very large, distinctive display font)
- Year, director name
- Poster image with gradient overlay blending into background
- One evocative tagline in Russian
- Orchestrated entrance: poster fades in with Ken Burns zoom, title reveals via clip-path, meta and tagline stagger in after

### 2. Контекст (The World)
- One sentence maximum of premise setup — just enough to orient, no plot
- Then: historical and cinematic context. What was happening in the film world when this was made? What movement did it belong to? Why did this film need to exist at this moment?
- Left-aligned layout with generous left margin

### 3. Создатели (The People)
- Director with one-line style description
- 3-4 key cast with character first names only, no plot context
- Writer and cinematographer if notable
- Asymmetric layout with red dividers between director/cast/crew sections

### 4. Мастерство (The Craft)
- What makes this film technically remarkable
- Specific techniques: cinematography style, color palette, editing approach, score/soundtrack
- Key terms highlighted in accent color
- Show, don't tell — describe a specific shot or cut, not abstract praise

### 5. На что обратить внимание (What to Watch For)
- 4-5 spoiler-free things to notice while watching
- Visual motifs, recurring sounds, framing patterns, color cues, editing rhythms
- Presented as a clean numbered list
- Each item is 1-2 sentences: name the thing, say why it matters, don't reveal what it leads to

### 6. Кинородословная (The Lineage)
- Two sections:
  - **Вдохновлено** — 2-3 films that influenced this one, with small poster thumbnails and 1-sentence Russian description
  - **Вдохновило** — 2-3 films this one went on to inspire, same format
- Film titles in English, descriptions in Russian
- Horizontal layout with poster thumbnails (~120px)

### 7. Почему это важно (Why It Matters)
- Merges themes + legacy + critical reception into one cohesive slide
- Deeper themes the film explores (ideas, not plot)
- One notable critic quote in gold
- Rotten Tomatoes score or critical consensus
- Key awards/nominations
- Its place in cinema history

### 8. Смотреть (Go Watch It)
- Short punchy Russian closer (2-3 sentences)
- One rhetorical question or provocative thought in gold italic
- "Generated with Claude" footer in muted gray

## Theme System

### 6 Mood Templates

| Theme | Background | Primary Text | Accent 1 | Accent 2 | Texture | Best For |
|-------|-----------|-------------|----------|----------|---------|----------|
| **Noir** | `#0a0a0a` | `#f0e6d3` | `#c9a84c` | `#6b1c1c` | Film grain | Thrillers, classic noir, dark dramas |
| **Fever** | `#1a0a0a` | `#f5e6dc` | `#e63946` | `#ff9f1c` | Heat distortion | Horror, psychological, intense |
| **Cold** | `#0b1118` | `#d4dce6` | `#88c0d0` | `#5e81ac` | Subtle frost/static | Sci-fi, cerebral, Scandinavian |
| **Verdant** | `#0a0f0a` | `#e8e4d9` | `#a7c957` | `#dda15e` | Organic noise | Nature films, adventure, coming-of-age |
| **Pastel** | `#f5f0eb` | `#2b2b2b` | `#e07a5f` | `#81b29a` | Soft paper | Light drama, romance, comedy, indie |
| **Gilded** | `#0f0c08` | `#f0e6d3` | `#d4af37` | `#8b4513` | Velvet grain | Period pieces, epics, prestige |

### Theme Selection Rules
- Claude picks the closest template based on the film's genre, era, and visual identity
- May adjust 1-2 colors to match the film's iconic palette (e.g. the red of Don't Look Now)
- Applies a CSS gradient on the hero slide that evokes the film's mood

### Typography Per Theme
- **Noir/Gilded**: Serif display (Playfair Display, DM Serif Display) + clean sans body
- **Fever**: Bold condensed display (Bebas Neue, Oswald) + light sans body
- **Cold**: Geometric/mono display (Space Mono, JetBrains Mono) + sans body
- **Verdant**: Rounded/humanist display + soft sans body
- **Pastel**: Handwritten or slab serif display + readable sans body

Never default to Inter/Roboto/Arial. Every film gets a typography pairing that matches its era and mood.

## Images

### Placement
| Slide | Image | Treatment |
|-------|-------|-----------|
| HERO | Movie poster | Large, gradient overlay fading into background. Blend mode (multiply or luminosity). Ken Burns zoom. |
| THE CRAFT or WHAT TO WATCH FOR | 1-2 film stills | Smaller inline accents. Border-radius, shadow, or background with heavy dark overlay. |
| THE LINEAGE | Poster thumbnails | ~120px, horizontal row next to each film title. |

### Sourcing
- Primary: TMDB image URLs (`image.tmdb.org/t/p/w500/...` for posters, `image.tmdb.org/t/p/w780/...` for stills)
- Fallback: Wikipedia Commons
- Skill includes example URL patterns

### Technical
- All `<img>` tags get `loading="lazy"`, meaningful Russian `alt` text, `onerror` handler that hides gracefully
- CSS filter per theme (slight desaturation + warm/cool tint)
- No raw rectangles — rounded corners, vignette, or gradient fade on at least one edge

## Animations

### Tier 1: Slide Entrances (every slide)
- Staggered reveal: heading first, body elements 100-150ms apart via `animation-delay`
- Direction varies: hero scales from 0.95, text slides alternate `translateY(20px)` and `translateX(-15px)`
- Driven by `IntersectionObserver` adding `.visible` class

### Tier 2: Hero Orchestration
- Poster fades in with slow Ken Burns zoom (CSS `@keyframes`, ~15s infinite, 5% scale)
- Title reveals via `clip-path: inset()` animation
- Year/director delayed fade after title
- Tagline last, gentle fade, 600ms after everything

### Tier 3: Interactive
- Indicator dots: smooth scale + color on active
- Film titles in Lineage: gold underline slides in on hover
- Images: subtle parallax via scroll listener (desktop only)
- Content exit: subtle fade-out when scrolling away

### Performance
- All animations use `transform` and `opacity` only
- `prefers-reduced-motion: reduce` disables all motion
- No parallax on mobile (`matchMedia` check)
- Max ~5 `@keyframes` definitions

## Copywriting Principles (embedded in skill)

Applied to all slide content:

- **Specificity over vagueness** — Describe a specific shot, not "great cinematography"
- **One idea per slide** — Each slide advances one argument
- **Active voice, confident tone** — No hedging words
- **Rhetorical questions** — One per presentation, in slide 7 or 8
- **Show over tell** — Concrete examples over abstract praise
- **No exclamation points**

## Frontend Design Principles (embedded in skill)

Applied to all HTML/CSS output:

- **Bold aesthetic commitment** per chosen theme — don't dilute with safe choices
- **Distinctive typography** — Fonts match the film's era and mood
- **Varied spatial composition** — Not every slide is centered text. Mix alignment, use asymmetry.
- **Atmosphere over decoration** — Every visual element belongs to this film's world
- **One memorable moment** — The hero slide should be screenshot-worthy

## Russian Language Rules

### Always English
- Movie titles
- People's names
- Film terminology standard in Russian discourse (jump cut, mise-en-scene, tracking shot, score)
- Genre labels as shorthand (noir, thriller, body horror)
- Award names (Academy Award, Palme d'Or, BAFTA)

### Always Russian
- All body text, descriptions, analysis
- Slide labels/headings
- Tagline, closing pitch
- Film descriptions in the Lineage slide

### Tone
- Conversational but literate — like talking with a smart friend after a screening
- `ты` form, not `вы`
- No formal/academic Russian
- No overly casual slang

### HTML
- `lang="ru"` on root element
- `lang="en"` spans around English film titles for proper rendering/accessibility

## File Output

- Single self-contained HTML file at project root: `<movie-slug>.html`
- Inline CSS, inline JS
- Google Fonts loaded via `<link>` tag (2 fonts per theme)
- All images via external URLs
