# VidRift public site and player documentation

Public landing page, embed examples and integration docs at https://vidrift.net.
The player is served from https://embed.vidrift.net; the legacy .in embed remains supported.

## Source names and selection (2026-10-18)

Orion is MovieBox. Vexon is the separate hosted movie source; Evion is the TV source.
Available hosted movies/TV start with the corresponding hosted source on our own
sites; explicit source choices remain available. Partner playback routing is unchanged.
A partner-owned CDN requires host-specific server provisioning and validation;
changing a global source URL is not a per-partner setting.

Keep this public repository free of internal topology, origin credentials,
signed playback URLs and account tokens. Use the existing deploy.sh for an
intentional site release; documentation-only maintenance needs no player restart.

## The page

`index.html` is the whole site (`deploy.sh` copies it to `/docs` and `/player`); `img/` holds real screenshots of the player.

- Home: the first card is the real player with the headline on it, one panel beside it (tabs "Embed code" and "Customise"),
  three player screenshots, six feature lines, the URL shapes, a resume example, four questions.
- Look (2026-12-23): one flat menu on the page's edges, a title's colours blurred behind the page, soft rounded cards and pills
  without borders, no entrance animations. Space Grotesk for headings, Manrope for text, DM Mono for code only; all three are
  served from `fonts/` (cached for good by `_headers`, so a changed font needs a new file name).
- Phones start with an upright card (`p` in `PICKS`, a poster without a title); it takes the video's shape once it plays.
- Docs describe what the player does today. A player change that adds, removes or moves something updates the docs and the
  "Changes" section in the same go, and the screenshots if it shows.
- Demo titles are `PICKS`. Every one must be on Polaris or BigBang, which always lead on this page (`isLandingPage` in the
  embed's `server.js`). Never a title on a takedown
  list (7movies `content-blocklist.json`, the embed's `blocklist.json`).
- The demo does not send `vidrift:nextup-info`: that would hide the player's own episode drawer. It follows `vidrift:episode`.
- Local preview: `wrangler pages dev .` after copying `index.html` into `docs/` and `player/` as `deploy.sh` does. It never shows BigBang, because the grant goes to the vidrift.net host only.
