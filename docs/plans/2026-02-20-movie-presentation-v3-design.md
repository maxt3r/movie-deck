# Movie Presentation Skill v3 Design

## Goal

Watch movies with purpose, enjoy them more, and educate ourselves about cinema. The skill generates HTML presentations that serve as both pre-watch briefing and post-watch discussion guide.

## What Changes from v2

### 1. Two-Act Structure with Spoiler Divider

The presentation splits into two acts separated by a visual gate.

**Act I — До просмотра (Before Watching):** ~8 slides, strictly spoiler-free.

| Slide | Name | Purpose |
|-------|------|---------|
| 1 | Герой (Hero) | Title, poster, tagline, mood-setting animation |
| 2 | Мир фильма (The World) | Not just premise — the era, the mood, the world you're entering |
| 3 | Создатели (The People) | Director, cast, crew — what makes each person's contribution distinctive on *this* film |
| 4 | Мастерство (The Craft) | Technical analysis with inline technique definitions |
| 5 | На что обратить внимание (What to Watch For) | Scene-anchored, specific, actionable viewing cues |
| 6 | Кинородословная (The Lineage) | Films it was inspired by + films it inspired |
| 7 | Почему это важно (Why It Matters) | Themes, legacy, critical reception |
| 8 | Смотреть (Go Watch It) | Punchy closer — "press play" |

**Divider — После фильма:**
Full-bleed slide with "После фильма" and subtitle "Дальше — спойлеры. Возвращайтесь после просмотра." Inverted color scheme from the theme. No navigation dot.

**Act II — После просмотра (After Watching):** 3-5 slides, spoilers allowed.

| Slide | Name | Content |
|-------|------|---------|
| 9 | Разбор (The Breakdown) | What specific scenes meant, hidden symbolism, the ending unpacked |
| 10 | Обсуждение (Discuss) | 4-6 discussion prompts for the group |
| 11 | Что смотреть дальше (Watch Next) | 3-4 curated picks with poster thumbnails and one-sentence pitches |

Slide count is flexible per film. Some warrant a 2-slide breakdown; others need only one Watch Next slide.

### 2. Language Overhaul

**Everything Russian by default:**
- Movie title: Russian official title + original in parentheses on hero. "Славные парни (Goodfellas)"
- People: Cyrillic transliteration, English in parentheses on first mention only. "Мартин Скорсезе (Martin Scorsese)" → then "Скорсезе"
- Character names: Russian transliteration. "Генри Хилл" not "Henry Hill"

**English in parentheses only for:**
- Cinema vocabulary on first use: "глубина резкости (depth of field)"
- Original film titles in Lineage/Watch Next: "Таксист (Taxi Driver, 1976)"
- Awards: "Золотая пальмовая ветвь (Palme d'Or)"

**Never English:** slide titles, body prose, descriptions, adjectives.

### 3. Inline Technique Definitions

When a cinematic technique is mentioned, include a brief conversational definition:

> "Рефн использует диегетический звук (diegetic sound — звук, который слышат сами персонажи) почти без музыки в первые десять минут..."

Rules:
- Max 3-4 definitions per presentation
- Only define terms useful for watching *this specific film*
- Definition is one clause, not a paragraph

### 4. Specific Viewing Cues

Instead of general observations, give scene-anchored cues:

> "1. В первой сцене за рулём — обратите внимание на руки. Рефн снимает руки крупным планом (close-up) чаще, чем лица"

Rules:
- Anchor to a recognizable moment ("first scene," "when X appears," "the restaurant scene")
- Say *what* to look for and *where*, not *why*
- 4-6 cues, numbered, each one sentence

### 5. Narrative Arc Across Pre-Watch Slides

Slides build like a story, not isolated info cards:
- World → "Here's the world you're entering"
- People → "Here's who built it"
- Craft → "Here's what makes it special"
- Watch For → "Here's your mission"
- Lineage → "Here's where it fits"
- Why → "Here's why it matters"
- Go → "Press play"

Each slide's opening line subtly connects to the previous, creating momentum.

### 6. Visual Changes

- **Divider slide:** Inverted color scheme, large centered text, subtle animated line
- **Post-watch slides:** Slightly shifted accent color to signal "post-watch zone"
- **Film stills:** Strongly encouraged (not optional). Use TMDB backdrop images. Fallback: tinted gradient
- **Navigation dots:** Visually distinguish pre/post dots (gap or opacity change at divider)

## What Does NOT Change

- Single self-contained HTML file
- Scroll-snap + keyboard navigation
- 6 theme system (Noir, Fever, Cold, Verdant, Pastel, Gilded)
- TMDB image verification flow
- TV-optimized sizing (primary viewing: living room TV)
- Ken Burns + entrance animations
- IntersectionObserver visibility pattern
- Copywriting principles (specificity, active voice, no exclamation marks, one rhetorical question)
- Google Fonts pairings per theme
- `prefers-reduced-motion` support
- `onerror` graceful image fallback
