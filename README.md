# HakiOS device package — Xiaomi Redmi Note 17 4G (`zephyr` / `p19a`)

> **Made with AI.** This project is built with AI coding agents, with human direction and testing
> on the phone. AI writes most of the code, documentation and commits. A person reviews the work
> and runs the phone tests. Do not trust a claim until a build, a test or a phone log shows it.

| | |
| --- | --- |
| Device | Xiaomi Redmi Note 17 4G (`p19a`, `p19al` without NFC; `p19ae`/`p19ap` with NFC) |
| SoC | Qualcomm SM6225-AF, code name **khaje** (marketed "Snapdragon 6s 4G Gen 2"; `ro.board.platform=bengal` is misleading) |
| Package | `zephyr` (`name = "zephyr"`, `soc = "sm6225"`) |
| Kernel | [`uzbforce/hxnu-mainline-kernel`](https://github.com/uzbforce/hxnu-mainline-kernel), branch `zephyr` |
| Workspace | [`uzbforce/hakios-zephyr`](https://github.com/uzbforce/hakios-zephyr) |
| State | **In use for RAM boots.** The phone boots this package with the `zephyr` kernel to the OpenCore menu and shell on one Cortex-A73; touch is enabled in the normal image (`touchscreen=1`). Board data was checked against the live phone on 2026-12-31 and touch was verified on 2027-01-01. |

## What this repository is

This is the **device package** for a native HakiOS (XNU + Darwin) port to the Redmi Note 17 4G.
It holds only the data and notes for this one phone. The kernel, loader, drivers and boot tools
are in the kernel repository; nothing of them is copied here.

The package is read by the HakiOS kernel tools (`tools/device.py`, `tools/boards.py`). The kernel
build uses it to make one board table and one loader table, and the loader picks the `zephyr` row
at boot by the phone's name.

## Current state (2027-01-01)

Verified on the phone with RAM-only `fastboot boot`:

- The loader starts the kernel on the first Cortex-A73 (core 4, MPIDR `0x100`) with 16K pages.
- The kernel reaches XNU, loads `/sbin/launchd`, shows the OpenCore boot menu, runs `startup.sh`
  and reaches the console shell prompt `#`.
- The loader log comes back through the `rawdump` partition; auto-return to Android works.
- USB OTG host works with boot arg `otg=3`: an OTG keyboard types at the shell and a USB mouse
  moves the pointer and clicks.
- USB device mode works with boot arg `usb=2` (test boot; never together with `otg`): CDC-ECM
  `ue0` at 192.168.7.2/24, live console over UDP to 192.168.7.1:5140, raw console shell on TCP
  2323. Host helper: workspace `workbench/usbdebug.sh`. This is not the Android ADB protocol.
- Live capture (2026-12-31) confirmed the active panel `p19a_38_0e_0a_mp` (1080x2396 @120/90/60),
  FocalTech FT3683G touch on SPI SE2, Adreno 610 v2, 4 GB RAM, and the drafted keys and framebuffer.
- `features = "cpufreq-epss", "buttons-pmic", "touch-ft3683g"`: test boot with
  `cpufreq=1 buttons=1` moved the core group from row 4 to 6 (1900 MHz, loop 34 -> 49) and read
  the PM6125 power/volume keys.
- `touch-ft3683g` works with `touchscreen=1` (now in the normal boot args): the driver powers
  GPIO111 (IOVDD) and GPIO35 (AVDD), configures GENI SPI SE2 at 9.6 MHz, reads FT3683G ID
  `0x5572` firmware `0x33`, and posts touches to `/dev/hakios-touch`. The final RAM test boot
  decoded five touch-down events with no rejected reports; the shell's `input` command reads
  that device.
- Thermal works with `thermal=1` and `thermal=2`: `thermal=1` read TSENS hottest `30.7–31.1 C`,
  matching Android's hottest zone `cpu-1-3` (`31.1 C`) just before the test. A `thermal=2` test
  with `cpufreq=1 th_trip=250 th_clear=200` raised group 0 row 4 -> 6 (1900 MHz), held back rows
  5 -> 4 -> 3 (3 of 3) and restored rows 6 0 at run end. The board `thermal { floor-mhz = <1000 1100>; }`
  is in `board.dts`; normal boot args keep `thermal=0`.
- `backlight { type = "dcs" }` works with boot args `backlight=1` (read-only probe of DSI 0x5e94000,
  version 2.4) and `backlight=2` (sent brightness commands and restored 265 on run end; the
  visible brightness change was not checked). Clocks are in `soc.dtsi`; SM6225 has no MDSS GDSC,
  so `dispcc-mdss-gdscr = <0x0>` and the kernel skips that check when it is 0.
- UFS native reads work with `ufs=2 ufs_native=1 ufs_native_check=1`: the kernel's own UFS
  driver reads through the loader and compares every byte against the loader's UFS path. A RAM
  test boot checked 37 spans, 481,501,184 bytes with 0 `NOT THE SAME` and 0 failed reads; the
  native driver did 1,854 reads with 0 errors. The fixes map UEFI's command descriptor page and
  give the loader's live log read-back its own buffer. Normal boot args keep UFS off.
- GPU Adreno 610 v2 bring-up works with `gpu=1` and the phone's firmware (`a610_zap.mdt`,
  `a610_zap.b02`, `a630_sqe.fw`) in the RAM disk's `/fw/`: `powered: RBBM_STATUS 0x1, gfx3d
  300 MHz`, zap shader loaded through TrustZone, SMMU stage-1 translations, CP `ME_INIT`,
  `SET_SECURE_MODE 0` and fence word `0xa6100001` written through the SMMU, then the GPU is
  stopped again (`logs/gpu-a610-run5-raw.txt`). No Metal/window acceleration yet.

Not verified or not done yet (see the workspace `docs/PORTING_STATUS.md` gap register):

- The GPU driver only runs the bring-up self-test and stops the GPU again; Metal/window
  acceleration is not implemented. No native drivers yet for radio, audio, camera, sensors or
  modem. Fingerprint variant and sensor details are still open. Real ADB protocol / `adbd` is not
  implemented.

## Contents

| Path | What it is |
| --- | --- |
| `board.dts` | What this phone has and where: panel, buttons, mic, loader framebuffer and boot args |
| `soc.dtsi` | Where the SM6225 blocks are (GIC, UFS, clocks, display, pins, SPMI, TSENS, cpufreq, platform) |
| `NOTES.md` | Working notes: where every value came from, phone results, open questions |
| `BUILDING.md` | How the kernel tools build and run a phone package |
| `CONTRIBUTING.md` | How to send a fix or a new value as a pull request |
| `AGENTS.md` | Rules for AI sessions, including when to commit and push or open a pull request |
| `LICENSE` | MIT licence |
| `.github/workflows/check.yml` | CI: brings the package into the kernel branch and validates it |

## How to use it

In a checkout of the kernel branch `zephyr`:

```sh
# Bring this package in (from GitHub or from a local checkout)
tools/device.py add --from https://github.com/uzbforce/hakios-device-zephyr.git
# or: tools/device.py add --from ../hakios-zephyr/ports/hakios-device-zephyr

tools/boards.py check          # validate every board and SoC file
tools/boards.py status zephyr  # what the phone can turn on next
```

After an edit in a local checkout, `tools/device.py update zephyr` copies it again and validates
it. When the package is brought in from GitHub, `tools/device.py add` leaves vendor files and
device-tree dumps behind; see `BUILDING.md` and the kernel's `Documentation/porting.md`.

## How to contribute

You do not need this phone to help. Good contributions:

- Fill a value that is marked `TO FILL IN` in `soc.dtsi` or `board.dts`, with its source named in
  a comment (vendor device tree, Linux driver, or a live phone capture).
- Correct a value that is wrong on the live phone, and say how you checked it.
- Add a note to `NOTES.md` or improve this README.
- Report an issue with the checks or the kernel tools.

Steps:

1. Fork this repository and create a branch from `main`.
2. Edit `board.dts`, `soc.dtsi`, `NOTES.md` or the docs.
3. Test it with the kernel branch `zephyr`:

   ```sh
   tools/device.py add --from <path-to-your-checkout>
   tools/boards.py check
   ```

4. Commit with one topic per commit. Say what you verified and what you did not.
5. Open a pull request to `uzbforce/hakios-device-zephyr`, branch `main`. Fill in the PR
   template. If AI helped write the change, say so.

Never commit Apple files, vendor firmware, `*.dtb`/`*.dtbo`, `phone.dts`, live device-tree dumps,
serial numbers, MAC addresses, IMEI, `fastboot getvar` output or phone logs. The package holds
addresses and values read from those sources, with the source named in a comment — not the dumps
themselves.

Read `CONTRIBUTING.md` for the full rules and `AGENTS.md` for the rules that apply to AI sessions.

## Related repositories

| Repository | What it holds |
| --- | --- |
| [`uzbforce/hakios-zephyr`](https://github.com/uzbforce/hakios-zephyr) | Workspace: porting status, plan, hardware inventory, test matrix, capture tools, this package as a submodule |
| [`uzbforce/hxnu-mainline-kernel`](https://github.com/uzbforce/hxnu-mainline-kernel/tree/zephyr) | Kernel fork, branch `zephyr`: loader, kernel, OpenCore/OpenDuet, USB host driver, ARMv8.0 changes |
| [`oosexgang/hxnu-mainline-kernel`](https://github.com/oosexgang/hxnu-mainline-kernel) | Upstream HakiOS kernel (new rewritten layout; the `zephyr` branch is based on the older `af2c2899` base) |

## Licence

MIT. See `LICENSE`. The package format and tools come from the HakiOS project (MIT for
`tools/`, `arch/arm64/boot/dts/` and docs; see the kernel's `NOTICE.md`).
