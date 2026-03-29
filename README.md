# PokeChill

A browser-based Pokémon-inspired idle game. Build a team, explore zones, and battle trainers — all client-side, no install required.

**Play:** https://play-pokechill.github.io

## Getting Started

Open `index.html` in your browser, or serve locally:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Stack

- Vanilla HTML / CSS / JavaScript
- Save data stored in `localStorage`
- No build step, no dependencies

## Project Structure

```
├── index.html
├── styles.css
├── scripts/
│   ├── explore.js          # Core game loop
│   ├── pkmnDictionary.js   # Pokémon data
│   ├── moveDictionary.js   # Move data
│   ├── areasDictionary.js  # Zone data
│   ├── itemDictionary.js   # Item data
│   ├── save.js             # Save / load
│   ├── shop.js             # Shop system
│   ├── teams.js            # Team management
│   └── PR/                 # Features in progress
└── img/                    # Sprites and backgrounds
```

## Creator

## Contributor
