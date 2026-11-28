# websplat UI: DESIGN.md

**Direction: Technical / field instrument.**
The page should read like the display of a laser measure or survey instrument:
dark, quiet, precise, labelled like equipment. It sits over a 3D scene, so it
stays low-contrast and out of the way, with one signal colour.

## Type
- **IBM Plex Mono** (500 / 600): anything you press, and any input name.
  Uppercase, `+0.08em` tracking.
- **IBM Plex Sans Condensed** (400 / 600): titles and explanations. Sentence case.
- Scale: **11 / 13 / 15 / 22 px**. Nothing in between.
- Fallbacks are the generic `monospace` / `sans-serif` only, used only if the web fonts fail.
- Never: Inter, Roboto, system-ui / -apple-system / Segoe UI.

## Colour
| Token      | Value                      | Use                                              |
|------------|----------------------------|--------------------------------------------------|
| `--ink`    | `#0E1012` @ 88%            | Panel / dialog background                        |
| `--paper`  | `#E9E6DF`                  | Primary text                                     |
| `--dim`    | `#8B9096`                  | Secondary text, captions                         |
| `--rule`   | `#E9E6DF` @ 12%            | The only line: one hairline between sections     |
| `--signal` | `#FF5F1F` (safety orange)  | Primary action, left hand, "add". Matches the test box. |
| `--laser`  | `#35D0C8` (cyan)           | Laser + mesh actions only. Matches the in-headset laser hover colour. |

- Neutral by default. Only `--signal` and `--laser` carry colour, and each has one meaning.
- No gradients, no glows, no purple or indigo.

## Hierarchy
- Comes from type size, weight, case and spacing, not boxes.
- No borders around rows, no key-cap boxes, no cards. At most one 1px `--rule` between sections.
- Spacing steps: **4 / 8 / 16 / 32 px**.

## Shape
- Corners **2px**. Buttons are rectangles, never pills.
- Primary button: solid `--signal`, `--ink` text.
- Secondary button: transparent, `--paper` text, 1px outline in `--paper` @ 30%.
- Shadows only to separate floating panels from the 3D scene, and kept subtle.

## Content
- Every label names the real control and the real result
  (e.g. `GRIP` + "Grab the splat and move it with your hand").
- No filler or placeholder copy. Wording matches the comments in `main.js`.

## Constraints
- UI styling lives in `index.html` only. **`main.js` is never edited** for styling;
  CSS layers over the inline padding / font-size that `main.js` sets
  (using `!important` only where it must override those inline values).
