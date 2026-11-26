# The Dark Pattern Escape Room

An interactive browser game that puts you in the shoes of an online shopper trying to buy one plane ticket while the checkout tries to trick you at every step. Fall for a trap and the screen freezes to explain the psychology behind it. Then flip sides and design your own dark patterns to see what happens to a crowd of simulated shoppers.

**Live demo:** _add your link here_

## What it is

A single-file web game (HTML, CSS and vanilla JavaScript, no build step, no dependencies) built as a portfolio piece on consumer psychology and deceptive design.

### Mode 1: Escape Room

Five checkout screens, five real-world dark patterns. Spot the trap and take the clean route, or click the bait and get hit with a "Trap triggered!" popup.

| Step | Dark pattern | Psychology behind it |
|---|---|---|
| Choose your fare | Fake countdown timer and "only 2 seats left" | Loss aversion, scarcity |
| Customize your trip | Pre-checked insurance and add-ons | Default bias |
| One last upgrade? | "No thanks, I don't care about my comfort" | Confirmshaming, social self-image |
| Payment | Auto-renewing "free" trial pre-selected | Status quo bias, present bias |
| Plans changed | Guilt trips and counter-offers before you can cancel | Roach motel, friction asymmetry, sunk cost |

You get a live "money leaked" meter, a timer, and a rank at the end (from *Unbreakable* to *A gift to marketers*).

### Mode 2: Design a Dark Pattern

Pick which tricks to deploy, set the intensity, and release them on 60 simulated shoppers. You see:

- Day-1 signups for a useless subscription
- How many shoppers push back angrily (psychological reactance)
- Month-6 revenue after churn
- A Trust Meter that shows what the tricks do to the brand

The lesson: dark patterns often win Day 1 and lose the long game.

## Theory it draws on

- **Dual-process thinking (System 1 / System 2):** Kahneman, *Thinking, Fast and Slow* (2011)
- **Loss aversion:** Tversky & Kahneman (1991)
- **Default effects:** Johnson & Goldstein (2003)
- **Persuasion Knowledge Model:** Friestad & Wright (1994)
- **Psychological reactance:** Brehm (1966)
- **Dark patterns in the wild:** Mathur et al., *Dark Patterns at Scale* (2019)

## Run it

No install needed.

1. Download `index.html` (rename the file if needed).
2. Open it in any modern browser.

Or host it free with GitHub Pages: **Settings → Pages → Deploy from branch → main / root**.

## Limitations (read this)

- **The sandbox is a toy model.** Its numbers (pull, reactance, retention) are illustrative assumptions, not fitted to real data. It shows the *direction* of the effects, not a forecast.
- The airline, prices and fees are fictional.
- Sound uses the Web Audio API and only starts after you click "Click to enter".

## Design notes

- Palette: deep teal `#071919` and mint `#c9f7b2`, with automatic light and dark mode.
- Type: Anton (display), Inter (body), IBM Plex Mono (readouts), loaded from Google Fonts.
- Respects `prefers-reduced-motion`.

## Author

Built by Meghan, MSc Business Psychology, Heriot-Watt University Dubai.

## Licence

MIT. See `LICENSE`.
