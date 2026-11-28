# Goal Lamp updates

**To update your lamp, open https://thmcarth.github.io/GoalHorn-updates/ in Chrome or Edge on a computer
and follow the steps.** It takes about 3 minutes over a USB cable. Your Wi-Fi, team, TV delay, lamp name,
colors and horn sounds are kept.

## How you hear about updates
Versions are numbered major.minor.patch (for example 1.2.3).

- **Major or minor update** (1.0.x → 1.1.0): required. The lamp's page shows a red banner until the lamp is
  updated. These fix things that stop the lamp working, such as a change to the NHL's game data.
- **Patch** (1.0.0 → 1.0.1): optional small fixes. No banner; see them under **Advanced → Check for
  updates** on the lamp's page.

The lamp checks once a day. It never installs anything by itself.

## For the maintainer
Lamps read `releases.json` from this repo:
`https://raw.githubusercontent.com/thmcarth/GoalHorn-updates/main/releases.json`. The install page is
GitHub Pages on `main` (`index.html`). Keep this repo public: if it is renamed or made private, lamps
silently stop seeing updates.

The install page writes only the program (`firmware.bin` at 0x10000). It never erases and never writes
the bootloader, partition table, settings (NVS) or horn sounds (LittleFS). It refuses any board that isn't
an ESP32 with 8 MB flash. A change to the partition table can't be shipped this way; it needs PlatformIO.

To publish a release:
1. Raise `FW_VERSION` in the firmware's `config.h` and build `devkitc_ve` (`build.ps1`).
2. Copy `.pio/build/devkitc_ve/firmware.bin` to `firmware/devkitc_ve/<version>/firmware.bin` here.
3. In `install.json`, set `version`, `path` and `md5` (`md5sum firmware.bin`).
4. Add the release to the top of `releases` in `releases.json`:
   `{"version": "1.1.0", "notes": "NHL changed its scoreboard feed"}`. The version number alone decides
   whether it is required.
5. Commit and push. The page updates in a minute or two; lamps see the release within a day.
