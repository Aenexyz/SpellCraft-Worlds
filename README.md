# Tiny Swords: SpellCraft

A browser RPG with card-based spellcraft combat, elemental mastery trees, gear sets, shops and quests.

## Play

Serve the folder with any static web server, for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk may block some assets in certain browsers.

## Layout

- `index.html`: the whole game (markup, styles and scripts)
- `assets/`: sprites, portraits, UI art and `sc_assets.js` (embedded image data)
