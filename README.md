# Echo-Assets

Brand art for **ECHO Factions** — the icon, logo and banner. Kept out of the
server and website repos so the art can change without a code commit, and served
from **`https://assets.echofactions.net`** (built and hosted by Netlify, proxied
by Cloudflare).

## The pack

| File | Pixels | Size | For |
|---|---|---|---|
| `asset-pack/icon-64.png` | 64×64 | 4 KB | the Minecraft **server-list icon** and the website favicon — both need exactly this size |
| `asset-pack/icon.png` | 256×256 | 26 KB | general 1x icon |
| `asset-pack/icon@2x.png` | 512×512 | 52 KB | 2x icon — **the master**; the other two are cut from it |
| `asset-pack/logo.png` | 455×256 | 72 KB | wordmark, 1x |
| `asset-pack/logo@2x.png` | 910×512 | 212 KB | wordmark, 2x |
| `asset-pack/banner.png` | 998×128 | 86 KB | wide banner, 1x |
| `asset-pack/banner@2x.png` | 1997×256 | 222 KB | wide banner, 2x |

All RGB, 8-bit, non-interlaced, no alpha channel — the "rounded corners" are dark
pixels, not transparency. Keep new files that way so the set stays uniform.

## Using the CDN

> **The URL needs the `.png`.**
>
> - `https://assets.echofactions.net/icon@2x` → **404**
> - `https://assets.echofactions.net/icon@2x.png` → **200 `image/png`**
>
> The 404 is an HTML page, so anything that blindly saves the response ends up
> with a web page named `.png` rather than an error.

That is `netlify.toml` doing exactly what it says and no more:

```toml
[[redirects]]
from = "/*"
to = "/asset-pack/:splat"
status = 200
```

It rewrites the path into `asset-pack/`, and nothing else. So `/icon@2x.png`
becomes `/asset-pack/icon@2x.png` and resolves; `/icon@2x` becomes
`/asset-pack/icon@2x`, which is not a file, so it 404s. There is no extension
inference. (`/asset-pack/icon@2x.png` also works — Netlify serves a real file
before consulting redirects — but prefer the short root form.)

Extensionless URLs *could* be supported by adding one explicit rule per asset
ahead of the catch-all. A single `/:name` → `/:name.png` rule will **not** do it:
it would also match `icon@2x.png` and rewrite it to `icon@2x.png.png`, breaking
the URLs that work today.

Every file is served byte-for-byte identical to what's committed here — it's a
mirror, not a re-encode.

## Regenerating `icon-64.png`

It is **derived** from `icon@2x.png`, not drawn separately. 512→64 is an exact
8:1 reduction. Redo it whenever the master icon changes:

```bash
npm install sharp
node -e "require('sharp')('asset-pack/icon@2x.png')
  .resize(64, 64, { kernel: 'lanczos3', fit: 'fill' })
  .png({ compressionLevel: 9, effort: 10 })
  .toFile('asset-pack/icon-64.png')"
```

Check it still reads at 64px — the particles and the glitch edge are the first
things to go.

## Who consumes this

| Repo | Uses from the CDN | Keeps local |
|---|---|---|
| **[Echo-Factions-Server](https://github.com/Echo-Factions/Echo-Factions-Server)** | `icon@2x.png` as the Discord deploy-webhook avatar | `server/docker/config/server-icon.png` — Minecraft's ping embeds the icon base64 rather than fetching a URL, and a CDN on the live game's startup path for a cosmetic asset is a bad trade |
| **[Echo-Website](https://github.com/Echo-Factions/Echo-Website)** | `logo@2x.png` as `og:image`/`twitter:image`, `icon.png` as `apple-touch-icon` | `public/favicon.png` — same-origin, no extra handshake on first paint, survives a CDN outage |

`og:image` is the one that genuinely *needs* the CDN: it must be an absolute URL,
because the fetcher is Discord's or Twitter's crawler rather than a browser that
knows the site's origin. `logo@2x` is the card because it already looks like one
and its ~1.78:1 fills a large-summary embed; `banner@2x` at 7.8:1 letterboxes to a
strip and `icon@2x` renders as a thumbnail.

Full reasoning, and what deliberately stays a file, lives in
Echo-Factions-Server's `docs/ASSETS.md`.

> Both 64×64 copies downstream predate `icon-64.png` and were cut from **older
> artwork** — a light tile with a purple glitched E, versus the current dark tile
> with particles. They are byte-identical to each other (sha1 `77b86cd8…`) and to
> nothing here. Syncing them is a visible, player-facing change, so it's a
> deliberate decision. Note the website renders its favicon as the page **logo**
> at 88px under `image-rendering: pixelated` — which flatters the old pixel-art
> icon and would not flatter the current smooth one, so that swap needs a CSS
> change too.

> Both of those 64×64 copies predate `icon-64.png` and were cut from **older
> artwork** — a light tile with a purple glitched E, versus the current dark tile
> with particles. They are byte-identical to each other (sha1 `77b86cd8…`) and to
> nothing here. Syncing them to `icon-64.png` is a visible, player-facing change
> to the server list, so it's a deliberate decision, not a chore.
