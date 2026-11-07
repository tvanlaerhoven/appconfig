# Radio catalog policy — 2026-11-06

The active catalog contains 18 distinct existing VRT stations, reduced from 627 entries. The default `stations.json` contains only VRT stations. The separate `stations-all.json` preserves the original 627-entry catalog for opt-in phone discovery. Station IDs, ordering, stream URLs and artwork references of retained entries are unchanged.

Retained: Studio Brussel, UNTZ, Vuurland, Zware Gitaren/Bruut, De Tijdloze, De Jaren Nul; MNM and MNM Hits; the five Radio 2 regional feeds; Radio 2 Relax; Radio Bene; Ketnet Hits; Klara and Klara Continuo. This is a reduction of the existing music catalog, not an expansion to every VRT feed.

The generic `radio-2` entry is removed because it mixed a malformed VRT URL with unrelated streams. Old Bene Bene and Unwind entries duplicate the retained Radio Bene and Radio 2 Relax services and are also removed. Retired IDs must never be reused. The active stream audit remains VRT-only. All 627 original posters are retained under `posters/` for `stations-all.json`; filenames and image bytes match the original catalog.

## Source review

[VRT's official stream list](https://www.vrt.be/nl/ons-aanbod/streamingslinks-radio) explicitly supplies streaming URLs for smaller third-party apps and services. Each retained station maps to a feed on that list; existing VRT QuantumCast URLs are retained alongside their VRT Icecast fallbacks. [VRT's general terms](https://www.vrt.be/nl/info/gebruiksvoorwaarden) still reserve intellectual-property rights. This evidence supports the narrower station selection; it does not establish blanket clearance for artwork, commercial use or every distribution method.

Other public broadcasters were reviewed and excluded:

- [RTBF terms, D.3–D.3.1](https://www.rtbf.be/cgu) and [embedding guidance](https://support.rtbf.be/hc/fr-fr/articles/16218160049937-Int%C3%A9grer-un-contenu-de-RTBF-Auvio-sur-mon-site) prescribe the official embed/player and restrict reuse. They do not establish permission for Dropadelic's direct-stream playback.
- [NPO online terms, section 3](https://npo.nl/overnpo/algemene-voorwaarden/algemene-voorwaarden-online) restrict stream use to broadcaster pages/player and require permission for other uses.
- [BBC third-party distribution policy](https://www.bbc.co.uk/sounds/help/questions/recent-changes-to-bbc-sounds/changes-third-party-info): exclude pending an approved distribution arrangement.

Public-broadcaster status, a playable URL, CORS support, a directory listing or inclusion in another app is not sufficient evidence for adding a station. Record broadcaster-specific terms or written permission covering the intended use before expanding this catalog.

## Validation and rollout

Run `npm run validate:stations -- --no-write` from the sibling Dropadelic app repository. Check that every retained stream URL belongs to VRT and that IDs, audits and poster references agree. Stream probes verify technical availability, not usage rights.

Publishing requires committing and pushing this repository. Apps and the relay load this same catalog. No cache-version change is needed because the app has no users yet.
