# GameList4MeDOT

Version **0.1.4**. Multilingual offline-first PWA for a personal video game library. No API keys, no accounts, no external data service integrations.

## Local in-app catalog
Search a public, third-party static index of approximately 20,000 Steam games from within the add/edit dialog. The source is https://kcdodson.github.io/holobar-games/v1/ and uses `meta.json` and per-letter `names/*.json` files. No API key or account is needed, but Internet and the third-party host are required. The bundled `catalog.txt` remains as fallback. Choose a result to populate title, genre, year and cover URL. The bundled catalog is a small curated fallback, not a complete game database. Extend it by adding `Title|SteamAppID|genreID|year` rows. The app uses a third-party static JSON index and the public Steam image CDN, not a live game-search API. Covers are external URLs, so availability and offline access are not guaranteed; upload a local cover for reliable offline use.

## Features
- Six statuses: Wishlist, Owned, Playing, Paused, Completed, Dropped.
- Sixteen genres, searchable and filterable.
- Personal rating (1–10), external rating (0–100) and explicit source.
- Public web-search shortcuts for Steam, MobyGames and Metacritic. These open a separate tab; the app does not scrape or import data automatically.
- Cover image upload or HTTPS image URL; notes, store, platform and release year.
- Local IndexedDB storage, JSON backup/restore, offline app shell.
- Italian/English translations in UTF-8 `lang/*.txt`.

## Publish
Upload all ZIP contents, including `lang/`, to https://github.com/dariodotsid/GameList4MeDOT. In Settings > Pages choose Deploy from a branch, main, /(root). Open https://dariodotsid.github.io/GameList4MeDOT/.

## Important limitations
Public search links require Internet. Websites may have regional restrictions or change their layouts. Because this PWA uses no API or login, it **cannot automatically fetch** cover art, metadata or ratings from these sites. Copy the rating and its source manually. Download a cover image you are permitted to use and upload it locally for offline access. External image URLs require Internet.

Your data is stored only in this browser. Export JSON backups regularly; deleting browser site data can erase the collection. Imported backups merge by game ID.

## Languages
TXT files contain `key=value` lines. To add a language, translate a copy, add it to the language selector and service worker asset list, then increment the service worker cache version.

## Files
- `LICENSE`: MIT license.
- `CHANGELOG.md`: version history.
- `DEVELOPMENT_LOG.md`: internal implementation decisions.

## Optional metadata enrichment (v0.1.4)
The app reads a **public static CSV file** from [GameSense](https://github.com/preethichelli/GameSense/blob/main/steam_games_2026.csv), containing 1,000 Steam game rows. This requires no account or API key. When a selected game matches by Steam AppID (or exact normalized name), the app fills release date, release year, mapped genre and Steam positive-review percentage when present. It does **not** fetch Metacritic scores. This percentage is not a Metascore and is clearly labeled in the rating source field.

Coverage is limited to games in that dataset. Other games retain manual fields. Metadata depends on the third-party GitHub raw file and may be outdated. Existing saved games are not automatically changed.
