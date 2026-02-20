# Movie Presentation v3 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Upgrade the movie-presentation skill prompt to generate two-act presentations (pre-watch + post-watch), fully Russian language with educational parentheticals, inline technique definitions, and scene-anchored viewing cues.

**Architecture:** This is a prompt-level rewrite of a single file (`.claude/commands/a/movie-presentation.md`). No application code, no build step. The "test" is generating a presentation and visually verifying output quality. Changes are organized as section-by-section edits to the existing 322-line skill file.

**Tech Stack:** Markdown (skill prompt), HTML/CSS/JS (generated output)

---

### Task 1: Rewrite the Language Rules section

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md:210-232`

**Step 1: Replace the Russian Language Rules section**

Replace lines 210-232 (the entire `## Russian Language Rules` section) with:

```markdown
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

Conversational-literate Russian. Use ты form, not вы. No formal or academic Russian. No slang or internet language. Write like a smart friend who loves cinema telling you about a film over drinks.

### HTML Language Attributes

- Set `lang="ru"` on the `<html>` root element
- Do NOT wrap names or titles in `<span lang="en">` — everything stays visually uniform
```

**Step 2: Update the header description to match**

Replace line 3:
```
Generate a cinematic, spoiler-free presentation about a movie as a single self-contained HTML file with Russian text and mood-matched theming.
```
with:
```
Generate a cinematic movie presentation as a single self-contained HTML file with Russian text, mood-matched theming, and a post-watch discussion section.
```

**Step 3: Update line 15**

Replace:
```
The presentation has exactly **8 full-screen slides**, navigable by scrolling or arrow keys. All body text, descriptions, analysis, slide headings, and the closing are written in **Russian**. Movie titles and people's names stay in English.
```
with:
```
The presentation has **two acts**: a spoiler-free pre-watch section (~8 slides) and a post-watch discussion section (3-5 slides), separated by a visual divider. All text is written in **Russian**, including names and titles (transliterated to Cyrillic). English appears only in parentheses for cinema vocabulary definitions and original film titles. Navigable by scrolling or arrow keys.
```

**Step 4: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): rewrite language rules to fully Russian with educational parentheticals"
```

---

### Task 2: Rewrite the Slide Structure section

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md:23-75`

**Step 1: Replace the Slide Structure section**

Replace lines 23-75 (from `## Slide Structure` through end of Slide 8) with the new two-act structure:

```markdown
## Slide Structure

### ACT I — До просмотра (Before Watching)

These slides are **strictly spoiler-free**. The ABSOLUTELY NO SPOILERS rule applies to every word.

#### Slide 1 — Герой (Hero)

Russian official title — very large, distinctive display font. Original English title in parentheses below, smaller. Year and director (in Cyrillic) below. A movie poster image with gradient overlay blending into the background. One evocative Russian tagline (captures mood, not plot).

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

Director with a one-line description of their style/signature — what makes their work distinctive *on this specific film*, not their career summary. 3-4 key cast members with character first names (in Cyrillic) — no plot context. Writer and cinematographer if notable.

All names in Cyrillic with (English) on first mention: "Роджер Дикинс (Roger Deakins) — оператор, чей свет в этом фильме работает как отдельный персонаж."

Layout: asymmetric, not a centered list. Accent dividers between sections. Names in accent1 color.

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
> "1. В первой сцене за рулём — обратите внимание на руки. Рефн снимает руки крупным планом (close-up) чаще, чем лица"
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

**Вдохновлено** — 2-3 films that inspired this one. Each with: small poster thumbnail (~90px), Russian title with original in parentheses ("Таксист (Taxi Driver, 1976)"), and 1-sentence Russian description of the connection.

**Вдохновило** — 2-3 films this one inspired. Same format.

Poster thumbnails displayed in a horizontal row.

**Narrative link:** "Этот фильм не появился из ниоткуда..." — places the film in context.

#### Slide 7 — Почему это важно (Why It Matters)

Themes, legacy, and critical reception merged into one cohesive slide. What ideas does this film grapple with? One notable critic quote (attributed, styled distinctly). Critical consensus or RT score (in Russian: "рейтинг критиков: 96%"). Key awards. Its place in cinema history — as a narrative of significance, not a list of facts.

**Narrative link:** Connects the lineage to legacy — "Фильм, который изменил..."

#### Slide 8 — Смотреть (Go Watch It)

A punchy Russian closing — 2-3 sentences. Direct, confident, makes the viewer want to press play immediately. One rhetorical question or provocative thought in accent1 color, italic. Small "Generated with Claude" footer in muted gray.

**Narrative link:** This is the climax of the pre-watch arc. Everything has been building to "press play now."

---

### DIVIDER — После фильма

A full-bleed visual gate slide:
- Large centered text: "После фильма"
- Subtitle: "Дальше — спойлеры. Возвращайтесь после просмотра."
- **Inverted color scheme:** if the theme is dark background with light text, this slide flips to light background with dark text (or uses the theme's accent1 as background). If the theme is light (Pastel), go darker.
- No navigation indicator dot for this slide — it's a separator, not content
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
- One-sentence Russian pitch explaining *why* to watch this next — not just "similar genre" but the specific connection

These are more curated than the Lineage slide. Lineage shows historical influence; Watch Next says "if you loved *this specific aspect*, you'll love *this film*."
```

