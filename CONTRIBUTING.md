# Contributing to the zephyr device package

Thanks for helping. This repository holds one phone's HakiOS device package. You do not need the
phone to make many useful changes: filling a missing clock offset, correcting a value from a
public source, or improving the notes helps.

> **Made with AI.** This project is built with AI coding agents and human direction. AI help is
> welcome, but say in the pull request what AI wrote and how you checked it.

## Quick start

1. Fork `uzbforce/hakios-device-zephyr` on GitHub.
2. Clone your fork and make a branch:

   ```sh
   git clone https://github.com/<you>/hakios-device-zephyr.git
   cd hakios-device-zephyr
   git checkout -b fix/panel-note
   ```

3. Get the kernel branch the package is tested with:

   ```sh
   git clone -b zephyr https://github.com/uzbforce/hxnu-mainline-kernel.git kernel
   ```

4. Make your change in `board.dts`, `soc.dtsi`, `NOTES.md` or the docs.
5. Run the checks:

   ```sh
   kernel/tools/device.py add --from .
   kernel/tools/boards.py check
   kernel/tools/boards.py status zephyr
   ```

   `boards.py check` must exit 0. `status` shows what the phone can turn on next; it is
   information, not a failure.

6. Commit, push your branch, and open a pull request against `uzbforce/hakios-device-zephyr`,
   branch `main`. Fill in the pull request template.

## What makes a good change

- **Name the source.** Every address or value you add needs a comment that says where it came
  from: the stock device tree (`vendor_boot` DTB / overlay), a Linux driver file, or a live
  capture with the command that produced it.
- **Keep the evidence honest.** Say what you checked. "Read from the Khaje base DTB" is a
  source; "probably right" is not. Mark drafts in `NOTES.md`.
- **One topic per commit.** For example: one missing clock offset, or one corrected note.
- **Stay in the package format.** Only `board.dts` and `soc.dtsi` are read by the build. Run
  `tools/boards.py check`; do not add keys it does not know.
- **Device data only.** Kernel code, loader code and tools belong in
  [`uzbforce/hxnu-mainline-kernel`](https://github.com/uzbforce/hxnu-mainline-kernel), branch
  `zephyr`. Workspace docs and capture tools belong in
  [`uzbforce/hakios-zephyr`](https://github.com/uzbforce/hakios-zephyr).

## What must never be committed

- Apple files: IPSW contents, `DeviceTree*.bin`, `identity.bin`, Apple system images.
- Vendor firmware and device-tree dumps: `*.dtb`, `*.dtbo`, `phone.dts`, `firmware/`, live
  captures, `fastboot getvar` output, phone logs.
- Personal data: serial numbers, MAC addresses, IMEI, keys.
- Build output, `__pycache__`, local editor files.

Values read from a vendor's device tree or driver (an address, a range, a panel name) are facts
and are fine, with the source named in a comment. The dumps themselves are not.

## Phone safety

If you test on a phone: RAM-only boots only (`fastboot boot`). Never `fastboot flash`, `erase`,
`-w`, `set_active`, format, or use `ufs_write=1` / the OpenCore `save` profile. A hung phone
comes back by holding Power for about 15 seconds. Record each phone run with the sheet in the
workspace `docs/TEST_MATRIX.md`, and never commit phone identifiers or logs.

## Pull requests

- Target branch: `main`.
- Keep the pull request small and focused.
- Tick the PR template boxes that apply. If a check did not run, say so.
- CI (`.github/workflows/check.yml`) brings the package into the kernel branch `zephyr` and
  runs `tools/device.py add` and `tools/boards.py check`. It must pass.
- By sending a change you agree that it is licensed under the repository's MIT licence
  (`LICENSE`).
