# gameflow-links (taptapp.in)

One Vercel project (framework: Other, no build, output dir: `.`) serving everything on `taptapp.in`:

| Path | What |
|---|---|
| `/` | Home with the **Download now** button |
| `/download` | 302 to the current APK (`vercel.json`). Later: the Play Store, then the App Store. Edit that one redirect only. |
| `/c/?id=ch_XXXXXX&k=<claim token>` | Challenge link landing page. Records the click (`record_link_click`, anon), opens the app, or falls back to the store with the challenge kept. |
| `/privacy` | Privacy policy (store listings need a public URL) |
| `/.well-known/assetlinks.json` | Android App Links (needs the SHA-256 of the signing key) |
| `/.well-known/apple-app-site-association` | iOS Universal Links (needs the Apple Team ID) |

The key in `c/index.html` is the public **anon** key, the same one every app install ships. Never put any other key here.

The APK is not in this repo: it is a GitHub Release asset named `gameflow.apk` (placeholder target in `vercel.json`; change it if the APK lives elsewhere).

App code: github.com/cwtpldev05/gamereel (`src/lib/links.ts` is the host setting; `app.config.ts` feeds it to the native manifest).
