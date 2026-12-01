# OCS Rules Assistant

A single-page, offline-capable rules assistant for The Gamers / MMP **Operational Combat Series** (series rules v4.3), in the same layout as the ASL and BCS assistants:
Rules in Play, Pre-Game, Turn Phases, Tables (calculators), Ask, Rules Library and Charts.

- Rules are layered by precedence: house rules & SSRs > scenario > errata > game rules > optional series rules & printed House Rules > series v4.3.
- 18 games: Baltic Gap, Beyond the Rhine, Burma II, Case Blue, Crimea, DAK-II, Enemy at the Gates, Guderian's Blitzkrieg II, Hube's Pocket, Hungarian Rhapsody, Korea, Luzon, Sicily II, Smolensk, The Blitzkrieg Legend, The Forgotten Battles, The Third Winter, Tunisia II.
- Every rule chunk is tagged with system, game, section, layer and source PDF page.
- Ask uses Claude: inside the Claude app it uses the app's sampling; on GitHub Pages it uses your own Anthropic API key stored only in your browser.

Text was extracted from the rulebook PDFs (four image-only PDFs were OCR'd). The PDFs are the authority.

Deploy: GitHub Pages from `main`, root. Bump `VERSION` in `sw.js` on each release.
