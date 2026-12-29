# Internal Development Log

## 2026-12-29 - v0.1.4
- Preserved baseline v0.1.3 search, local catalog, statuses, genres and storage.
- Added static CSV metadata lookup from preethichelli/GameSense (1,000 Steam rows).
- CSV parser handles quoted fields, embedded commas and escaped double quotes.
- Matching by Steam AppID first, exact normalized title second.
- Date saved separately as `releaseDate`; original `release` year retained for compatibility.
- Genre mapping is approximate and user-editable.
- Steam review score is a percentage, not a Metacritic score; source is explicitly stored.
- Missing values remain blank. No automatic modification of already saved games.
- Static syntax and archive checks performed; live-browser fetch and image rendering remain unverified.


## 2026-12-29 - v0.1.3
- Third-party public static dataset: https://kcdodson.github.io/holobar-games/v1/. Its meta.json reported 20,000 entries at research time.
- Fetch only the initial-letter shard when searching; cache in memory; debounce input and discard stale responses.
- No API key, login, scraping, or server-side component. Network requests for static JSON and cover images remain necessary.
- Local TXT catalog remains fallback; genre and year are not inferred for external results.
- Remote host availability and image URLs need real-browser testing.


## 2026-12-29 - v0.1.2
- Added local `catalog.txt` with `title|Steam app ID|genre ID|release year` records.
- Suggestions run entirely against downloaded static text, with no API requests.
- Cover previews and saved URLs use the public Steam image CDN, which may change or fail.
- Existing manual web search and image upload remain available.
- Browser interaction and external image availability have not been fully verified.


## 2026-12-29 - v0.1.1 no-API revision
- User requirement: no RAWG or any API/login for searches.
- Removed API key storage and RAWG fetch implementation.
- Public website shortcuts open separate browser tabs; no scraping or automatic import.
- Metascore remains manual with editable source, preserving the data model for future sources.
- Offline image storage uses local upload resized to 640px maximum dimension.
- Dictionary keys updated in both TXT files.
- Service worker cache version incremented.

## 2026-12-29 - v0.1.0
- Initial PWA, IndexedDB, six status IDs, sixteen genre IDs, TXT dictionaries, backup/restore, ratings and covers.

## Deferred
- Automated data retrieval, cloud sync and store account import are out of scope.

## Verification
- JavaScript syntax, manifest, dictionaries and ZIP integrity checked. Browser UI and deployment need user acceptance testing.
