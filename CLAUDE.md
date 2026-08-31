# CLAUDE.md — operating instructions for this repo

This file is for an AI agent (or a human) picking up work on this project later. It covers the parts that aren't obvious from the code: exactly how this site gets published, what credentials it needs, and the gotchas that cost time to discover the first time around.

## What this is

A static arcade of five self-contained HTML games (see README.md for the list), served by a single Cloudflare Worker at **games.nmathur.net**. There is no backend, no database, no build framework — just HTML files and one small script that packages them into a Worker.

## Environment / credentials

A `.env` file in the repo root (gitignored, never commit it) with:

```
CLOUDFLARE_API_TOKEN=...
CLOUDFLARE_ACCOUNT_ID=...
DOMAIN=nmathur.net
```

**Required API token permissions** (Cloudflare dashboard → My Profile → API Tokens → edit the token → permissions). The token used for this project needs all of these — if any is missing you'll get a generic `{"code":10000,"message":"Authentication error"}` or `9109 Unauthorized` with no indication of which scope is the problem:

- **Account → Workers Scripts → Edit** (upload the worker code)
- **Zone → Workers Routes → Edit** (attach the custom domain `games.nmathur.net`)
- **Zone → Zone Settings → Edit** (security level, TLS version, HTTPS enforcement, browser integrity check)
- **Zone → Bot Management → Edit** (Bot Fight Mode — free on Cloudflare's Free plan, but it's a separate permission from Zone Settings)

Reference values for this specific site (not secrets — zone/account IDs are visible in any Cloudflare dashboard URL, only the API token itself is sensitive):
- Zone ID for `nmathur.net`: `7600500c6806a847c0b9328d749db106`
- Cloudflare Worker name: `games`

## Publishing a change — the normal way

From the repo root:

```bash
node worker/build.js
cd worker
wrangler deploy
```

`wrangler` will pick up `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` from the environment. If they're only in `.env` and not exported, run:

```bash
set -a; source ../.env; set +a
wrangler deploy
```

If `wrangler` isn't installed: `npm install -g wrangler` (needs npm registry access — see the fallback below if that's not available in your environment).

## Publishing a change — API fallback (no wrangler / no npm registry)

This is how the site was actually deployed during initial development, because the sandboxed agent environment used couldn't reach the npm registry to install wrangler. It talks to the Cloudflare API directly:

```bash
# 1. Rebuild worker/src/index.js from the .html files
node worker/build.js

# 2. Write deploy metadata (matches wrangler.toml's [observability] block)
cat > /tmp/metadata.json <<'EOF'
{
  "main_module": "index.js",
  "compatibility_date": "2025-01-01",
  "observability": {
    "enabled": false,
    "head_sampling_rate": 1,
    "logs": { "enabled": true, "head_sampling_rate": 1, "invocation_logs": true }
  }
}
EOF

# 3. Upload the script
set -a; source .env; set +a
curl -s -X PUT "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/workers/scripts/games" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  -F "metadata=@/tmp/metadata.json;type=application/json" \
  -F "index.js=@worker/src/index.js;type=application/javascript+module"
```

A successful response has `"success":true` and an empty `errors` array.

**The custom domain (`games.nmathur.net`) only needs to be attached once** — it's a zone-level binding independent of the script content, so redeploying the script doesn't require redoing this. If it's ever missing (fresh zone, new domain), attach it with:

```bash
ZONE_ID=7600500c6806a847c0b9328d749db106
curl -s -X PUT "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/workers/domains" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" \
  -d "{\"environment\":\"production\",\"hostname\":\"games.nmathur.net\",\"service\":\"games\",\"zone_id\":\"$ZONE_ID\"}"
```

## Verifying a deploy

Fetch each route and confirm the `<title>` matches and the page isn't empty:

```bash
for route in "" neon-swarm prism-break void-drift star-catch math-storm; do
  echo "=== /$route ==="
  curl -s "https://games.nmathur.net/$route" | grep -o '<title>[^<]*</title>'
done
```

If curl can't reach the domain from your environment (common in sandboxed agents with allowlisted egress), use a web-fetch tool instead — append a throwaway query string (`?v=2`) on repeat checks, since some fetch tools cache by URL.

To confirm the CSP script-hash actually matches what's served (a mismatch silently blocks the game with no visible error — it won't throw, the page just won't run):

