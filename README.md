# Uptown Clash

A Street Fighter–style arcade fighting game with Chicago (and beyond) home stages.

**Play:** open `index.html` in any browser, or play it online at https://einsteinprints-eng.github.io/Uptown-Clash/

## Fighters
| Fighter | Style | Home stage |
|---|---|---|
| D.J. Dubb | Guile-style charge moves (Dubplate record throw, Bass Drop) | The Riviera, Uptown Chicago |
| K.T. 34 | Ken-style (Fireball, Touchdown Upper, Hurricane Punt) | Camp Randall, 50-yard line |
| Wilfredo | Vega-style (Hustle Roll, Sheffield Swoop, Irving Drop, Towel Toss) | Irving Park & Sheffield |
| T.P. | Sagat-style (Guitar Shot high/low, Power Chord, Knee Slide) | Madison Square Garden |

## Controls
- **Player 1:** A/D move, W jump, S crouch, F punch, G kick
- **Player 2:** arrows move/jump/crouch, K punch, L kick
- Touch buttons appear on phones and tablets.
- Each fighter's full move list is shown under the game.

## Tech
Single self-contained HTML file: canvas rendering at 384×224, sprite atlases embedded as PNG data, all sound effects synthesized with the Web Audio API. No build step, no dependencies.
