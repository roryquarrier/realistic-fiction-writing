# Site build

This folder is what GitHub Pages serves (Settings → Pages → `main` / `docs`).

- `index.html` — page shell (top bar, sidebar, article, quiz host)
- `styles.css` — warm paper-on-dark theme (dark default, light toggle)
- `app.js` — navigation, search, theme, quiz engine, progress store
- `timer.js` — the **25-minute pace timer** (five 5-minute steps; edit `STEPS` in `timer.js`)
- `assets/` — the 6 original illustrations (JPEG)
- `content.js` — **generated** by `build.py`
- `build.py` — reads `../course/*.md` and `../course/quizzes.json`

## Rebuild after editing

```bash
cd docs && python3 build.py
```

Requires the `markdown` Python package.

## Design note

The course is **quiz-only by design** — no writing tasks. The student learns the
concepts (show-don't-tell, senses, specifics, stretching, self-checking) through
reading and recognition quizzes; application happens in the next school draft.

## Progress store

`localStorage` key `rf-course.progress.v2` — validated and normalised on import,
so a wrong file can never wipe progress.

## Audit test

```bash
node tests/progress-audit.mjs                                    # live site
node tests/progress-audit.mjs http://127.0.0.1:8955/index.html   # local
```