**Step 2: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): rewrite slide structure with two-act format and post-watch section"
```

---

### Task 3: Add Divider and Post-Watch visual styling

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md` — Images section (~117-148) and Animation section (~153-186)

**Step 1: Update the Images Placement table**

In the Images > Placement table (around line 117), add rows for the new slides:

Add after the LINEAGE row:
```markdown
| DIVIDER | None | Full-bleed background only — inverted theme colors, no images |
| BREAKDOWN | Film stills (optional) | If a specific scene is discussed in detail, a still can accompany it. Same treatment as CRAFT stills. |
| WATCH NEXT | Poster thumbnails | Same format as LINEAGE — ~90px posters next to each recommendation. |
```

**Step 2: Update the Image Sourcing note about alt text**

In the Image Requirements section, update the alt text example from:
```
alt="Постер фильма Stalker"
```
to:
```
alt="Постер фильма Сталкер"
```

**Step 3: Add navigation dot styling for two-act split**

In the Animation System > Tier 3 section, after the slide indicator dots bullet, add:

```markdown
- Navigation dots visually distinguish pre-watch from post-watch: a wider gap (~12px instead of ~6px) between the last pre-watch dot and first post-watch dot. The divider slide has no dot. Post-watch dots use `accent2` color instead of `accent1` to signal the shift.
```

**Step 4: Add divider slide animation**

In the Animation System > Tier 1 section, add:

```markdown
- **Divider slide exception:** The divider uses a different entrance — a horizontal line expands from center outward (`scaleX(0)` to `scaleX(1)`), then text fades in above it. No exit fade — it stays fully visible when in view.
```

**Step 5: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): add divider and post-watch visual styling rules"
```

---

### Task 4: Upgrade Copywriting Principles with narrative arc

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md` — Copywriting Principles section (~189-197)

**Step 1: Add narrative arc and technique definition principles**

After the existing copywriting bullet points, add:

```markdown
- **Narrative arc across slides** — the pre-watch slides are not isolated info cards. Each slide's opening line subtly connects to the previous one, building momentum toward "press play." Think of the pre-watch section as a story: enter the world → meet the creators → discover the craft → receive your mission → see the lineage → understand why it matters → go.
- **Inline education, not lectures** — when a cinema term appears, define it conversationally in one clause. "диегетический звук (diegetic sound — звук, который слышат сами персонажи)" feels natural; a separate "Definition:" block feels like a textbook. Max 3-4 definitions per presentation.
- **Scene-anchored specificity** — viewing cues must name a recognizable moment ("the first scene," "when the camera enters the apartment"). Vague cues ("notice the cinematography") are useless.
```

**Step 2: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): add narrative arc and educational principles to copywriting section"
```

---

### Task 5: Update Visual Polish Pass and Important Rules

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md` — Visual Polish Pass (~236-267) and Important Rules (~270-282)

**Step 1: Update the Anti-Slop Checklist**

Add to the checklist:

