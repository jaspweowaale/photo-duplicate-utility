# Changelog

## v1.0.0 — 2026-12-20

First public release.

- Scan local, external, and network folders for photos (recursive, with a per-folder option to disable that).
- Exact-duplicate detection via SHA-256 content hashing, with a local cache.
- EXIF metadata: dimensions, capture/digitized date, camera, orientation, exposure, GPS where present.
- Sortable/filterable inventory; analytics (format/resolution/capture-year distribution, per-folder breakdown, duplicate counts and recoverable storage).
- Side-by-side duplicate comparison with zoom and full metadata.
- CSV export of the inventory or duplicate list.

This release is read-only: it never deletes, moves, or modifies a photo file. Duplicate management (reviewing and moving redundant copies, with safeguards) is planned for a future release.
