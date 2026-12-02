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

## Landing page (2026-12-02)

`index.html` is the whole site (`deploy.sh` copies it to `/docs` and `/player`). The home page is: one headline, the real player
with one panel beside it (tabs "Embed code" and "Customise"), six feature lines, the three URL shapes, four questions.
The six demo titles in `PICKS` are ones BigBang holds at its best (Dune, Fight Club, Inception and The Rings of Power S1E1 in 4K;
Game of Thrones and Attack on Titan in 1080p). The embed gives vidrift.net BigBang for exactly those ids (`DEMO_BIGBANG` in its
`server.js`): change both lists together. A local preview (`python3 -m http.server`) never shows BigBang, because the grant goes
to the vidrift.net host only.

