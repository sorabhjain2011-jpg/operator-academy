# Operator Academy — engine

A self-hosted, gamified mastery-training app, styled after a certain System interface: daily quests, XP, ranks E→S, a status window, and a five-stage mastery loop per skill (*concept → under the hood → worked example → field test → a check you must pass to bank the XP*).

**This public repo contains only the generic engine.** All personal curriculum content and progress live in a separate **private** data repo, fetched at runtime via the GitHub API with a fine-grained token that never leaves your device.

## Architecture

```
public repo (this one)         private repo (operator-academy-data)
  index.html  ← engine           curriculum.json ← your missions + profile
  sw.js, manifest, icons         progress.json   ← your cross-device save file
  └── GitHub Pages (PWA)         └── read/written via API + fine-grained PAT
```

- **Install like an app:** open the GitHub Pages URL on your phone → browser menu → *Add to Home screen*. It runs standalone and works offline after first load (service-worker cached shell, cached curriculum).
- **Sync:** tap **Sync** in the app, enter your private repo and a fine-grained token (Contents read/write on that one repo only). Progress merges across devices — the mastered-skills sets union, the freshest day wins the streak.
- **Local/desktop mode:** the same `index.html` also runs from disk (`file://`); it falls back to a local `curriculum.js` (gitignored here) or the last-synced cached copy.

## Data format

`curriculum.json` = `{ "missions": [...], "profile": {...} }`. Each mission:

```js
{
  "id": "track-n", "track": "Foundations|Operator Techniques|Mind & Method",
  "level": 1, "xp": 40, "title": "...", "tldr": "...",
  "concept": "...", "mechanics": "...", "example": "...", "fieldTest": "...",
  "glossary": [{ "term": "...", "def": "..." }],
  "check": { "q": "...", "options": ["a","b","c","d"], "answerIndex": 1, "why": "..." }
}
```

Add a mission to the array in the private repo, and every linked device picks it up on next sync.
