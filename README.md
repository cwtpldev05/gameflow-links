# gameflow-links (taptapp.in)

One Cloudflare Pages project (build: none, output dir: `/`) serving everything on `taptapp.in`:

| Path | What |
|---|---|
| `/` | Home with the **Download now** button |
| `/download` | 302 to the current APK (`_redirects`). Later: the Play Store, then the App Store. Edit that one line only. |
| `/c/?id=ch_XXXXXX&k=<claim token>` | Challenge link landing page. Records the click (`record_link_click`, anon), opens the app, or falls back to the store with the challenge kept. |
| `/privacy` | Privacy policy (store listings need a public URL) |
| `/.well-known/assetlinks.json` | Android App Links (needs the SHA-256 of the signing key) |
| `/.well-known/apple-app-site-association` | iOS Universal Links (needs the Apple Team ID) |

The key in `c/index.html` is the public **anon** key, the same one every app install ships. Never put any other key here.

APKs are too big for Pages (25 MiB per file): host them in an R2 bucket on `dl.taptapp.in`.

App code: github.com/cwtpldev05/gamereel (`src/lib/links.ts` is the host setting; `app.config.ts` feeds it to the native manifest).
