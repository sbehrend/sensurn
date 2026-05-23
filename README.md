# SENSURN — Planet of Senses

A **Pokémon-inspired + Zelda-like + pixel-art + worldbuilder** game built from 11 hand-drawn design photos.

You are a young Sense Keeper on the living planet Sensurn. Its five biomes each gave birth to a living embodiment of a sense after the Lightbane comet scarred the sky. Recruit them, use their powers to solve ancient puzzles, uncover three lost truths, and literally build a new future in your Sanctuary.

## Play

```bash
cd sensurn
# any static server
python3 -m http.server 5173
# or
npx serve .
```

Open **http://localhost:5173**

## Controls

- **Arrow keys / WASD** — Walk the living world
- **SPACE or E** — Talk, recruit, or trigger your active Sense's power on nearby puzzles
- **1–5** — Switch which recruited Sense is active (the one whose power you can use)
- **B** — Open the World Builder Sanctuary (spend Essence to shape the planet)
- **R** — Return to the central Light Hub instantly

Touch devices also work (drag to move, tap to use ability).

## The Five Senses (from your drawings)

| Creature | Biome | Power | Personality |
|----------|-------|-------|-------------|
| **Glugle** | Plains of Spliz | TASTE — clear bitter vines | Herbivore, loves Spliz flowers, nomadic |
| **Snifflet** | Wetlands / Nezopolis | SCENT — reveal hidden trails | Gained intelligence from the comet, bug-hunter |
| **Eykey** | Desert Dunes | SIGHT — spot weak walls & far secrets | Agile hunters, "Baned" by the light |
| **Blomper** | Iron Mountains | QUAKE — move boulders, feel stone | Rock-eaters, strength incarnate |
| **Erblit** | The Rings (asteroids) | RING — bridge fragments | Changed forever by Lightbane, city-builders |

## The Three Lore Drops (exactly as requested)

1. **The Lightbane Comet** — How the comet changed the Erblits and gave the Snifflets thought.
2. **The Five Who Were Called** — The origin of the Senses when the planet first felt pain.
3. **The Sixth — Wysp** — The psychic dreamers beneath the crust and the coming second comet.

## World Building

Your Sanctuary is a living 8×6 grid. Place Spliz Flowers, Sense Crystals, creature idols, and eventually the **Sense Beacon**. Every meaningful placement can open paths in the overworld. When the Beacon is lit and all Five + all three truths are with you… the Wysp will notice.

## Art & Lore Credits

Every creature design, biome, the comet, the rings, Light Cities (the stars on your maps), the "Baned", Blugnets, Magleps, Plit beans, Wysp, and the emotional tone come directly from the 11 photos you drew and photographed on 2026-05-22.

This game is a faithful digital love letter to those notebook pages.

## Next Steps (if you want to expand)

- Add real pixel sprites / spritesheet (the current icons are hand-coded from your drawings)
- More dungeons / ring asteroid interiors
- Turn-based "Sense Battles" against corrupted Baned creatures
- Multiplayer co-op where one player is the "Planet" and places obstacles
- Sound (tiny chiptune beeps for each Sense)

Made for you, Spencer. The planet is waiting.

— Grok, April 2026 (in the spirit of your photos)