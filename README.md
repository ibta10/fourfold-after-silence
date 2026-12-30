# AFTER THE SILENCE

A top-down stealth survival game. You are Wren, travelling with Mira, a nine-year-old girl who believes her mother is still calling from the Relay on the hill.

The Hollowed cannot see. They only listen. Every step, shout, bottle and cry can bring them to you.

Entry for the FOURFOLD game competition, deadline 31 January 2027.

## Play

https://after-the-silence-3tm36e-preview.freebuff.site/

Runs in any modern browser, on a phone or a desktop. No download and no install.

## Source download

https://after-the-silence-3tm36e-preview.freebuff.site/source.zip

32 files: `index.html`, `styles.css`, `src/` (13 modules), `test/game.test.mjs`, `docs/` and the root design documents. About 140 KB zipped.

## Controls

Keyboard: WASD or arrows move, Shift sprints, C sneaks, E interacts, F throws a bottle, Q tells Mira to stay or follow, X toggles Dax, R starts the Dax lure, I opens the pack, P pauses, M mutes.

Touch: left stick moves (push far to run), and the SNEAK, STAY, ACT, THROW, HOLD and LURE buttons. THROW then tap a spot to aim.

## What is in the game

- Ten chapters, each with its own light, weather and mood: The Pharmacy, The Underpass, Hearthlight, The Siege, The Green Mile, The Foundry, The Black Site, The Archive, Quarantine Row, The Relay.
- Sound-based stealth: floor material changes how far you are heard, a noise ring shows your reach, and Hollowed patrol, sleep and hunt.
- Two companions: Mira (quiet, frightened, slow) and Dax (loud, brave, fast).
- Care and survival: health, hunger, thirst, Mira fed, trust, Dax respect.
- Crafting, bartering and a settlement hub at Hearthlight.
- Faction choice that changes later chapters.
- Four endings.
- Three difficulty levels, three save slots, chapter select.
- Low, Medium and High graphics presets. Touch controls for phones.
- All art drawn with Canvas 2D and all sound synthesised. No third-party assets.

## Technical

Plain JavaScript modules and Canvas 2D, Web Audio for sound. No build step, no framework, no dependencies. Static files served as they are.

```bash
npm start   # local server on port 3000
npm test    # 87 tests
```

Bot mode: append `?bot=1&difficulty=standard` to the play link to let the game play itself. Add `&chapter=N` to start at one chapter and `&pauseComplete=1` to stop at each chapter clear card.

## Documents

- `GAME_DESIGN_DOCUMENT.md`, `TECHNICAL_ARCHITECTURE.md`
- `DAILY_PROGRESS.md`, `CHANGELOG.md`, `RESUME_HERE.md`, `ROADMAP.md`
- `BUGS_AND_TESTS.md`, `PERFORMANCE_REPORT.md`, `ASSET_LICENSES.md`
- `docs/PLAYTEST.md`, `docs/SELF_SCORE.md`, `docs/PRESS_SHEET.md`, `docs/ITCH_PAGE.md`, `docs/DEVLOG.md`

These ship in the source download above while the tree here is being filled in.

## License

MIT. All art, audio and code are original. See `ASSET_LICENSES.md`.
