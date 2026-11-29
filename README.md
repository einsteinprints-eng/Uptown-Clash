# Uptown Clash

![Uptown Clash title screen](cover.png)

An original arcade fighting game with Chicago (and beyond) home stages.

**Play:** open `index.html` in any browser, or play it online at https://einsteinprints-eng.github.io/Uptown-Clash/

## Fighters
| Fighter | Style | Home stage |
|---|---|---|
| D.J. Dubb | Charge fighter: hold back, then strike (Dubplate record throw, Bass Drop) | The Riviera, Uptown Chicago |
| K.T. 34 | All-rounder with a fireball and rising uppercut (Fireball, Touchdown Upper, Hurricane Punt) | Camp Randall, 50-yard line |
| Wilfredo | Agile acrobat with diving attacks (Hustle Roll, Sheffield Swoop, Irving Drop, Towel Toss) | Irving Park & Sheffield |
| T.P. | Long-range power hitter (Guitar Shot high/low, Power Chord, Knee Slide) | Madison Square Garden |

## Controls
- **Player 1:** A/D move, W jump, S crouch, F punch, G kick
- **Player 2:** arrows move/jump/crouch, K punch, L kick
- Touch buttons appear on phones and tablets.
- Each fighter's full move list is shown under the game.

## Tech
Single self-contained HTML file: canvas rendering at 384×224, sprite atlases embedded as PNG data, all sound effects synthesized with the Web Audio API. No build step, no dependencies.
