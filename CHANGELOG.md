# Changelog

What changed in each release. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- A button beside an opponent's code opens their Slippi profile in your browser.
- An opponent's page lists how they finished each past ranked season, as their Slippi profile does: rank, rating and set record. Seasons already stored for the rank filter show at once. Otherwise a page that stays open looks them up, one player in one request, and not again until a season ends.

### Fixed

- The copy button beside an opponent's code, and clicking a replay's file path, now copy to the clipboard. Before, they said "Copied" and copied nothing.

### Security

- Updated `cookie` to 0.18.3, which fixes GHSA-8wcq-xq25-7fhm. Eppi lists the crate in `Cargo.lock` and doesn't build it, so no download was affected.
- Updated `ws` to 8.23.0, which fixes GHSA-37g9-w4hg-h9qr. Only the stats check in `tools/verify-stats` uses it, and it isn't part of Eppi.

## [1.0.2] - 2026-11-11

### Fixed

- On Windows, `eppi.exe` (in Explorer, the taskbar and the Start menu) now has the Grandmaster badge like the window does, at every size, instead of the old "e" icon.

## [1.0.1] - 2026-11-09

### Fixed

- On an opponent's page, the rows under "On each stage" and "Against their characters" no longer swap places while you move the mouse or scroll.

### Changed

- Fewer rank lookups. Filtering by rank only looks up opponents from the games your other filters keep, skips games from before ranked began, and fetches a finished season once, so a new season no longer refetches everyone. Each of those lookups also refreshes the player's current rank.
- Opponents you haven't played in a month have their rank refreshed weekly instead of daily.
- Scrolling quickly no longer queues lookups for rows you've scrolled past; the rows on screen go first.

### Security

- Updated `tar`, `bytes`, `xxhash-rust`, `slab` and `rand` to versions that fix known advisories (GHSA-gchp-q4r4-x4ff, GHSA-j4xf-2g29-59ph, GHSA-3pv8-6f4r-ffg2, GHSA-434x-w66g-qw3r, GHSA-6g2r-675j-hx59, GHSA-qx2v-8332-m4fv, GHSA-cq8v-f236-94qc).

## [1.0.0] - 2026-11-09

The first release of the rewrite: a new app, not an update to the old one.

### Added

- **Tonight**: your session so far, how far your rating moved, and the opponent you're playing right now, with a desktop notification when a game starts.
- **Replays**: every game, newest first. Ranked sets, and unranked sessions with the same person, fold into one row with the score. Filter by date, ranked season, mode, character, stage and your opponent's rank in that season.
- **Search** by netplay name, connect code or in-game tag.
- **Stats** for each game (Overview, Kills, Punishes, Actions), worked out the way slippi-js does it.
- **Play** a game, a set, a kill or a punish in Slippi's playback Dolphin.
- **Opponents**: your record against everyone, by their character and by stage, with notes.
- **Me**: your record, ranks and seasons, your numbers next to your opponents', week-by-week trends and a matchup report.
- **Highlights**: search every punish by damage, kills or zero-to-deaths and watch them back to back.
- More than one replay folder, nested folders, and replays copied into several places counted once.
- Downloads for Windows, macOS (Apple Silicon and Intel) and Linux on the Releases page.

### Changed

- Licensed under GPL-3.0-or-later (the stats crate, a port of slippi-js, under LGPL-3.0-or-later). Earlier versions were MIT or Apache-2.0.

[Unreleased]: https://github.com/rj-jones/eppi/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/rj-jones/eppi/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/rj-jones/eppi/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/rj-jones/eppi/releases/tag/v1.0.0
