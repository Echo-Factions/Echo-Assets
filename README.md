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

- **[Echo-Factions-Server](https://github.com/Echo-Factions/Echo-Factions-Server)** —
  Discord deploy-webhook avatars pull `icon@2x.png` straight from the CDN. Its
  `server/docker/config/server-icon.png` is a **local file on purpose** (Minecraft's
  ping embeds the icon base64 rather than fetching a URL, and putting a CDN on the
  live game's startup path for a cosmetic asset is a bad trade). See that repo's
  `docs/ASSETS.md`.
- **[Echo-Website](https://github.com/Echo-Factions/Echo-Website)** —
  `public/favicon.png`, kept local so it survives a CDN outage.

> Both of those 64×64 copies predate `icon-64.png` and were cut from **older
> artwork** — a light tile with a purple glitched E, versus the current dark tile
> with particles. They are byte-identical to each other (sha1 `77b86cd8…`) and to
> nothing here. Syncing them to `icon-64.png` is a visible, player-facing change
> to the server list, so it's a deliberate decision, not a chore.
