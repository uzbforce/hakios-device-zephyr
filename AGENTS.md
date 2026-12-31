# AGENTS.md — instructions for AI sessions in this repository

> **Made with AI.** This project is built with AI coding agents and human direction. Say in every
> commit and PR what you verified and what you did not. Never present a guess as a fact.

Read `README.md`, `NOTES.md` and `CONTRIBUTING.md` first.

## What this repository is

The HakiOS device package for the Xiaomi Redmi Note 17 4G (`zephyr` / `p19a`, SoC SM6225
"khaje", Adreno 610 v2). It holds only the phone's data and notes: `board.dts`, `soc.dtsi`,
`NOTES.md`. The kernel, loader and drivers are in
[`uzbforce/hxnu-mainline-kernel`](https://github.com/uzbforce/hxnu-mainline-kernel), branch
`zephyr`. The workspace docs are in
[`uzbforce/hakios-zephyr`](https://github.com/uzbforce/hakios-zephyr).

## Hard rules

1. **Phone safety.** Only RAM boots (`fastboot boot`). Never `fastboot flash`, `erase`, `-w`,
   `set_active`, format, or use `ufs_write=1` or the OpenCore `save` profile unless the user asks
   for that exact change. A hung phone comes back with Power held ~15 s.
2. **No leaking.** Never commit or publish Apple files (IPSW content, `DeviceTree*.bin`,
   `identity.bin`), vendor firmware, `*.dtb`/`*.dtbo`, `phone.dts`, live device-tree dumps,
   `fastboot getvar` output, serial numbers, MAC addresses, IMEI or phone logs. Values read from
   those sources are fine when the source is named in a comment.
3. **Evidence.** Keep the evidence tags in `NOTES.md` and the workspace docs: `[DTB]` stock
   device tree, `[DOC]` docs or other ports, `[LIVE]` seen on the phone. Never turn a guess into a
   fact. Mark every draft value as draft.
4. **One topic per change.** Edit existing files before creating new ones. Do not rewrite the
   package format or add tool-specific fields that `tools/boards.py check` does not know.
5. **Keep it portable.** Device values belong here, not in driver code in the kernel repository.
   Do not copy kernel source or tools into this repository.

## Save every successful update

After a change builds and passes its checks (`tools/device.py add --from <checkout>` and
`tools/boards.py check` with the kernel branch `zephyr`; CI runs the same check):

- **If your GitHub account owns this repository** (has push access): commit the change and push
  it to `main` (or to the branch you work on).
- **If your account does not own this repository** (you work from a fork): commit the change on a
  branch in your fork, push that branch, and open a pull request to
  `uzbforce/hakios-device-zephyr`, branch `main`.

Also:

- Never push to another person's branch or to an upstream you do not own.
- One topic per commit. The subject says what changed; the body says why and how it was verified.
- End AI-written commits with the AI co-author footer, and tick the AI question in the PR
  template.
- Do not commit build output, logs, `__pycache__` or vendor files.

## Checks

From a checkout of the kernel branch `zephyr` (with this package as the source):

```sh
tools/device.py add --from <path-to-this-repo>
tools/boards.py check
tools/boards.py status zephyr
tools/boards.py doctor zephyr
```

`boards.py check` must pass (exit 0). `status` and `doctor` say what is missing next. CI runs
the same check on every push and pull request through `.github/workflows/check.yml`.

## Work style

- Keep answers short, in simple English (ASD-STE100), in the user's language.
- Say "builds", "passes the host check", "seen on the phone" or "not checked" exactly.
- After a meaningful result, update `NOTES.md` with the date, command, log and outcome.
- When the phone is not available, work on values with a named source, notes and checks.
