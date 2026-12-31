## What changes

<!-- What values or notes change and why. Name the files. -->

## Source of the values

<!-- For each new or changed value: stock DTB, Linux driver file, live phone capture command,
     or a doc. Say what is verified and what is still a draft. -->

## Built with AI?

- [ ] Yes, AI helped write this change. What it wrote:
- [ ] No

## How it was verified

- [ ] `kernel/tools/device.py add --from .` ran against `uzbforce/hxnu-mainline-kernel` branch `zephyr`
- [ ] `kernel/tools/boards.py check` passes
- [ ] `kernel/tools/boards.py status zephyr` was read
- [ ] Seen on the phone (say which boot args and what the log showed) — or: not tested on a phone

## Checklist

- [ ] Target branch is `main`
- [ ] No Apple files, vendor firmware, `*.dtb`/`*.dtbo`, `phone.dts`, live dumps, serials, MAC, IMEI or logs
- [ ] New values have their source in a comment
- [ ] Draft values are marked as draft in `NOTES.md`
- [ ] One topic per commit; commit says what was verified and what was not
