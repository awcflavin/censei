# Censei

**[censei.io](https://censei.io)**: census + sensei. A daily yes-or-no guessing game.

Everyone gets the same six questions each day. Answer each one within 15 seconds, then drag the bar to guess what share of players said yes. A samurai leaps up and cuts the screen apart exactly at the true split.

## Scoring

Each guess earns a fixed score, for a top total of 600:

| Result | Off by | Points |
|---|---|---|
| ⚔️ Flawless Cut | 0 | 100 |
| 🎯 Clean Slice | 1–3 | 90 |
| ⚡ Sharp Slash | 4–10 | 75 |
| 💫 Glancing Blow | 11–20 | 50 |
| 🌀 Wild Swing | 21–30 | 25 |
| 🍃 Whiff | 31+ | 0 |
| 💤 Still Sheathed | no guess | 0 |

The total sets the day's rank: Sensei (525+), Samurai (450+), Swordsman (375+), Apprentice (300+), Rookie (200+) or Dojo Dunce.

## Running it

The whole game is in `public/index.html`, with no build step. Serve the folder with any static server, then open http://localhost:5179:

```
python -m http.server 5179 --directory public
```

## Good to know

- **Crowd percentages are samples.** The site has no database yet, so the splits are made up.
- **There are 10 days of questions**, which then repeat.
- **Games are saved in the player's browser**, so each day can be played once per browser.
- **Other reveals are switched off.** A 3D samurai, an ink version and a video clip option are still in the code. Set `REVEAL_PICKER` to `true` to bring back the button that switches between them.

## Deploying

Pushing to `main` deploys to Cloudflare Workers (see `wrangler.jsonc`).
