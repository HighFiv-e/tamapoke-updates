# Credits

TamaPoke is a **non-commercial, personal-use** project. It does not sell or
commercially redistribute any copyrighted material. Pokémon and all related
names, designs and characters are trademarks and © of **Nintendo / Game Freak /
The Pokémon Company**.

This project is not affiliated with or endorsed by any of those companies.

## Sprites and data

| Resource | Source | Use in the project |
|---|---|---|
| **The animated sprites** (idle, walk, sleep, eat, hurt, attack…) | [PMD Sprite Collaboration (PMDCollab/SpriteCollab)](https://github.com/PMDCollab/SpriteCollab) | Mystery-Dungeon-style animated sprites used everywhere: main screen, stat card, minigame, and the Pokédex grid + detail view |
| **Gen 1 base stats** | [PokéAPI](https://pokeapi.co) | Real ATK/DEF/SPD/HP for each species |

The **SpriteCollab** sprites are partly the work of its community of artists, under the terms noted there for
each of them (CC BY-NC 4.0, or its older terms PMDCollab 1 and 2), and partly the official animations of the
Mystery Dungeon games by CHUNSOFT, for which SpriteCollab lists no licence ("Unspecified"). About half of the
species credit CHUNSOFT. Per-species/per-author credit is in the original repository's
[tracker.json](https://github.com/PMDCollab/SpriteCollab/blob/master/tracker.json) and in the `credits.txt` of each species.
Huge thanks to that whole community for an enormous amount of work.

37 species have no animated sprite there yet. Theirs were made for this project (`tools/design.py`,
`tools/designs.py`) by adapting the SpriteCollab animation of a similar species, named in `designs.py`,
with colours from the species' own SpriteCollab portrait. They stay under the terms of the animation they come from.

The program itself holds nine small spare sprites (species 1 to 9, `species.h`), drawn by code for this project (`tools/sprites.py`).

Region covers and landscapes: drawn for this version (see the table below). The programs up to build 13 still hold the older covers, from
[Mu-Muu/TamaPoke](https://github.com/Mu-Muu/TamaPoke), whose README describes them as AI-generated for that version. The pictures for Kalos, Alola, Galar and Paldea in the first choice and the starter chapter were drawn for this version.

> **Important if you reuse this repo:** the packaged sprite files
> (`tools/sdcard/mons/*.bin`) are derived from the sources above. Don't
> redistribute them commercially. If you publish the project, the clean approach
> is to distribute **only the code and scripts**, and have each user download and
> package the sprites from the original sources with `tools/pack_*.py` (or the web
> installer).

All holiday scenes and items, the places (village, hatchery, library, room, houses, trails, battle places and gym halls), the shop goods, treats, toys, new stickers, badges and card frames (`art/*2*.pak`), the home yard with its decorations and shop pieces, and the shop hats are original pixel art made for this project in December 2026, drawn by code written with Claude, CC BY-NC-SA 4.0 like the rest. They use no third-party art.

Gifts, raid prizes and the effects of the gifts for one Pokemon: original pixel art made for this project, 2026-12-22, drawn by code written with Claude, CC BY-NC-SA 4.0 like the rest. No third-party material.

The older programs that are still here (`app-2.bin` to `app-13.bin`) have other pictures for two of these: yard drawings made for this project with an AI image
generator, and six hats (goggles, Santa hat, visor, chef hat, sun hat, nurse cap) by [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) (MIT, © 2026 Quique Tortosa).

## Software / hardware

| Component | Author / source |
|---|---|
| GFX Library for Arduino | [moononournation](https://github.com/moononournation/Arduino_GFX) |
| SensorLib (CST9217 touch, PCF85063 RTC) | [Lewis He / lewisxhe](https://github.com/lewisxhe/SensorLib) |
| XPowersLib (AXP2101 PMU) | [Lewis He / lewisxhe](https://github.com/lewisxhe/XPowersLib) |
| Board and pinout | [Waveshare ESP32-S3-Touch-AMOLED-1.75](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.75) |
| Web installer | [ESP Web Tools](https://esphome.github.io/esp-web-tools/) (Nabu Casa) |
| Step detection (`steps.h`) | adapted from `imu.cpp` in [ShadowEnemyx/TamaPoke](https://github.com/ShadowEnemyx/TamaPoke/tree/tamapoke-expanded-update) (MIT) |
| The eight trainers, the way they are recolored, and four stickers of the trainer card (`trainers.h`, `tools/gen_trainers.py`) | [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) (MIT, © 2026 Quique Tortosa) |
| The other stickers | drawn for this version |
| Battles: rules, moves, status effects, gym ladder idea, training games, battle sounds (`battle.*`, `battledata.*`, `duel.*`, `moveset.*`, `trainview.h`, `traindraw.h`, `train_ui.ino`, `gyms_battle.ino`) | based on [DylanPDao/TamaPoke](https://github.com/DylanPDao/TamaPoke) (MIT) |
| Battles between two devices (`duellink.*`, written anew) | idea from the same project (MIT) |
| Painted battle backgrounds (`tools/assets/backs`, `tools/sdcard/mons/battle.bin`) | [brianlevu/tamapoke-plus](https://github.com/brianlevu/tamapoke-plus) (MIT, © 2026 Dylan Dao, reallyjustsomeguy, and brianlevu). Its authors made them with FLUX.1 [schnell] (Apache-2.0) |
| Letters on the screen | the classic 5x7 font of the GFX Library for Arduino, from the Adafruit GFX Library (BSD, see `licenses`) |
| Battle tune (`battletune.h`) | written for this version. The Game Boy music of the battle fork is Nintendo's and is not included |
| Interrupted trades: promise, journal and receipts (`trade.*`, written anew) | idea from [codester00/TamaPokeLAN](https://github.com/codester00/TamaPokeLAN) (MIT) |
| Chores confirmed by a parent, a goals text file, daily and weekly tasks (`today.*`, written anew) | ideas from [botero50/TamaPoke](https://github.com/botero50/TamaPoke) (MIT), [ryanc2811/tamapoke](https://github.com/ryanc2811/tamapoke) (CC BY-NC-SA 4.0) and [Boutsss/TamaPokeLANExp](https://github.com/Boutsss/TamaPokeLANExp) (MIT) |
| Arcade with harder levels of the mini games (`arcade.*`, written anew) | ideas from [Boutsss/TamaPokeLANExp](https://github.com/Boutsss/TamaPokeLANExp), [JacobDevine/TamaPoke](https://github.com/JacobDevine/TamaPoke) and [codester00/TamaPokeLAN](https://github.com/codester00/TamaPokeLAN) (all MIT) |
| Letters from a parent on the memory card (`letters.*`, `letterdraw.h`, `letters_ui.ino`, written anew) | idea and shape of the file from [ryanc2811/tamapoke](https://github.com/ryanc2811/tamapoke) (CC BY-NC-SA 4.0) |
| Pictures of Kalos, Alola, Galar and Paldea for the first choice and the starter chapter (`tools/make_region_maps.py`, `tools/region_art`) | drawn for this version, 2026-12-22, CC BY-NC-SA 4.0 like the rest. No official picture was traced, copied or recolored. Official pictures were looked at only to see what each region is known for. The small props in them (trees, lamps, flowers, jars) are cut from the travel maps of the base version |
| Holiday pictures (`art/holiday.tgf`, `art/holiday2.tgf`, `art/*.hsc`, `tools/holidays`) | original pixel art made for this project, 2026-12-22, drawn by code written with Claude, CC BY-NC-SA 4.0 like the rest. No third-party material |
| Landscapes of the nine regions (`tools/assets/places/regions`, `regions.h`, `mons/bg1.bin` to `bg9.bin`, `art/regions2*.pak`) | original pixel art made for this project, 2026-12-22, drawn by code written with Claude (`tools/places/regions1` to `regions9`), CC BY-NC-SA 4.0 like the rest. They replace the AI-generated poster of the base version; nothing of it is left in them |
| Pictures of the other five regions there | travel maps of the base version (CC BY-NC-SA 4.0), unchanged: Sail Village, Yawn Woods, Swing Ferry, Slide Town, Water Chess |

TamaPoke's own code (firmware and tools) is original work.

## The Pokemon pictures changed for this project

These are not part of update 18; the family devices got them by cable. For some species movements were missing: sleeping, walking,
eating, being hurt, attacking and hopping. **Changed for this project:** the missing movements were made from the SpriteCollab frames of the same
species, and the shiny ones from those of the normal form. The rest is as SpriteCollab has it, only packed. They stay under the terms that
SpriteCollab lists for each artist (CC BY-NC 4.0, or PMDCollab 1 and 2). CHUNSOFT stands for the official animations of the Mystery Dungeon games,
for which SpriteCollab lists no licence ("Unspecified"). Non-commercial only.

| Pokemon | Animation by | Shiny colours by |
|---|---|---|
| 16 Pidgey | CHUNSOFT, JFain | SilverDeoxys563, Some_Shinx |
| 26 Raichu | CHUNSOFT, Grimlin, Top_Kec | G〜 |
| 53 Persian | CHUNSOFT | El_Pangoro_Parse |
| 59 Arcanine | CHUNSOFT | Tacocoa, baronessfaron |
| 132 Ditto | CHUNSOFT, Caitemis | ShyStarryRain |
| 161 Sentret | CHUNSOFT, Emmuffin, Neat_Neato | Lovi, Emmuffin |
| 171 Lanturn | CHUNSOFT, JFain | Prismatic |
| 185 Sudowoodo | CHUNSOFT | Prismatic, Noo |
| 191 Sunkern | CHUNSOFT, Emboarger | Tacocoa |
| 203 Girafarig | CHUNSOFT, JFain | Emmuffin |
| 225 Delibird | CHUNSOFT, G〜, FlowerSnek | G〜 |
| 274 Nuzleaf | CHUNSOFT, JFain | Emmuffin |
| 327 Spinda | CHUNSOFT, JFain | El_Pangoro_Parse |
| 341 Corphish | CHUNSOFT, Caitemis | Morei |
| 346 Cradily | CHUNSOFT, JFain | Anonymous |
| 361 Snorunt | CHUNSOFT, JFain | Emmuffin |
| 388 Grotle | CHUNSOFT, Caitemis | Chi |
| 392 Infernape | CHUNSOFT, Caitemis | Lovi |
| 396 Starly | CHUNSOFT, Emboarger, JFain | Lovi, Emmuffin |
| 407 Roserade | CHUNSOFT, JFain, G〜 | an artist listed without a name, ShyStarryRain, Emmuffin |
| 417 Pachirisu | CHUNSOFT, JFain, baronessfaron | Prismatic, JFain |
| 430 Honchkrow | CHUNSOFT, Caitemis | Scizivire |
| 434 Stunky | CHUNSOFT, JFain | Caitemis |
| 440 Happiny | CHUNSOFT, JFain | Lovi |
| 453 Croagunk | CHUNSOFT, Caitemis | Emmuffin |
| 510 Liepard | LightBlueBlaze | ShyStarryRain |
| 592 Frillish | adapted for this project from Jellicent by G〜 | made for this project |
| 593 Jellicent | G〜 | G〜 |
| 618 Stunfisk | Emmuffin | Emmuffin |
| 621 Druddigon | baronessfaron | Deeshura |
| 643 Reshiram | Top_Kec | Top_Kec |
| 668 Pyroar | ZoroarkDX, baronessfaron | baronessfaron |
| 677 Espurr | NeroIntruder | Noo |
| 683 Aromatisse | stressparticles, baronessfaron | baronessfaron |
| 688 Binacle | Soulja | baronessfaron |
| 702 Dedenne | Inv3rse, baronessfaron | rhys |
| 727 Incineroar | avalancheman, mixy:3, JFain | ShyStarryRain |
| 733 Toucannon | G〜 | G〜 |
| 745 Lycanroc | baronessfaron, Emmuffin, JFain | Emmuffin |
| 805 Stakataka | Top_Kec | Top_Kec |
| 810 Grookey | bwappi, JFain | bwappi |
| 812 Rillaboom | baronessfaron | Emmuffin |
| 865 Sirfetch'd | baronessfaron | baronessfaron |
| 867 Runerigus | Top_Kec | Top_Kec |
| 874 Stonjourner | baronessfaron, Emmuffin | Emmuffin |
| 879 Copperajah | nataniel-sama, Emmuffin | Emmuffin |
| 883 Arctovish | Soulja | Emmuffin |
| 908 Meowscarada | LazerBlitz, JFain | LazerBlitz |
| 909 Fuecoco | JFain, G〜, Caitemis | G〜 |
| 912 Quaxly | JFain, NickOnimura | ShyStarryRain |
| 917 Tarountula | G〜 | G〜 |
| 929 Dolliv | G〜 | G〜 |
| 945 Grafaiai | G〜 | G〜 |
| 948 Toedscool | pi3.14, Gelius | &lt;SKREE> |
| 949 Toedscruel | adapted for this project from Toedscool by pi3.14, Gelius | made for this project |
| 968 Orthworm | Soulja, DavKriz, baronessfaron | Emmuffin |
| 990 Iron Treads | G〜 | G〜 |
| 992 Iron Hands | pi3.14, Soulja | G〜 |
| 995 Iron Thorns | Soulja | G〜 |
| 1002 Chien-Pao | adapted for this project from Liepard by LightBlueBlaze | made for this project |
| 1003 Ting-Lu | G〜 | G〜 |
| 1020 Gouging Fire | G〜 | G〜 |
| 1021 Raging Bolt | Michael12, pi3.14, Caitemis | Emmuffin |
| 1025 Pecharunt | G〜 | G〜 |
| 80 Mega Slowbro | Soulja, Emmuffin | Emmuffin |
| 254 Mega Sceptile | Emmuffin | Emmuffin |
| 319 Mega Sharpedo | baronessfaron | Emmuffin |
| 560 Mega Scrafty | pi3.14, Soulja, Emmuffin | Emmuffin |
| 701 Mega Hawlucha | Emmuffin, Soulja | Emmuffin |

Names as in the SpriteCollab `tracker.json` and `credit_names.txt`, December 2026.
