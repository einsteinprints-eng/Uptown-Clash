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
| Andros | Grappler (Runway Lariat, Couture Clinch, Pink Spiral, Final Bow) | Nettelhorst School, Broadway, Chicago |
| Coop | Brawler with a thrown towel (Terrible Towel, Rising Shoulder, Power Dive, Power Grab) | Gainbridge Fieldhouse, Indianapolis |
| K-Pistol | Gunslinger zoner (Gold Double, Low Double, Sky Double, Scatter Shot, Snake Slide, TNT Toss, Cattle Toss, Pitbull Rush) | Airport tarmac, Gate B7 |
| Big Fras | Fast heavyweight boxer, all punches (Dash Straight, Dash Uppercut, Turn Punch, Rising Headbutt); walks in with two gators on chains | A farm in Jamaica |
| Big Jimmy | Sumo-style heavyweight (Hundred Palms, Sumo Headbutt, Body Drop, Big Toss, Dough Shot) | Cullom Street |
| Drew | Fast martial artist (Velvet Rush three-punch chain, Rising Dragon Kick, Flying Kick) | Montrose & Hazel, in front of Food Town |
| Little Kha | Smallest and quickest; Ryu-style (Football Throw, Soccer Ball Throw, Birthday Uppercut, Spin Kick) | Philadelphia stadium |

## Win screen
After the last round, the winner's victory sprite fills the left of the screen over the Uptown skyline at sunset, and their custom line is typed out beside their name. Only the winner is shown.

To change the words or pictures, edit the `WIN_SCREEN` list near the top of the script in `index.html`:
- `lines`: what each fighter says. Add more in quotes, separated by commas, and one is picked at random.
- `vs`: optional lines for one opponent, used half the time when that fighter loses.
- `pic`: leave `''` for the built-in head shot, or put a picture next to `index.html` (for example `win/dj.png`) and write its name. Tall pictures with a see-through background look best.

## Story mode
The default when playing the computer. Pick one fighter and beat every other fighter on the roster to become **Uptown Champ**. The first fight is on your own home turf; every fight after that is on the opponent's home stage. Each opponent is 5% tougher than the last. Lose a fight and you rematch that opponent.

## Controls
- **Player 1:** A/D move, W jump, S crouch, F punch, G kick
- **Player 2:** arrows move/jump/crouch, K punch, L kick
- Touch buttons appear on phones and tablets.
- Each fighter's full move list is shown under the game.

## Tech
Single self-contained HTML file: canvas rendering at 384×224, sprite atlases embedded as PNG data, all sound effects synthesized with the Web Audio API. No build step, no dependencies.