```markdown
- [ ] Pre-watch slides build narrative momentum — each opening line connects to the previous slide
- [ ] Post-watch slides feel like a distinct "second act" — shifted accent color, different energy
- [ ] The divider slide is visually striking and clearly says "stop here before watching"
- [ ] Inline technique definitions read naturally within sentences, not as interruptions
- [ ] Viewing cues name specific scenes or moments, not vague observations
- [ ] All names are in Cyrillic (no English names in the body text)
- [ ] English appears only in parentheses for technical terms and original titles
```

**Step 2: Update Important Rules**

Update rule 1 to account for the two-act structure:
```markdown
1. **NO SPOILERS IN ACT I.** The pre-watch section (slides 1-8) is strictly spoiler-free — never reveal plot twists, endings, character deaths, or any story beats beyond the most basic premise (one sentence). The post-watch section (after the divider) may contain full spoilers. This rule overrides everything.
```

Add a new rule:
```markdown
13. **The divider slide is mandatory.** Every presentation must have the "После фильма" divider between Act I and Act II. It must be visually distinct (inverted colors) and clearly communicate that spoilers follow.
14. **Post-watch slide count is flexible.** Generate 3-5 post-watch slides depending on the film's complexity. A simple genre film might need 3; a layered art film might need 5. Use judgment.
```

**Step 3: Update TV-Optimized Layout table**

Add sizing for new elements:

```markdown
| Divider title | `clamp(4rem, 10vw, 10rem)` |
| Divider subtitle | `1.4rem` |
| Breakdown body | `1.5rem`, line-height `1.8` |
| Discussion prompts | `1.4rem` |
| Watch Next posters | `90px` width |
| Watch Next titles | `1.15rem` |
| Watch Next descriptions | `1.1rem` |
```

**Step 4: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): update polish checklist, rules, and TV sizing for two-act structure"
```

---

### Task 6: Film stills from optional to encouraged

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md` — Images > Placement table

**Step 1: Update the CRAFT/WATCH FOR image row**

Change:
```
| CRAFT or WATCH FOR | 1-2 film stills (optional) | Smaller inline accents (200-300px)...
```
to:
```
| WORLD or CRAFT | 1-2 film stills (strongly encouraged) | Use TMDB backdrop images (`/t/p/w780/`). Smaller inline (200-300px wide), `border-radius`, `box-shadow`, slight rotation. Dark overlay or desaturation via CSS `filter`. If no verified still is available, use a tinted gradient block in the theme's accent colors as a visual anchor instead of leaving the slide text-only. |
```

**Step 2: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "skill(v3): upgrade film stills from optional to strongly encouraged"
```

---

### Task 7: Generate test presentation and verify

**Files:**
- Create: `goodfellas.html` (overwrite existing v2 output)

**Step 1: Generate a test presentation**

Run the updated skill: `/a:movie-presentation Goodfellas`

**Step 2: Verify the output**

Open `goodfellas.html` in a browser and check:

1. **Language:** All text in Russian, including "Мартин Скорсезе (Martin Scorsese)" format for names. No bare English names or titles in body text.
2. **Two-act structure:** 8 pre-watch slides + divider + 3-5 post-watch slides
3. **Divider slide:** Visually inverted, says "После фильма", clearly signals spoiler boundary
4. **Technique definitions:** 3-4 inline definitions in the Craft slide, reading naturally within sentences
5. **Viewing cues:** Scene-anchored, specific ("in the first scene," "when the camera enters Copacabana")
6. **Narrative arc:** Each slide's opening connects to the previous
7. **Post-watch Breakdown:** Spoiler-rich analysis of specific scenes
8. **Post-watch Discussion:** 4-6 discussion prompts using вы form
9. **Post-watch Watch Next:** 3-4 recommendations with poster thumbnails
10. **Navigation dots:** Gap between pre-watch and post-watch dots, no dot for divider
11. **Film stills:** At least one TMDB backdrop image on World or Craft slide

**Step 3: If verification passes, commit the reference output**

```bash
git add goodfellas.html
git commit -m "test: add Goodfellas as v3 reference presentation output"
```

**Step 4: If verification fails, iterate**

Fix any issues in the skill prompt, re-generate, and re-verify. Common failure modes:
- English names appearing without Cyrillic transliteration → tighten language rules
- Divider slide missing or not visually distinct → make instructions more explicit
- Viewing cues too vague → add more examples of good vs. bad
- Post-watch slides too thin → add minimum content requirements
