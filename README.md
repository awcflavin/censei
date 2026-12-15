# Censei

**[censei.io](https://censei.io)**: census + sensei. A daily yes-or-no guessing game. Everyone gets the same seven questions each day. You answer each one, then drag the bar to guess what share of players said yes, and score up to 100 points per guess. At the end you get a shareable emoji score grid.

After each guess, a samurai reveals the true split by cutting through it exactly at that point.

## Reveal styles

Tap **✦ Reveal** in the bottom-right corner to choose one:

- **Anime cut-in** (default): a full-screen, hand-drawn swordsman leaps out through speed lines, hangs in the air in front of the moon, then strikes. After a smear frame and an inverted impact frame, the whole screen splits apart along the cut, exactly at the true split.
- **3D samurai**: an armoured samurai in black lacquer and gold lacing, built in three.js, sprints in, leaps, draws and brings the katana down through the bar at the split.
- **Ink cut-in**: the same motion drawn as a teal ink silhouette against a yellow sun on pale paper, with brush-stroke slashes and ink splatter.
- **Video clip**: upload any short slash video, mark the frame and the spot where the blade hits, and the game places and times the clip so the cut lands on the split. It can remove plain or green backgrounds. The clip is stored in your browser only.

Adding `?fx=anime`, `?fx=ink`, `?fx=3d` or `?fx=clip` to the address picks a style for that page.

## Running it

The whole game is in `public/index.html`. Serve that folder with any static server, for example:

```
python -m http.server 5179 --directory public
```

Then open http://localhost:5179. three.js r128 and the Google Fonts load from CDNs. If WebGL or three.js is unavailable, the game falls back to a 2D samurai.

The crowd percentages and the shared results come from the Claude artifact storage it was built for. When that isn't available, the game uses built-in sample splits.

## Deploying

The site is hosted on Cloudflare Workers as static assets (see `wrangler.jsonc`). Pushing to `main` deploys it via Cloudflare's GitHub integration, or deploy by hand with `npx wrangler deploy`.
