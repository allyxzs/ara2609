# Contributing to ARA 2609 — Landscape Guide · Volcanoes

Thanks for helping improve this local-first, trilingual (EN/PT/ES) volcanic landscape guide agent.

## Principles
- **Local-first:** `index.html` works offline with no account, server, tracking, or external assets.
- **i18n parity:** all user-visible strings and landform names exist in English, Portuguese (pt-BR), and Spanish.
- **Safety before scenery:** tours and content respect observatory alert levels, exclusion zones, trail closures, and park rules; never encourage entering restricted areas.
- **Leave no trace:** protect fragile ash, pumice, and revegetating surfaces; credit local and Indigenous knowledge appropriately.
- **Specific content:** caldera viewpoints, lava-flow textures, lahar channels, ash-soil farming, and gas/ash adaptation stay concrete for the Landscape Guide role and Volcanoes theme.

## Before you commit
1. Open `index.html` and switch through EN / PT / ES.
2. Run:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command on push and pull requests.
3. Keep `docs/guide.md` and `examples/scenarios.md` in three-language parity.

## Commits and issues
Short imperative messages, focused commits, `CHANGELOG.md` for user-visible changes, and test results in pull requests. Issues include place, alert context, language, browser, and reproduction steps; flag safety-critical errors in the title.
