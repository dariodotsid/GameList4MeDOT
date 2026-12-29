# Changelog

## [0.1.4] - 2026-12-29
- Kept v0.1.3 game search and covers unchanged.
- Added automatic release date, release year, genre and Steam positive-review score from a public static 1,000-row CSV dataset, where matched.
- Added a separate release-date field; retained release year and existing saved records.
- Clarified external rating is not necessarily Metacritic.


## [0.1.3] - 2026-12-29
- Added in-app remote search against a public static index of approximately 20,000 Steam games.
- Searches are performed on per-letter JSON files with no login or API key.
- Kept local TXT fallback and manual entry.
- Selected games populate title and cover URL; genre/year can be set manually when missing.


## [0.1.2] - 2026-12-29
- Added in-app suggestions from a bundled TXT game catalog with cover previews.
- Selecting a result fills title, genre, release year and Steam CDN cover URL.
- No APIs or login. Catalog is limited and can be expanded manually.


## [0.1.1] - 2026-12-29
### Changed
- Removed RAWG integration, API key input and all external API calls.
- Added public search shortcuts for Steam, MobyGames and Metacritic.
- External ratings and covers are entered manually, with source attribution.

## [0.1.0] - 2026-12-29
- Initial six-state game library, 16 genres, two rating fields, cover gallery, TXT languages, JSON backups and PWA shell.
- Initial RAWG integration (removed in 0.1.1).
