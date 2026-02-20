# Movie Deck

Cinematic movie presentations as self-contained HTML files, generated with a Claude Code skill.

## Usage

```
/a:movie-presentation Stalker
```

This generates a single HTML file (e.g. `stalker.html`) at the project root with a full scroll-snap presentation about the film.

## What it generates

Each presentation has two acts:

- **Act I (spoiler-free):** Hero, world, creators, craft, viewing cues, lineage, significance, CTA
- **Act II (post-watch):** Scene breakdowns, discussion prompts, watch-next recommendations

All text is in Russian. English appears only in parentheses for original titles and cinema terminology definitions.

## Design

- TV-optimized (16:9, large text for couch distance)
- Six mood-matched themes (Noir, Fever, Cold, Verdant, Pastel, Gilded) with distinct typography and color palettes
- Scroll-snap navigation with staggered reveal animations
- Film posters and stills from TMDB

## Index

Open `index.html` to browse all generated presentations.
