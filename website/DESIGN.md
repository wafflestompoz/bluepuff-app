# bluepuff site design

Race-day briefing set on moving water. The hero is Regatta-blue water with wind streaks and dark puff patches drawn on a canvas, and a working sample briefing on top. The rest of the page sits on ice-blue paper and deep-navy panels.

## Colour

| Token | Hex | Use |
|---|---|---|
| `--regatta` | `#0A4DA8` | Hero water, header, featured plan, closing band, primary blue text accents |
| `--deep` | `#041F44` | Navy panels, rules, primary buttons on light or ice grounds |
| `--ice` | `#F2F8FF` | Page ground, buttons on blue |
| `--mist` | `#D2E8FF` | Second ground (app screens, clubs), quiet fills |
| `--ink` / `--ink-2` | `#0A2A57` / `#34567F` | Body text / secondary text on light grounds |
| `--sun` | `#FFD23F` | Reserved: the "Racing on" pill, the puff mark, streaks inside puffs, "gun." in the hero headline. Never buttons, rules or errors. |
| `--port` / `--stbd` | `#C8323A` / `#11804F` | Only for port and starboard tack advice, always with the word |

## Type

- **Big Shoulders** 800 for headings, prices and big readings (`12 kn`, `98%`, `€590`). Max 6rem.
- **Atkinson Hyperlegible Next** for body and UI. Its slashed zero is part of the legibility design.
- **Atkinson Hyperlegible Mono** only for clock times and tide heights.

## Shapes and depth

Pills for buttons and chips. 16–20px radius on panels. Shadows always offset downward with a soft blur. No side-stripe borders, no gradients on text, no glass.

## Motion

One authored moment: the hero wind field. It follows the briefing's wind (speed, gusts, direction) and pauses off-screen. Puffs are fixed in place so the still frame is the same on every load. Under reduced motion it draws one still frame. Everything else only has short hover transitions.
