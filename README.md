# NMATHUR ARCADE

A small arcade of original, browser-based games, live at **[games.nmathur.net](https://games.nmathur.net)**.

Every game is a single self-contained HTML file — no build tooling, no external dependencies, no network calls, no accounts, no analytics. They run entirely in the browser and use `localStorage` only to remember your high score.

## Games

| Game | Route | What it is |
|---|---|---|
| **Neon Swarm** | [/neon-swarm](https://games.nmathur.net/neon-swarm) | Fixed shooter in the *Galaga* family. Waves of enemies fly in formation, peel off to dive-bomb you (worth 2x points), and drop power-ups. 3 lives. |
| **Prism Break** | [/prism-break](https://games.nmathur.net/prism-break) | Brick breaker. Bounce the ball, clear every row, chase power-ups (wide paddle, multi-ball, laser, slow, extra life). 3 lives. |
| **Void Drift** | [/void-drift](https://games.nmathur.net/void-drift) | Asteroids-style space shooter with real momentum physics — rotate, thrust, screen wrap. Big rocks split into smaller ones when shot. 3 lives. |
| **Star Catch** | [/star-catch](https://games.nmathur.net/star-catch) | Math game for ages 5–10. Tap the bubble with the right answer. No lives, no game over, no time pressure — adaptive difficulty and a read-aloud mode for pre-readers. |
| **Math Storm** | [/math-storm](https://games.nmathur.net/math-storm) | Equation bubbles fall from the top; type the answer before one hits the floor. 3 lives, difficulty ramps up as you go. |

All games work with keyboard and touch, and scale to fit any screen.

## A note on originality

Several of these games are inspired by classic arcade genres (fixed shooters, brick breakers, asteroid shooters). Game *mechanics* — the general rules of "shoot the descending enemies" or "bounce a ball off a paddle to break bricks" — aren't protected by copyright; only specific expression is (art, code, music, character designs, trademarked names). Every game here uses original code, original vector art, and original names, and doesn't reference or resemble any trademarked title or character.

## Project structure

```
gamer/
├── index.html          landing page / game picker
├── neon-swarm.html      ┐
├── prism-break.html     │  each game is one self-contained
├── void-drift.html      │  HTML file: inline <style>, inline
├── star-catch.html      │  <script>, no external assets
├── math-storm.html      ┘
├── .env                 Cloudflare credentials (not committed)
├── .gitignore
└── worker/
    ├── build.js          generates worker/src/index.js from the HTML files above
    ├── src/index.js       AUTO-GENERATED — the actual deployed Cloudflare Worker
    ├── wrangler.toml      Worker config (name, routes, observability)
    └── public/            unused legacy artifact, safe to ignore
```

## Playing locally

Just open any of the `.html` files directly in a browser — they're fully self-contained. No server, no build step needed for local testing.

## Publishing changes

See **[CLAUDE.md](./CLAUDE.md)** for the full, detailed publish workflow, including exact commands, required environment variables, and how the security headers are generated. Short version:

```bash
node worker/build.js          # regenerate worker/src/index.js from the .html files
cd worker && wrangler deploy  # publish to games.nmathur.net
```

## Security

The site runs on Cloudflare's free plan with:
- A strict per-page Content-Security-Policy (each page's script is allow-listed by exact SHA-256 hash — no `unsafe-inline`)
- HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy
- Cloudflare Bot Fight Mode, Browser Integrity Check, medium Security Level, forced HTTPS, TLS 1.2 minimum

No user data is collected anywhere on the site.
