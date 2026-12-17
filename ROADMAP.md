# Prepper Command Drive — Roadmap

A bootable emergency carry drive for Prepper Command Desk. See
[README.md](README.md) for what it is and how to build one.

This file tracks current state and open work only. This project started
life as "Undercroft Pocket," built inside Citadel OS's own repo before
being extracted into this standalone project (late 2026) — full history
of that lives in git log and in Citadel OS's own ROADMAP, not duplicated
here.

**Known, accepted naming risk**: a web-search trademark screen found a real
product, "Prepper Disk" (Stable Ground Technology, LLC), close to this
name in both wording (disk/drive are near-synonyms) and actual function
(a preloaded offline-reference device broadcasting its own WiFi). Frank's
own call: proceed anyway -- the full three-word name is still distinct,
and this is a hobby project, not a commercial venture chasing enforcement.
Not re-litigated here if it comes up again.

## How this relates to Citadel OS

The actual ISO build runs through Citadel OS's own `sandbox/build-iso.sh`
(the same proven live-build + squashfs + Xfce pipeline Citadel OS uses for
its regular installer) — this repo doesn't duplicate that pipeline. A
small, self-contained section of that script only activates when this
repo's own `build-assets/` directory is mounted in at build time; without
it, Citadel OS builds exactly as if this project didn't exist. This repo
owns the product itself: the real asset set, `make-pocket-usb.sh`, and
this documentation.

## Current state

- **Live-boot mode proven working**: boots to a stable desktop with zero
  disk writes to the host machine; a separate, clearly labeled GRUB entry
  exists for an explicit install instead.
- **Default module set decided and built**: WayStation, Baneward,
  Knowledge Base (10 curated `.zim` archives), Off-Grid AI, Notes, Muster,
  Audio/Whisper — see README for why each one is in or out.
- **First-boot provisioning works**: loads pre-bundled Docker images, writes
  a fresh per-session `.env` (never ships the home system's own real
  secrets), starts the stack automatically.
- **Real, measured persistence sizing**: 1TB+ recommended; the full module
  set under Docker's `vfs` storage driver needs ~150GB of headroom,
  measured directly, not estimated.

## Open work

- **The embedded Prepper Command Desk snapshot is stale.** `build-assets/
  prepper-command-desk-repo-STALE-snapshot/` is a frozen copy from before
  the Fortress-Command-to-Prepper-Command-Desk rename — still has the old
  filenames and branding baked in. Needs a real refresh from the current
  live install before the next drive actually gets built; not done yet,
  named clearly rather than silently left stale.
- **Sync-back-home has no protocol for Baneward or Prepper Command Desk's
  own data.** WayStation's own WSP/1 sync transports already handle this
  for its half (messages, map markers) once any reachability exists back
  to a trusted home station. Baneward and Prepper Command Desk have no
  equivalent reconciliation protocol between two separate instances yet —
  real design work, not reuse of something that already exists.
- **Real hardware persistence testing was done against a 1TB drive once**;
  worth re-confirming after the module-set/asset changes above once the
  stale snapshot is refreshed.
- **Internal path naming still says "pocket" in a few places** (the
  `/pocket-assets` mount point, the in-drive `pocket-data/` directory) —
  harmless, invisible to anyone actually using the drive, not yet renamed
  for full consistency with the rest of the project.

## Contributing

Issues and pull requests welcome. This is a hobby project, not a
commercial product. The real logic to look at first: `make-pocket-usb.sh`
(this repo) and the `DRIVE_ASSETS`-gated section of Citadel OS's own
`sandbox/build-iso.sh` (search for "Prepper Command Drive" in that file).
