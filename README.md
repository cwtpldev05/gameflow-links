# gameflow-links

Landing page for GameFlow challenge links (`/c/?id=ch_XXXXXX&k=<claim token>`), served by GitHub Pages until GameFlow has its own domain.

It records the click for the deferred install flow (`record_link_click`, granted to anon). It then opens the app (Android `intent://`, iOS `gameflow://`), or the Play Store with the challenge in the install referrer.

App code: github.com/cwtpldev05/gamereel. See `src/features/challenges/deferred.ts` and `supabase/migrations/20261103000001_deferred_links.sql`.

The key in `c/index.html` is the public **anon** key, the same one every app install ships. Never put any other key here.
