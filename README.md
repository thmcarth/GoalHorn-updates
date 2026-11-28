# Goal Lamp updates

Your goal lamp checks this page's release list once a day. When a newer version is out, the lamp's web
page shows a banner:

- **Update available**: a new version with improvements. Your lamp keeps working without it.
- **Update required** (red): something changed that stops older lamps working, most often a change to the
  NHL's game data. The lamp may miss goals until it is updated.

The lamp never installs anything by itself.

## Updating your lamp
Updating needs a USB data cable and a computer with the lamp's firmware tools. Contact the person who
gave you the lamp. Only the program is replaced: your Wi-Fi, team, TV delay, lamp name and colors are kept.

## Release history
| Version | Required | Notes |
|---|---|---|
| 1.0.0 | No | First release: all 32 teams, horn and lamp timed to your TV, end-of-game horn, team-color lamp, lamp names |

## For the maintainer
Lamps read `releases.json` from this repo's `main` branch:
`https://raw.githubusercontent.com/thmcarth/GoalHorn-updates/main/releases.json`.
Keep this repo public. If it is renamed or made private, lamps silently stop seeing updates.

To publish a release:
1. Raise `FW_VERSION` in the firmware's `config.h`, build and flash.
2. Add the release to the top of `releases` in `releases.json`, e.g.
   `{"version": "1.1.0", "required": true, "notes": "NHL changed its scoreboard feed"}`.
   Mark it `required` only when older versions stop working.
3. Add a row to the table above, then commit and push. Lamps see it within a day.
