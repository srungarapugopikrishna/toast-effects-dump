# Dropped Duplicates — 7-day Quarantine

These files are byte-identical (verified by sha256) to a canonical copy
elsewhere in the dump. They were moved here instead of deleted so we can
recover if anything was missed.

**Hard-delete after:** 2026-05-24 (7 days from reorg).

See `docs/research/effects-dump-inventory/metadata/dedup.json` for the
sha256 evidence behind each duplicate group.

Subfolders:
- `arrow-dotted-line-animations/` — 17 files that duplicated parent
  `Arrow - 23.9MB/Arrow N.mp4`. Canonical lives at
  `02-arrows/animated-mp4/`.
- `paper-text-alphabets-A-N/` — 14 letter files (A.mp4 through N.mp4)
  that duplicated `Animated Letters Pack` content. Canonical lives at
  `03-kinetic-typography/alphabet/`. Only O.mp4 and P.mp4 from
  `paper text/alphabets/` were unique (now in
  `03-kinetic-typography/paper-style-extras/`).
- `backgrounds-2-dupes/` — 3 BG-2 files that duplicated BG-1 content.
  Canonical lives at `05-backgrounds-vj-loops/`. The unique
  `Copy of Background - 90s Pattern 1.mov` was moved into
  `05-backgrounds-vj-loops/90s-patterns/`.
