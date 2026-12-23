# Credits

TamaPoke is a **non-commercial, personal-use** project. It does not sell or
commercially redistribute any copyrighted material. Pokémon and all related
names, designs and characters are trademarks and © of **Nintendo / Game Freak /
The Pokémon Company**.

This project is not affiliated with or endorsed by any of those companies.

## Sprites and data

| Resource | Source | Use in the project |
|---|---|---|
| **All sprites** (idle, walk, sleep, eat, hurt, attack…) | [PMD Sprite Collaboration (PMDCollab/SpriteCollab)](https://github.com/PMDCollab/SpriteCollab) | Mystery-Dungeon-style animated sprites used everywhere: main screen, stat card, minigame, and the Pokédex grid + detail view |
| **Gen 1 base stats** | [PokéAPI](https://pokeapi.co) | Real ATK/DEF/SPD/HP for each species |

The **SpriteCollab** sprites are the work of its community of artists under their
own terms (Creative Commons Attribution-NonCommercial 4.0). Per-species/per-author
credit is in the original repository's
[tracker.json](https://github.com/PMDCollab/SpriteCollab/blob/master/tracker.json).
Huge thanks to that whole community for an enormous amount of work.

37 species have no animated sprite there yet. Theirs were made for this project (`tools/design.py`,
`tools/designs.py`) by adapting the SpriteCollab animation of a similar species, named in `designs.py`,
with colours from the species' own SpriteCollab portrait. They stay under the same CC BY-NC 4.0 terms.

> **Important if you reuse this repo:** the packaged sprite files
> (`tools/sdcard/mons/*.bin`) are derived from the sources above. Don't
> redistribute them commercially. If you publish the project, the clean approach
> is to distribute **only the code and scripts**, and have each user download and
> package the sprites from the original sources with `tools/pack_*.py` (or the web
> installer).

The **yard** drawings (`tools/assets/yard`) were made for this project with an AI image
generator, then reduced to a small pixel palette.

## Software / hardware

| Component | Author / source |
|---|---|
| GFX Library for Arduino | [moononournation](https://github.com/moononournation/Arduino_GFX) |
| SensorLib (CST9217 touch, PCF85063 RTC) | [Lewis He / lewisxhe](https://github.com/lewisxhe/SensorLib) |
| XPowersLib (AXP2101 PMU) | [Lewis He / lewisxhe](https://github.com/lewisxhe/XPowersLib) |
| Board and pinout | [Waveshare ESP32-S3-Touch-AMOLED-1.75](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.75) |
| Web installer | [ESP Web Tools](https://esphome.github.io/esp-web-tools/) (Nabu Casa) |
| Step detection (`steps.h`) | adapted from `imu.cpp` in [ShadowEnemyx/TamaPoke](https://github.com/ShadowEnemyx/TamaPoke/tree/tamapoke-expanded-update) (MIT) |
| Goggles, Santa hat, visor, chef hat, sun hat and nurse cap (`hats.h`) | pixel art by [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) (MIT, © 2026 Quique Tortosa) |
| The eight trainers, the way they are recolored, and four stickers of the trainer card (`trainers.h`, `tools/gen_trainers.py`) | [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) (MIT, © 2026 Quique Tortosa) |
| The other 14 stickers | drawn for this version |
| Battles: rules, moves, status effects, gym ladder idea, training games, battle sounds (`battle.*`, `battledata.*`, `duel.*`, `moveset.*`, `trainview.h`, `traindraw.h`, `train_ui.ino`, `gyms_battle.ino`) | based on [DylanPDao/TamaPoke](https://github.com/DylanPDao/TamaPoke) (MIT) |
| Battles between two devices (`duellink.*`, written anew) | idea from the same project (MIT) |
| Painted battle backgrounds (`tools/assets/backs`, `tools/sdcard/mons/battle.bin`) | [brianlevu/tamapoke-plus](https://github.com/brianlevu/tamapoke-plus) (MIT, © 2026 Dylan Dao, reallyjustsomeguy, and brianlevu). Its authors made them with FLUX.1 [schnell] (Apache-2.0) |
| Battle tune (`battletune.h`) | written for this version. The Game Boy music of the battle fork is Nintendo's and is not included |
| Interrupted trades: promise, journal and receipts (`trade.*`, written anew) | idea from [codester00/TamaPokeLAN](https://github.com/codester00/TamaPokeLAN) (MIT) |
| Chores confirmed by a parent, a goals text file, daily and weekly tasks (`today.*`, written anew) | ideas from [botero50/TamaPoke](https://github.com/botero50/TamaPoke) (MIT), [ryanc2811/tamapoke](https://github.com/ryanc2811/tamapoke) (CC BY-NC-SA 4.0) and [Boutsss/TamaPokeLANExp](https://github.com/Boutsss/TamaPokeLANExp) (MIT) |
| Arcade with harder levels of the mini games (`arcade.*`, written anew) | ideas from [Boutsss/TamaPokeLANExp](https://github.com/Boutsss/TamaPokeLANExp), [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) and [codester00/TamaPokeLAN](https://github.com/codester00/TamaPokeLAN) (all MIT) |
| Letters from a parent on the memory card (`letters.*`, `letterdraw.h`, `letters_ui.ino`, written anew) | idea and shape of the file from [ryanc2811/tamapoke](https://github.com/ryanc2811/tamapoke) (CC BY-NC-SA 4.0) |
| Pictures of Kalos, Alola, Galar and Paldea for the first choice and the starter chapter (`tools/make_region_maps.py`, `tools/region_art`) | drawn for this version, 2026-12-22, CC BY-NC-SA 4.0 like the rest. No official picture was traced, copied or recolored. Official pictures were looked at only to see what each region is known for. The small props in them (trees, lamps, flowers, jars) are cut from the travel maps of the base version |
| Holiday pictures (`art/holiday.tgf`, `art/winter.hsc`, `tools/holidays`) | original pixel art made for this project, 2026-12-22, drawn by code written with Claude, CC BY-NC-SA 4.0 like the rest. No third-party material |
| Pictures of the other five regions there | travel maps of the base version (CC BY-NC-SA 4.0), unchanged: Sail Village, Yawn Woods, Swing Ferry, Slide Town, Water Chess |

TamaPoke's own code (firmware and tools) is original work.
