# Changelog

All notable changes to **Letterboxd-Munfollow** are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project
uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

[README](./README.md) · [Releases](https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases)

---

## [Unreleased]

### Changed

- Repository renamed from `letterboxdunfollow` to `Letterboxd-Munfollow`. The old
  URL redirects, so existing links and clones keep working.
- Relicensed from GPL-3.0 to AGPL-3.0, with the supplemental attribution and
  commercial terms now stated in `NOTICE`.
- README rewritten and published in five languages: English, Turkish, Spanish,
  Chinese and Russian.

---

## [3.0.0] - 2026-03-09

### Added

- Filter the following list five ways: everyone, not following back, mutuals,
  fans who follow you without a follow back, and users you have blocked.
- Bulk actions on the current selection: unfollow, block, unblock and follow.
- Anti-ban pacing. A randomised wait between actions with a configurable floor
  and ceiling, plus an automatic pause after a set number of actions.
- Live statistics for following, followers, not following back, mutuals, fans,
  blocked, selected, and completed actions per type.
- Export the filtered list to a TXT file.
- Interface in English, Turkish and Spanish, switched inside the panel.
- Username detected from the URL when you are already on a profile page.
- Sort the list A to Z or Z to A.
- Confirmation prompt before every bulk action, with a separate and stronger
  warning for blocking.

### Security

- The script refuses to run on any host other than `letterboxd.com` and
  redirects there instead.

---

[Unreleased]: https://github.com/Miabeyefendi/Letterboxd-Munfollow/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/tag/v3.0.0
