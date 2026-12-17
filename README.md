# Prepper Command Drive

**A bootable emergency carry drive for Prepper Command Desk.** Plug it into
any machine you don't own — a neighbor's laptop, a library computer, a
borrowed desktop — and it boots a real, working desktop with a scaled-down
copy of [Prepper Command Desk](https://github.com/frankprobst5-stack/Prepper-Command-Desk)
already running. Touches nothing on the host's own disk unless you
explicitly choose to install.

<p align="center">
  <img src="screenshots/desktop.png" alt="Prepper Command Drive's live desktop" width="700">
</p>

## What it actually is

A real USB drive, built from two things: a bootable live image (Debian +
Xfce, the same proven pipeline [Citadel OS](https://github.com/frankprobst5-stack)
uses for its own installer) and a persistence partition carved out of
whatever free space is left on the stick, so anything captured on a
borrowed machine survives a reboot of the same drive.

**Boot mode, not an install.** The default boot goes straight to a running
desktop — nothing on the host machine's own disk is touched. A second,
clearly separate GRUB entry exists if you ever want to actually install
instead.

**A deliberately small module set, not everything.** The full Prepper
Command Desk stack is 200GB+ once you count every optional library and
every family's own data — not appropriate to carry on a drive anyone
nearby might plug into. What's actually on it: WayStation (comms), Baneward
(wild plant ID), Knowledge Base (10 curated offline encyclopedia archives —
medicine, water treatment, food prep, iFixit, Ready.gov), Off-Grid AI
(Ollama), Notes, Muster (the phone-facing mobile-ops interface anyone
nearby can connect to), and Audio/Whisper transcription. Left off on
purpose: the full education library, family photos, anything that needs
camera/monitoring hardware that doesn't travel, and anything that would
only ever be a stale snapshot from whenever the drive was last synced.

<p align="center">
  <img src="screenshots/services.png" alt="Prepper Command Drive's running services" width="700">
</p>

## Building one

This isn't a from-scratch build pipeline — it reuses Citadel OS's own real,
proven live-build process, with this repo's own assets mounted in to
produce the drive variant instead of the normal installer:

1. Stage the real assets this repo's own build needs under `build-assets/`
   (not tracked in this repo — these are large binary files provisioned
   locally, not committed): a curated set of `.zim` encyclopedia archives,
   an Ollama model, the Whisper model, pre-exported Docker image tars
   (ollama, kiwix-serve, prepper-whisper), the WayStation and Baneward
   `.deb` releases, Baneward's own core database, and a current copy of
   Prepper Command Desk's own repo content.
2. Run Citadel OS's `sandbox/build-iso.sh` with `build-assets/` mounted at
   `/pocket-assets` inside the build container — see that script's own
   header for the exact `docker run` invocation. Mounting that path is
   what switches the build from a normal Citadel OS installer into this
   drive's own image.
3. Once you have a built ISO, run `make-pocket-usb.sh` against it to write
   the real bootable drive with its persistence partition:
   ```bash
   sudo ./make-pocket-usb.sh /dev/sdX path/to/citadel-os.iso
   ```
   **This destroys everything currently on the target device** — it
   confirms the real device size and asks before doing anything.

Recommended target drive: 1TB+ USB 3.2 (verified against real measured
usage — the full module set under Docker's `vfs` storage driver needs
roughly 150GB of persistence headroom; a smaller, trimmed module set is a
legitimate choice for a smaller drive too).

## License

GNU General Public License v3.0 or later. See [LICENSE](LICENSE). Covers
this repo's own scripts only — the bundled container services, Prepper
Command Desk's own code, and WayStation/Baneward each keep their own
licenses.
