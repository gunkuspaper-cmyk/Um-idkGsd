# Progress Detected (Geode mod)

Pass your normal-mode best in a level and:
1. "Progress detected..." plays (game freezes during it, optional)
2. A skill check pops up: "[2 . 3]" counts down (game is paused while it shows) (random 1-4 sec by default). Tap in time = you survive, nothing else happens
3. Miss it: "Frick you" plays and you're launched upward
4. 0.5s later you die (computer-fail sound plays as you die)
5. On respawn, "Frick you" plays again

Settings: Enabled, Freeze During Intro, Intro Length, Skill Check on/off, Skill Check Min/Max Time, Game Speed During Check, Volume.

## Building for Android (easiest: GitHub Actions)
1. Make a GitHub repo, push this folder to the `main` branch.
2. Go to Actions -> "Build Geode Mod" -> it builds Android32 + Android64 (+ Windows).
3. Download the "Build Output" artifact, grab the `.geode` file.
4. Open it with the Geode launcher / drop it in your Geode `mods` folder on the phone.

Local build: install Geode CLI (4.0.0+) + SDK v6, set GEODE_SDK, then `geode build --platform android64`.

Built for Geometry Dash 2.2091 and Geode v6.x (`mod.json` says `geode: 6.0.0`, `gd: 2.2091`). You need Geode v6 installed on your phone, and Geode CLI 4.0.0+ if you build locally.

Edit `mod.json` -> `id`/`developer` before building.
