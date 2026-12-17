# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The Kenwood DDX57 guide uses major.minor.patch numbering independent of receiver firmware.

## Contents navigation - 2026-12-17

### Fixed

- Kept the link to page 10 with the other contents entries in the cover’s text and tag order.

## 1.2.2 field corrections - 2026-12-16

### Changed

- Clarified where to check USB requirements, when to stay in the same fish session and which versions to photograph before updating.
- Replaced the writing lines on pages 2 and 8 with guidance on identifying the model and matching the APP and MCU. Kept all four preparation checks and three post-update tests as instructions.
- Added Kenwood’s precautions about a hot USB drive, receiver controls and settings that may reset.

### Fixed

- Aligned the cover’s time allowance with page 7. Reserved about five minutes for the two writes and extra time for reboots and verification.
- Clarified how to handle an older MCU suffix and how to recognize a completed row A update.
- Tested the extraction, copy and comparison examples with dummy files, including an existing destination and a changed byte. No firmware or receiver was involved.

## Expanded guide 1.2.2 - 2026-12-16

### Added

- Expanded the [guide](ddx57-firmware-update-guide.pdf) from nine pages to ten, keeping the [ten update steps on page 7](ddx57-firmware-update-guide.pdf#page=7).
- Added [three worked results](ddx57-firmware-update-guide.pdf#page=10) and a list of details to record for Kenwood support.
- Linked the receiver manual, direct USB connection requirements and drive checks.

### Changed

- Distinguished the 16 June release for both models from the 5 November firmware index.
- Clarified that `K6` came from the example receiver. Kenwood specifies the MCU suffix.
- Clarified that row A can keep its MCU version. Both rows still require the target APP. A matching MCU alone is insufficient.
- Specified when to check engine and receiver power before inserting the drive. Warned against interrupting an update that exceeds the time estimate.

## 1.2.2 - 2026-12-15

### Added

- Added checks for imported receivers and ambiguous MCU suffixes. US support listings alone cannot establish the market of sale.
- Restored the example SDK value, the phone disconnection reminder and the instruction to photograph both results.
- Added an exhaust warning to the cover and allowed about ten minutes for both updates, reboots and checks.

### Changed

- Directed readers to Kenwood for mismatches before retrying. Both rows follow the full procedure.
- Repeated the Linux mount check before comparison and clarified device names, partial copies and empty files.
- Set the PDF to open with bookmarks and updated the verification command.

### Removed

- Omitted the Content Credentials of the [12 December original](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/66b6b20c37bce1fc7641991f76b362e8b16b2aa7/ddx57-firmware-update-guide.pdf). The revised PDF is unsigned.

### Fixed

- Replaced overlapping contents links with one named link per row.

## 1.2.1 - 2026-12-12

### Changed

- Required Linux users to wait for udev and check for three nonempty regular files.
- Explained how to select the MCU row and when to question a changed row A suffix.
- Distinguished file size in bytes from allocated space on macOS and Windows. Matching sizes alone cannot prove identical contents.

### Fixed

- Stopped the fish check at the first failed comparison. Reserved the final success message for three matching files and a successful directory listing.

## 1.2.0 - 2026-12-12

### Added

- Added model, APP and MCU checks before download. Identified earlier screen values as examples.
- Added outdoor parking and carbon monoxide precautions.
- Added linked contents, source links and space to record both sets of versions.

### Changed

- Presented all ten steps together, including both reboots and the two points when the drive can be removed.
- Distinguished a brief blank screen from Kenwood’s guidance for a continuously blank display lasting more than five minutes.
- Separated the software agreement and publisher verification from checks for archive damage.
- Required a fresh extraction directory, a mounted FAT32 volume reported as `vfat`, overwrite protection, file comparisons and safe ejection on Linux.
- Added filename extension checks on macOS and Windows and separated Kenwood’s USB requirements from optional formatting choices.

### Removed

- Removed unsupported instructions to retry a single update stage.

### Fixed

- Replaced the blanket Windows FAT32 size limit with platform-specific guidance.
- Restored the full CC BY 4.0 license, including Section 6 numbering, both considerations links and the CC0 notice.

## 1.1.0 - 2026-12-03

### Changed

- Expanded the guide from seven to nine pages and grouped preparation, in-car updates and troubleshooting into three parts.
- Moved the checklist ahead of the procedure and highlighted Kenwood’s USB restrictions.
- Labeled the APP and MCU stages in Figure 1 and added the update table to the cover.
- Rebuilt the guide as a tagged PDF with bookmarks, document language and a PDF/UA-1 identifier.

## 1.0.3 - 2026-11-21

### Changed

- Added Kenwood’s listed size of 48.5 MB to the download check and displayed both version strings in monospace.

## 1.0.2 - 2026-11-21

### Added

- Added the download confirmation page, archive file list check and required Linux tools.
- Cited manual B5H-0358-23 for SETUP and added partitioning references for macOS and Windows.

### Removed

- Removed the obsolete `DDX5707S_09.zip` listing.

### Fixed

- Replaced the suggestion to try USB 3 with Kenwood’s USB 2.0 requirement.
- Matched Kenwood’s APP notation and warning that an update error can leave the receiver unusable.
- Corrected the update timeline and the transition from step 4 to step 5.

## 1.0.1 - 2026-10-29

### Added

- Documented the `210521_1A` and `210521_1B` variants. An unchanged MCU after success never justifies skipping the MCU step.
- Added the incomplete result with APP `220124` and MCU `240525_1E`.

### Fixed

- Corrected the README inventory and checksum. The original distribution contained a PDF only, despite the DOCX listing.
- Clarified the reboot diagram, marked inferred layer roles and linked the USB and Disk Utility sources.

## 1.0.0 - 2026-10-04

The original notes reported a source check on 2026-10-03. The archived files do not independently confirm earlier review dates.

### Added

- Published the seven-page CC BY 4.0 guide to `DDX5707S_10.zip` for DDX5707S and DDX57S receivers.
- Covered eligibility, download, USB preparation, both update stages and verification of APP `260402` and the applicable MCU result.
- Included four figures, two checklists, an outcome table and troubleshooting advice.
