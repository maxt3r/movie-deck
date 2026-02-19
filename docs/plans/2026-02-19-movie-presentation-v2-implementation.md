# Movie Presentation v2 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Rewrite the movie-presentation skill to produce 8-slide Russian-language presentations with movie-specific theming, external images, richer animations, and embedded copywriting/frontend-design quality standards.

**Architecture:** Single skill file rewrite (`.claude/commands/a/movie-presentation.md`). No external dependencies, no build step. The skill prompt is the entire deliverable — it instructs Claude to generate a self-contained HTML file per movie.

**Tech Stack:** Markdown (skill prompt), HTML/CSS/JS (generated output), Google Fonts CDN, TMDB image URLs.

**Design doc:** `docs/plans/2026-02-19-movie-presentation-v2-design.md`

---

### Task 1: Rewrite the Skill File

**Files:**
- Modify: `.claude/commands/a/movie-presentation.md` (full rewrite)

**Step 1: Read the current skill file and the design doc for reference**

Read:
- `.claude/commands/a/movie-presentation.md`
- `docs/plans/2026-02-19-movie-presentation-v2-design.md`

**Step 2: Write the new skill file**

Rewrite `.claude/commands/a/movie-presentation.md` with these sections in order:

1. **Header** — Title, one-line description, `$ARGUMENTS` input handling (same as current)

2. **Task** — Updated: 8 slides, Russian language, movie-specific theming. Reference the no-spoilers rule here.

3. **Slide Structure** — All 8 slides as defined in design doc:
   - HERO (poster image, English title, Russian tagline)
   - Контекст (1 sentence premise + historical/cinematic context)
   - Создатели (director, cast, crew)
   - Мастерство (technical craft, specific examples)
   - На что обратить внимание (4-5 spoiler-free viewing cues)
   - Кинородословная (inspired by + inspired, with poster thumbnails)
   - Почему это важно (themes + legacy + reception merged)
   - Смотреть (Russian closer, rhetorical question)

4. **Theme System** — The 6 mood templates table (Noir, Fever, Cold, Verdant, Pastel, Gilded) with exact hex values, texture descriptions, and "best for" guidance. Typography pairing rules per theme. Instructions for Claude to pick, optionally adjust 1-2 colors, and apply a hero gradient.

5. **Images** — Placement table (which slides get which images), TMDB URL pattern examples, technical requirements (`loading="lazy"`, `alt` in Russian, `onerror` fallback), CSS treatment (filters, blend modes, no raw rectangles).

6. **Animation System** — Three tiers:
   - Tier 1: Staggered slide entrances via IntersectionObserver
   - Tier 2: Orchestrated hero (Ken Burns poster, clip-path title, delayed meta/tagline)
   - Tier 3: Interactive (hover states, parallax on desktop)
   - Performance guardrails (`transform`/`opacity` only, `prefers-reduced-motion`, no mobile parallax)

7. **Copywriting Principles** — Short embedded section: specificity over vagueness, one idea per slide, active voice, rhetorical questions, show over tell, no exclamation points.

8. **Frontend Design Principles** — Short embedded section: bold aesthetic commitment, distinctive typography, varied spatial composition, atmosphere over decoration, one memorable moment.

9. **Russian Language Rules** — What stays English (titles, names, terminology, awards), what's always Russian (body text, headings, tagline, descriptions), tone guidance (conversational-literate, `ты` form), HTML `lang` attribute rules.

10. **Important Rules** — Updated from current: no spoilers, self-contained HTML, no placeholder text, film-lover voice, save file and report filename. Add: `lang="ru"` requirement, theme must match film, images must have fallbacks.

**Step 3: Commit**

```bash
git add .claude/commands/a/movie-presentation.md
git commit -m "feat: rewrite movie-presentation skill to v2

8-slide Russian-language structure, 6-theme mood system, external
images via TMDB, richer animations, copywriting and frontend-design
quality standards embedded."
```

---

### Task 2: Test — Generate a Presentation

**Files:**
- Will create: `drive-2011.html` (or similar, at project root)

**Step 1: Run the skill on a test movie**

Invoke: `/a:movie-presentation Drive`

Choose a film that exercises the theme system well — Drive (2011) is good because it has a strong visual identity (neon pink, noir mood), clear lineage (inspired by + inspired many), and is well-known enough for accurate content.

**Step 2: Verify the output**

Open the generated HTML file in a browser. Check:

- [ ] 8 slides present, all in Russian (except English titles/names/terms)
- [ ] Theme is appropriate for the film (Fever or Noir for Drive, not Pastel)
- [ ] Typography is distinctive, not Inter/Roboto
- [ ] Poster image loads on hero slide with gradient overlay
- [ ] At least one still image on a mid-presentation slide
- [ ] Lineage slide has poster thumbnails and both "inspired by" and "inspired" sections
- [ ] "What to Watch For" slide has 4-5 concrete, spoiler-free items
- [ ] Hero animation plays (Ken Burns zoom, title reveal)
- [ ] Staggered content reveals on other slides
- [ ] Scroll snap works, keyboard nav works
- [ ] Slide indicators update correctly
- [ ] `prefers-reduced-motion` disables animations (test in browser dev tools)
- [ ] Broken image fallback works (change a URL and reload)
- [ ] `lang="ru"` on root, `lang="en"` spans on English titles
- [ ] No spoilers anywhere
- [ ] Copywriting quality: specific, active, no hedging, no exclamation points
- [ ] Footer "Generated with Claude" on last slide only

**Step 3: Fix any issues found**

If the generated output doesn't meet the checklist, revise the skill prompt and regenerate. Iterate until the output passes.

**Step 4: Commit the test output**

```bash
git add drive-2011.html
git commit -m "test: add Drive (2011) as reference presentation output"
```

---

### Task 3: Clean Up

**Step 1: Remove the old test output if desired**

The `dont-look-now.html` was generated by v1. Either delete it or regenerate with v2 for comparison.

**Step 2: Final commit**

```bash
git add -A
git commit -m "chore: clean up v1 test output"
```
