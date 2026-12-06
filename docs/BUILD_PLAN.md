# Build Plan — Regarged Tribute

## Source evidence
- Docs-only archive (325 KB): 7 docx meta-docs + credits.txt + Gameframe license + options.ini
- Confirmed facts: "Regarged" is a GameMaker Studio PC game by "Pinolino", a fan game tied to the webcomic **Chivalrous** (credits.txt header "CHIVALROUS CUSTOMERS", ~40 supporter names); Windows x64, FMOD audio, Gameframe middleware, NekoPresence rich presence; Intro.mp4 referenced but NOT included
- Gameplay, characters, levels, controls: all marked Unknown by the docs → invented lane

## Tribute design
- Errand-runner comedy: play a knight-for-hire completing 4 sequential fetch quests across 5 kingdom locations (tavern, market, forge, forest, castle)
- Chivalry meter: polite/rude dialogue choices shift the score; turn-ins grant +1
- Two endings: chivalry >= 2 → "Knight of the Errands" hero; below → "Disgraced Errand Runner"
- Flavor NPCs (taverner, guard, hermit) with rotating rumors
- Pure-JS state machine sim + canvas map renderer + Node smoke test (38 checks)

## Fidelity choices
- Setting/tone inspired by Chivalrous webcomic (medieval, comedic, customer-service gags); no original-IP characters or art
- All names, quests, dialogue original
