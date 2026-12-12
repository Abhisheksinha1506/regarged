# Regarged Tribute

![Concept art: A hapless errand knight juggles parcels between a tavern, a forge and the castle gate.](docs/concept-art.svg)

A comedic medieval errand-runner game for the browser, built as a tribute to **"Regarged"** — a small GameMaker fan game tied to the webcomic *Chivalrous*. This project takes the little that survives of the original (its name, its fandom, its supporter-roll credits) and invents a complete, playable game in its spirit.

> **Unofficial fan tribute.** Not affiliated with or endorsed by the creators of Regarged, the Chivalrous webcomic, or any rights holder. All code, writing, and art are original. See [Credits & Disclaimer](#credits--disclaimer).

## Overview

"Regarged" appears to have been a modest GameMaker Studio project by an author going by "Pinolino," released with a credits file headlined **"CHIVALROUS CUSTOMERS"** — roughly forty named supporters of the webcomic *Chivalrous*. The supplied archive contains only documentation and metadata: the compiled game (`Regarged.exe`, `data.win`), audio banks, and intro video are described but not included. With gameplay specifics unknown, this tribute fills the gap with an invented interpretation faithful to the confirmed premise: a small game made by and for fans of a comedy-medieval webcomic.

The result is an errand-runner: you are a knight-for-hire in a kingdom of very particular customers. Four quests, five locations, one very noticeable attitude meter.

## Features

- **Four sequential errand quests** — a fetch-and-deliver loop that sends you between the Gilded Boar tavern, Market Square, Anvil & Sons Forge, the Whisperwood Edge, and the Castle Gate.
- **A Chivalry score** — every dialogue choice matters. Polite greetings and courteous acceptance earn +1; curtnods, blunt demands, and rude declines cost −1. Each completed errand adds a reward point.
- **Two endings** — finish all errands with Chivalry ≥ 2 to become the *Knight of the Errands*, or barrel through with bad manners and earn the considerably less flattering *Disgraced Errand Runner* title.
- **Flavor NPCs and rumors** — the Taverner, Castle Guard, and Hermit Odo each offer rotating kingdom gossip.
- **Zero dependencies** — plain HTML5 canvas and vanilla JavaScript. No build step, no assets, no frameworks.

## Getting Started

No installation is required.

```bash
# Option 1 — open directly
open game/index.html          # macOS
xdg-open game/index.html      # Linux

# Option 2 — serve locally
cd game
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any modern browser works.

## How to Play / Controls

- **Travel**: click a location node on the map (tavern, market, forge, forest, castle).
- **Talk**: click an NPC in the right-hand panel, or press `1`–`9` matching their number.
- **Dialog**: numbered options at the bottom — pick with mouse or number keys; `Esc` or the Leave option closes.
- **Search**: when a quest says to fetch something, travel to the named location and press `E` (or click the green strip) to pick the item up.
- **Turn in**: return to the quest giver and talk to them — the item is handed over automatically.
- **Restart**: after the ending, press `R` for a fresh run.

Quest givers show a `*` next to their name. The tracker at bottom-left shows your current quest, Chivalry score, and satchel contents.

## Game Content

| Location | Who you'll meet | What happens there |
|---|---|---|
| Market Square | Widow Marta, merchants | Quest 1 giver; horseshoe pickup |
| Gilded Boar (tavern) | The Taverner, cooks | Bread pickup; sealed-letter pickup |
| Anvil & Sons Forge | Borin the Smith | Quest 2 giver |
| Whisperwood Edge | Sister Anselm, Hermit Odo | Quest 3 giver; rumors |
| Castle Gate | King Theophilus, guards | Quest 4 giver; herb pickup |

The writing leans into the webcomic's tone — earnest NPCs, absurd errands (a king who needs a letter delivered *to himself*), and a kingdom that notices your manners.

## Project Structure

```
game/
  index.html        entry point
  js/data.js        locations, NPCs, quests, items, dialogue data
  js/sim.js         game state machine: quests, chivalry, endings
  js/render.js      canvas renderer: map, panels, dialog
  js/game.js        input handling and scene flow
  tests/smoke.js    headless Node smoke test (38 checks)
wiki/               project wiki pages
docs/               build plan, known issues, playtest notes
```

## Roadmap / Known Issues

This is a tribute slice, not a recreation — the original game's content is unknown. Known limitations:

- **Invented gameplay** — the real Regarged's genre, controls, and objectives are undocumented; the errand-runner design is an educated guess.
- **Text-and-map presentation** — no sprites, animation, or sound.
- **No save/load** — each run is a single sitting.
- **Linear quest chain** — the four errands always play in the same order.

See `docs/KNOWN_ISSUES.md` for details and `docs/BUILD_PLAN.md` for the design rationale.

## Background

The archive's documentation was unusually candid: it confirmed the game's engine stack (GameMaker Studio with FMOD, Gameframe, and Discord-style rich presence via NekoPresence) and its fandom tie, then marked nearly everything else Unknown. Rather than ship a hollow "mystery game," this tribute commits to the most plausible reading — a comedic fan game — and builds something genuinely playable around it.

## Credits

- **Game code and writing**: created for this project (Game Factory pipeline).
- **"Regarged" name and Chivalrous fandom context**: referenced from the supplied archive's credits.txt.
- **Chivalrous webcomic**: created by its author(s); this project uses only the name for identification.

## Disclaimer

This is an **unofficial, non-commercial fan tribute** created for preservation and study. It is not affiliated with, endorsed by, or connected to the creators of Regarged, the Chivalrous webcomic, or any other rights holder. "Regarged" and "Chivalrous" are used here only to identify the subject of the tribute. All game code and text in this repository are original works.

## License

The game code and writing in this repository are released under the MIT License — see `LICENSE`. Names and references to the original game and webcomic remain the property of their respective rights holders.
