# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this guide adheres to [Semantic Versioning 2.0.0](https://semver.org/)
(`MAJOR.MINOR.PATCH`) independent of JVCKENWOOD receiver firmware numbering.

## [Unreleased]

## [1.3.0] - 2026-12-25

### Added

- Added an explicit exclusion table for incompatible `DDX57`-prefix sibling
  receivers (`DDX5706S`, `DDX575BT`, `DDX574BH`, `DDX573BH` and retailer typo
  `DDX5705S`).
- Added quoted macOS volume handling (`VOL="/Volumes/..."`), `dot_clean -m`
  AppleDouble cleanup and `cmp` checks, plus Windows PowerShell
  `Get-FileHash -LiteralPath` (avoiding case-insensitive wildcard duplication)
  and `fc.exe /b` verification.
- Added Manual `B5H-0358-23` page 4’s USB-disconnect warning before pressing
  `<Reset>`, engine Auto Start-Stop precautions, `kenwood.com` scheduled server
  maintenance guidance and the GitHub PDF preview download notice beneath the
  top metadata bar.

### Changed

- Rebuilt [page 10](ddx57-firmware-update-guide.pdf#page=10) natively with
  `DejaVu Sans Mono` version strings, unified running chrome, uppercase table
  headers, circular step badges, named destinations and symmetric two-level
  (`H1` → `H2`) PDF outlines without non-breaking spaces.
- Enriched the compiled PDF to linearized PDF 1.7 (ISO 14289-1 `PDF/UA-1`)
  compliance: `/Scope /Column` on all 16 `/TH` table header cells, accessible
  `/Contents` descriptions and deduplicated boxes on all `/Link` annotations,
  restored top-left running header back-links on pages 2–10, `/PageLabels`
  (`1`–`10`), `/Tabs /S`, synchronized `/Info` and XMP metadata, ≥ 8.0 pt type
  floor and WCAG 2.2 Level AAA (≥ 7.0:1) contrast across all text and links.
- Updated the 16 June 2026 release note summary to quote Kenwood’s verbatim
  `"Improved functions."` entry, elevated single-partition Master Boot Record
  (`dos` / MBR) checks across Linux, macOS and Windows (`coreutils` ≥ 9.6 and
  `fish` 4.10.0 noted), standardized first-party authorship (`© 2026 Ryan
  Musante`) and synchronized `README.md` and page 9 references (including `.en`
  on `pacman.8.en` and Kenwood Canada support).
- Preserved the original four-file repository distribution (`CHANGELOG.md`,
  `LICENSE`, `README.md` and `ddx57-firmware-update-guide.pdf`).

### Removed

- Removed self-referential third-party fork wording (`Adapted from ryanmusante’s
  original project revision`).
- Removed the off-topic Microsoft OneDrive Files On-Demand link, duplicate split
  link annotations on pages 1, 6 and 9, the statement treating Master Boot
  Record as optional and the extra trailing blank line in `LICENSE`.

## [1.2.2] - 2026-12-17

*(Consolidates the 15–17 December 2026 `1.2.2` publication commits up to
[`b0f0bc50`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/commit/b0f0bc5056516842726184814d51bf7e1bedde8a).)*

### Added

- Expanded the [guide](ddx57-firmware-update-guide.pdf) from nine pages to ten
  (16 December), keeping the [ten update steps on page 7](ddx57-firmware-update-guide.pdf#page=7),
  adding [three worked results](ddx57-firmware-update-guide.pdf#page=10) and a
  support checklist, and linking the receiver manual and direct USB rules.
- Added checks for imported receivers, ambiguous `MCU` suffixes, phone
  disconnection, photographing both results and an outdoor exhaust warning on
  the cover with a ten-minute total time allowance (15 December).
- Added Kenwood’s precautions about a hot USB drive, receiver controls and
  settings that may reset (16 December field corrections).

### Changed

- Distinguished the 16 June release for both models from the 5 November firmware
  index, clarified that `K6` came from the example receiver and noted that Row A
  can retain its starting `MCU` suffix when `APP` advances (16 December).
- Directed readers to Kenwood for mismatches before retrying, repeated the Linux
  mount check before comparison, set the PDF to open with bookmarks and replaced
  the writing lines on pages 2 and 8 with matching instructions (15–16 December).

### Removed

- Omitted the Content Credentials of the
  [12 December original](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/66b6b20c37bce1fc7641991f76b362e8b16b2aa7/ddx57-firmware-update-guide.pdf);
  subsequent rebuilt PDFs are unsigned.

### Fixed

- Kept the link to page 10 with the other contents entries in the cover’s text
  and tag order (17 December contents navigation fix).
- Replaced overlapping contents links with one named link per row, aligned the
  cover’s time allowance with page 7 and tested extraction/comparison examples
  with dummy files (15–16 December).

## [1.2.1] - 2026-12-12

### Changed

- Required Linux users to wait for `udev` and check for three nonempty regular
  files.
- Explained how to select the `MCU` row and when to question a changed Row A
  suffix.
- Distinguished file size in bytes from allocated space on macOS and Windows.

### Fixed

- Stopped the `fish` check at the first failed comparison and reserved the final
  success message for three matching files and a clean directory listing.

## [1.2.0] - 2026-12-12

### Added

- Added model, `APP` and `MCU` checks before download and identified earlier
  screen values as examples.
- Added outdoor parking and carbon monoxide precautions.
- Added linked contents, source links and space to record both sets of versions.

### Changed

- Presented all ten steps together, including both reboots and the two safe
  removal points.
- Distinguished a brief blank screen from Kenwood’s guidance for a continuously
  blank display lasting more than five minutes.
- Separated the software agreement and publisher verification from checks for
  archive damage.
- Required a fresh extraction directory, a mounted FAT32 volume reported as
  `vfat`, overwrite protection, file comparisons and safe ejection on Linux.
- Added filename extension checks on macOS and Windows and separated Kenwood’s
  USB requirements from optional formatting choices.

### Removed

- Removed unsupported instructions to retry a single update stage.

### Fixed

- Replaced the blanket Windows FAT32 size limit with platform-specific guidance.
- Restored the full CC BY 4.0 license, including Section 6 numbering, both
  considerations links and the CC0 notice.

## [1.1.0] - 2026-12-03

### Changed

- Expanded the guide from seven to nine pages and grouped preparation, in-car
  updates and troubleshooting into three parts.
- Moved the checklist ahead of the procedure and highlighted Kenwood’s USB
  restrictions.
- Labeled the `APP` and `MCU` stages in Figure 1 and added the update table to
  the cover.
- Rebuilt the guide as a tagged PDF with bookmarks, document language and a
  `PDF/UA-1` identifier.

## [1.0.3] - 2026-11-21

### Changed

- Added Kenwood’s listed size of 48.5 MB to the download check and displayed
  both version strings in monospace.

## [1.0.2] - 2026-11-21

### Added

- Added the download confirmation page, archive file list check and required
  Linux tools.
- Cited manual `B5H-0358-23` for `SETUP` and added partitioning references for
  macOS and Windows.

### Removed

- Removed the obsolete `DDX5707S_09.zip` listing.

### Fixed

- Replaced the suggestion to try USB 3 with Kenwood’s USB 2.0 requirement.
- Matched Kenwood’s `APP` notation and warning that an update error can leave
  the receiver unusable.
- Corrected the update timeline and the transition from step 4 to step 5.

## [1.0.1] - 2026-10-29

### Added

- Documented the `210521_1A` and `210521_1B` variants; an unchanged `MCU` after
  success never justifies skipping the `MCU` step.
- Added the incomplete result with `APP` `220124` and `MCU` `240525_1E`.

### Fixed

- Corrected the `README` inventory and checksum (PDF-only distribution).
- Clarified the reboot diagram, marked inferred layer roles and linked the USB
  and Disk Utility sources.

## [1.0.0] - 2026-10-04

The original notes reported a source check on 2026-10-03. The archived files do
not independently confirm earlier review dates.

### Added

- Published the seven-page CC BY 4.0 guide to `DDX5707S_10.zip` for `DDX5707S`
  and `DDX57S` receivers.
- Covered eligibility, download, USB preparation, both update stages and
  verification of `APP` `260402` and the applicable `MCU` result.
- Included four figures, two checklists, an outcome table and troubleshooting
  advice.

## Archived PDF SHA-256 Ledger

| Edition | Commit / Date | Pages | Bytes | `ddx57-firmware-update-guide.pdf` SHA-256 |
| --- | --- | --- | --- | --- |
| `1.3.0` | `2026-12-25` (current) | 10 | `413,760` | `093da9b0ffb23efa94d7b3889ac9dbf4a3352c8fbe5f8263dbaab12d45c7eb26` |
| `1.2.2` | [`b0f0bc50`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/commit/b0f0bc5056516842726184814d51bf7e1bedde8a) (`2026-12-17`) | 10 | `122,848` | `5fdf1a759fb954e13eca176843c68008842e7c319831970a7190792d0bb7d4aa` |
| `1.2.1` | [`66b6b20c`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/commit/66b6b20c37bce1fc7641991f76b362e8b16b2aa7) (`2026-12-12`, C2PA signed) | 9 | `242,544` | `3cb071bc0050973eabe298e900e4c492471b50597feb67500110f1c1e118095a` |
