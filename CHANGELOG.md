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

Adds the ability to reverse a block. Everything else was already in 1.0.0; the
full list is kept here so this entry stands on its own.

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

## [1.0.0] - 2026-03-09

First tagged version. Everything listed under 3.0.0 was already present here
except unblocking.

### Added

- Mutual check engine that scans the following, followers and blocked lists.
- Filters for not following back, mutuals, fans and blocked users.
- Bulk unfollow, block and follow on the current selection.
- Anti-ban pacing with configurable minimum and maximum delay and an automatic
  pause after a set number of actions.
- Export the filtered list to a TXT file.
- Interface in English, Turkish and Spanish.

> **Note on numbering.** The `v1.0.0` tag carries a script that reports itself as
> version 2.0.0 in its header. The tag is the authoritative reference point for
> this entry. Numbering is consistent from 3.0.0 onward.

---

[Unreleased]: https://github.com/Miabeyefendi/Letterboxd-Munfollow/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/Miabeyefendi/Letterboxd-Munfollow/compare/v1.0.0...v3.0.0
[1.0.0]: https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/tag/v1.0.0