```bash
python3 -c "
import re, hashlib, base64
html = open('math-storm.html').read()   # swap filename per page
m = re.search(r'<script[^>]*>([\s\S]*?)</script>', html)
h = hashlib.sha256(m.group(1).encode('utf-8')).digest()
print('sha256-' + base64.b64encode(h).decode())
"
grep -o "sha256-[A-Za-z0-9+/=]*" worker/src/index.js
```

Both hashes for a given page should be identical.

## How the CSP hashing works (worker/build.js)

Each page ships a strict `Content-Security-Policy: script-src 'self' 'sha256-<hash>'` — no `unsafe-inline` for scripts. `worker/build.js` computes that hash from each page's inline `<script>` block at build time and bakes it into `worker/src/index.js`.

**This means every page must have exactly one `<script>...</script>` block.** If you add a second inline script tag, the build only hashes the first one it finds and the second will be silently blocked by the browser at runtime. If a page ever needs more script content, append it to the existing single `<script>` tag rather than adding a new one.

`style-src` still allows `'unsafe-inline'` (inline `style="..."` attributes like the "◀ ARCADE" back-link are used on every page) — only script injection is locked down.

`worker/src/index.js` is auto-generated. Don't hand-edit it — changes will be silently overwritten the next time someone runs `worker/build.js`. Edit the `.html` files instead.

## Adding a new game

1. Create `<name>.html` in the repo root. Copy the boilerplate from an existing game (`math-storm.html` is a clean recent example) for: DPR-aware canvas scaling, the `fit()` resize handler, the pointer/keyboard input pattern, and the "◀ ARCADE" back link (`href="/"`).
2. Keep all JS in exactly one `<script>` tag (see CSP note above).
3. No external resources of any kind — no CDN scripts, no web fonts, no image URLs, no `fetch()`/`XMLHttpRequest` calls. The CSP is `default-src 'none'` with everything else explicitly opted in; anything external will be silently blocked.
4. If it targets young kids, follow `star-catch.html`'s conventions: no lives/game-over/fail state, big touch targets, gentle non-punishing feedback on wrong answers. If it's a general-audience arcade game, follow the `neon-swarm.html`/`prism-break.html`/`void-drift.html` pattern instead (lives, game over, high score).
5. Add an entry to the `PAGES` array in `worker/build.js`:
   ```js
   { key: "MY_GAME", file: "my-game.html", routes: ["/my-game", "/my-game.html", "/my-game/"] },
   ```
6. Add a card to the `.grid` in `index.html` (copy an existing `<a class="card" href="/...">` block).
7. Run `node worker/build.js`, deploy, verify (see above).
8. Keep names and content original — no trademarked titles, characters, or copied assets. See the "A note on originality" section in README.md.

## Security posture (zone-level)

Applied directly via the Cloudflare API (not in this repo, since they're zone settings rather than Worker code) — if the zone is ever recreated, reapply:

```bash
ZONE_ID=7600500c6806a847c0b9328d749db106
set -a; source .env; set +a

curl -s -X PATCH "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/always_use_https" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" -d '{"value":"on"}'

curl -s -X PATCH "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/min_tls_version" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" -d '{"value":"1.2"}'

curl -s -X PUT "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/bot_management" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" -H "Content-Type: application/json" -d '{"fight_mode":true}'
```

`security_level` (medium) and `browser_check` (on) were already the zone defaults — confirm with a GET to `/zones/$ZONE_ID/settings/<name>` before assuming a PATCH is needed.

All of this is within Cloudflare's **Free** plan. Don't enable anything that requires a paid plan (WAF managed rulesets, advanced rate limiting rules beyond the free allowance) without checking with the site owner first — the explicit requirement when this was set up was free-tier only.

## Git workflow gotcha

If you're operating in a sandboxed agent environment where the repo folder is a synced mount (not a native filesystem), `git commit` can fail with `Unable to create '.git/index.lock': File exists` even though no other git process is actually running — the mount layer sometimes won't let the sandbox unlink its own lock file. Fix:

```bash
rm -f .git/index.lock .git/HEAD.lock .git/objects/maintenance.lock
```

then retry the commit. This is specific to that kind of sandboxed/synced environment — on a normal local machine this shouldn't come up.

## GitHub

Repo: `nijmathur/neon-swarm` (public). Push with the normal `git push` once committed.
