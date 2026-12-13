Changes for kenwood-ddx57-firmware-update-guide
===============================================

Newest first. Versioning is MAJOR.MINOR.PATCH.

1.2.1 - 2026-12-12
------------------

- Stop the fish verification block on the first failed comparison.
  Require one final success message after all three comparisons and
  the directory listing succeed.
- Wait for udev before reading disk details. Check for three nonempty
  regular files and exclude the dot and dot-dot directory entries.
- Clarify which MCU row to use and what to do if a row A suffix changes.
- Compare file sizes in bytes on macOS and Windows. Distinguish file
  length from allocated disk space and explain the limit of size checks.
- Update the command references, README and PDF checksum.

1.2.0 - 2026-12-12
------------------

- Check the exact model, APP pattern and both supported MCU rows before
  downloading. Treat earlier screen values as a worked example.
- Show all ten Kenwood steps together with both reboots and the two
  permitted drive removals in the normal procedure.
- Separate a brief blank screen from Kenwood’s guidance for no display
  lasting more than five minutes. Remove unsupported phase retries.
- Add outdoor parking and carbon monoxide precautions.
- Distinguish Kenwood’s USB requirements from optional formatting choices.
  Replace the blanket Windows FAT32 limit with current platform guidance.
- Use a fresh extraction directory, check the mountpoint, refuse overwrites,
  compare each file and eject safely in fish. Expand macOS and Windows steps.
- Separate archive consistency checks from publisher authentication.
  Direct readers to the software agreement before the download.
- Rebuild the nine-page Letter PDF with a linked contents page, bookmarks,
  source links and space for the actual before and after values.
- Show filename extensions on macOS and Windows before checking names.
- Require both vfat and FAT32 before copying on Linux.
- Update README navigation, attribution and PDF verification.
- Restore the complete CC BY 4.0 text, including Section 6 numbering,
  the two considerations links and the CC0 notice for the license text.

Historical notes
----------------

The entries below preserve earlier release descriptions. Use the current
guide for instructions. Older references to an APP-only result describe
the displayed versions and do not authorize skipping the MCU step.
The original file list did not include a DOCX. The initial README listing
was corrected in the next commit. Earlier source-check dates are historical
reports and cannot be independently reconstructed from these files.

1.1.0 - 2026-12-03
------------------

  - pdf: new cover: a full-bleed navy title page with the update table,
    four key facts (package, USB drive, time on the unit, engine) and the
    contents in three parts
  - pdf: group the sections into three parts (Prepare, Update in the car,
    Troubleshoot and follow up), each opening with a short summary and its
    own contents
  - pdf: move the pre-flight checklist from section 10 to section 6, ahead
    of the update procedure; sections 6 to 9 become 7 to 10, and the other
    variant note and the outcome table point to the new numbers
  - pdf: put Kenwood's rule against other USB specifications ahead of the
    requirements table
  - pdf: restyle the figures, callouts, steps and checklists to match the
    cover; Figure 1 tags the APP and MCU layers with the phase that
    rewrites each
  - pdf: the running head names the part; the version moves to the footer
    with the source check date and the page number
  - pdf: rebuild with WeasyPrint as a tagged PDF with a PDF/UA-1
    identifier, document language and bookmarks; Inter replaces
    Liberation Sans and DejaVu Sans, code stays in DejaVu Sans Mono;
    9 pages, was 7
  - readme: version, checksum, page count, section order


1.0.3 - 2026-11-21
------------------

  - pdf: show Kenwood's MCU string in monospace in Verify, as the APP one
    already is
  - pdf: note Kenwood's listed size, 48.5 MB, beside ls -l in the download
    check
  - pdf: set the subtitle on two balanced lines instead of leaving
    "Windows" alone on the second
  - readme: version and checksum


1.0.2 - 2026-11-21
------------------

  - pdf: replace the note that suggested trying a USB 3 stick first with
    Kenwood's rule that other USB specifications cannot update
  - pdf: add the confirmation page that Agree (Download) opens, and have
    step 4 compare the archive's file list rather than expect three files
  - pdf: word the security row as Kenwood does (security function) and
    spell out "confirmation page" in the USB rows
  - pdf: name the Linux tools the commands need, with the pacman line
    that installs them
  - pdf: name the volume KWUPDATE in the macOS and Windows rows; cite
    Apple's partition schemes page for Master Boot Record and Microsoft
    Learn for the 32 GB FAT32 limit
  - pdf: drop the DDX5707S_09.zip name and size, which Kenwood no longer
    lists
  - pdf: show the APP target in Kenwood's notation, like the MCU one, and
    say in Verify what Kenwood prints
  - pdf: name the SETUP screen as the instruction manual does, without the
    unverified gear shape, and cite the manual (B5H-0358-23)
  - pdf, readme: word the unusable-receiver warning as Kenwood does: an
    error during the update
  - pdf: re-check every web source on 2026-11-21; the support index row
    keeps its 2026-10-03 reading
  - pdf: Figure 2 marks the update window rather than the car; Figure 4's
    step 4 arrow now lands on step 5
  - pdf: regenerate the whole file: one font subset per face, bullets and
    checklist text in the body face, code shading within the margins
  - readme: version, checksum, APP target notation, Apple page title,
    support index read date, four new sources


1.0.1 - 2026-10-29
------------------

  - readme: refresh the PDF checksum; drop the DOCX one, as only the PDF
    ships; name the MCU 210521_1A/1B variant
  - pdf: print the version in the page header, date the document metadata,
    and cite the Software Information photo without its file name
  - pdf: drop the unused, unembedded Helvetica resource
  - pdf: name Kenwood's second DDX5707S/DDX57S row (MCU 210521_1A/1B, APP
    only) and add the APP 220124 + MCU 240525_1E outcome
  - pdf: label Figure 2's reboot slot, fit Figure 3's title in its box, and
    mark Figure 1's layer roles as inferred
  - pdf: cite the confirmation page for the USB rows, print Kenwood's
    wildcards, and link the source URLs, breaking long ones at / or &
  - readme, pdf: link Apple's Disk Utility page without the Latin America
    locale and the macOS 10.15 edition
  - changelog: kernel.org layout


1.0.0 - 2026-10-04
------------------

  - guide: initial release for Kenwood DDX5707S_10.zip (APP 260402,
    MCU 240525_1E)
  - guide: eligibility, requirements, download, USB prep, two-phase
    procedure
  - guide: verify step with outcome table, troubleshooting, two checklists
  - guide: every factual line verified against kenwood.com on 2026-10-03
  - guide: inferences and assumptions labeled as such in the text
  - pdf: 7 pages, Letter, four figures (layers, timeline, USB state, flow)
  - docx: editable copy of the same content
  - license: CC BY 4.0 (LICENSE at the repo root)
