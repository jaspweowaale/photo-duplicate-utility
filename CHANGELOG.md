# Changelog

## v1.1.1 — 2026-12-22 (Windows and macOS)

- **Fix**: the Folder path and Move Duplicates destination fields now accept typed and pasted paths (local, mapped-drive, or UNC) — previously Browse… was the only way to fill them. Invalid input (e.g. a pasted link) is now rejected immediately with a message instead of failing later at scan/move time.

## v1.1.0 — 2026-12-22

- **Move Duplicates**: safely relocate redundant exact-duplicate copies to a folder you choose — all at once, as a hand-picked batch, or one photo at a time. Automatic or manual keeper selection, a choice of destination organisation (single folder or preserving the original folder structure, remembered for next time), collision-safe naming, a pre-flight integrity check, progress reporting, and full Undo. Every move is copy → re-verify → remove-original-only-on-match. Never permanent deletion.
- **Native macOS support** (Apple Silicon and Intel), alongside Windows — same features, same safety guarantees on both platforms. Public Preview on macOS; the Intel build is compiled and signed but not yet runtime-verified on real Intel hardware.
- **Suggested Photo Locations**: finds likely photo folders on your computer automatically at startup (Pictures, cloud-sync folders, memory cards, previously-used network shares, and more). Nothing is scanned until you confirm.
- A cloud-sync safety warning for Move Duplicates, shown before moving files into or out of a folder synced by OneDrive, Google Drive, Dropbox, or iCloud.
- Individual duplicate management directly on each photo card and in the comparison view (keep, select, or move a single photo), alongside the existing bulk review.
- Added a per-folder summary CSV export alongside the existing inventory and duplicate-list exports.
- A reliability pass making every file operation resilient to a stalled or dropped network/SMB connection.

## v1.0.0 — 2026-12-20

First public release.

- Scan local, external, and network folders for photos (recursive, with a per-folder option to disable that).
- Exact-duplicate detection via SHA-256 content hashing, with a local cache.
- EXIF metadata: dimensions, capture/digitized date, camera, orientation, exposure, GPS where present.
- Sortable/filterable inventory; analytics (format/resolution/capture-year distribution, per-folder breakdown, duplicate counts and recoverable storage).
- Side-by-side duplicate comparison with zoom and full metadata.
- CSV export of the inventory or duplicate list.

This release was read-only: it never deleted, moved, or modified a photo file. Duplicate management (reviewing and moving redundant copies, with safeguards) was planned for a future release — delivered in v1.1.0 above.
