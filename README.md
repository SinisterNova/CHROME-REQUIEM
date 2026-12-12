# CHROME REQUIEM (Beta)

A browser-based cyberpunk aerial combat game. You fly an analog-grafted interceptor, with no wireless receivers for ONIX to hijack, through a 12-mission campaign about perseverance and found family.

**Status:** open beta `0.9.0-beta.1`. Expect rough edges. Feedback is very welcome.

## Play

Open the hosted page (see *Deploy* below) or just open `index.html` in a modern browser. Desktop Chrome, Edge or Firefox with hardware acceleration works best. A keyboard is required; gamepads are supported. Touch is not supported yet.

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Pitch / roll | `W` `S` / `A` `D` | Left stick |
| Yaw | `Q` `E` | Right stick X |
| Cannon | `Space` | RT |
| Afterburner | `Shift` | RB |
| Harpoon missile | `F` | A |
| Thermite pods | `G` | X |
| Flares | `X` | B |
| EMP burst | `B` | D-pad down |
| Stall drift | `C` | Y |
| Analog Override | `V` | LT |
| Special weapon | `Z` | LB |
| Auto-turn to target (hold) | `R` | D-pad left |
| Toggle cockpit / external view | `H` | D-pad up |
| Pause | `Esc` | Start |

## Features

- 12-mission campaign with cutscenes, three acts and a late-game threat ramp
- Four airframes (Mutt, Wraith-Killer, Ironclad, Valkyrie) and three equippable special weapons
- 3D cockpit with working radar, systems and attitude screens
- Settings: master volume, screen shake, invert pitch, graphics quality, FPS counter
- Built-in bug report screen (**Options, then Report a bug**) that copies diagnostics

## Deploy to GitHub Pages

1. Create a new repository and upload `index.html`, `README.md` and `.nojekyll` to the root.
2. Go to **Settings, then Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
3. After a minute your game is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.
4. Open `index.html`, search for `YOUR-USERNAME` (in the `BETA` constant) and replace it with your repository path so *Report a bug, then Open GitHub issue* opens your issue tracker.

## Notes

- The game loads **three.js r128** from cdnjs and fonts from Google Fonts, so it needs an internet connection the first time. To go fully offline, download `three.min.js` next to `index.html` and change the `<script src>` near the top.
- Progress and settings are stored in your browser's `localStorage`. Clearing site data resets them.
- Known beta limits: no touch controls, balance numbers are untuned, and audio is synthesised (no music files).

## License

Add a license of your choice before making the repository public. Without one, all rights are reserved by default.
