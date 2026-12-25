# TamaPoke updates

Finished updates for a few family devices (Waveshare ESP32-S3-Touch-AMOLED-1.75) that run a changed version of
[TamaPoke](https://github.com/socquique/TamaPoke), based on the fork by [Mu-Muu](https://github.com/Mu-Muu/TamaPoke).
A device reads `latest.txt` over Wi-Fi, checks its signature and then takes the files that are named there.

- **Non-commercial.** Not for sale, not affiliated with or endorsed by Nintendo, Game Freak or The Pokémon Company.
- **Licence:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0, with MIT parts. See [LICENSE](LICENSE).
- **Changed from the original** in December 2026: among others regions to start in, battles, chores and letters, a journal, holidays, gifts, raids, new pictures, and updates over Wi-Fi.
- **What is new:** [NOTES.md](NOTES.md).
- **Who made what:** [CREDITS.md](CREDITS.md).
- **Libraries inside the program:** Arduino core for ESP32 (LGPL 2.1) and ESP-IDF (Apache 2.0) by Espressif, and the ones in
  [licenses](licenses). Their source code is public:
  [arduino-esp32 3.3.10](https://github.com/espressif/arduino-esp32/tree/3.3.10).
