# zephyr port notes (working file)

Repository: https://github.com/uzbforce/hakios-device-zephyr — contributions and rules are in
`CONTRIBUTING.md` and `AGENTS.md`. Everything here is **draft** until the live phone says the same.
Last changed: 2026-12-31.

## Where the draft DTS came from

```
firmware-extract/hyperos4/vendor_boot-dtb-07.dtb   # Khaje SoC base tree, msm-id 0x206, board-id 0
firmware-extract/hyperos4/dtbo-21.dtb              # one p19a overlay (msm-id 0x206, board-id 0x10022)
  fdtoverlay -i vendor_boot-dtb-07.dtb -o merged-draft.dtb dtbo-21.dtb
  dtc -I dtb -O dts -o merged-draft.dts merged-draft.dtb
  tools/boards.py new zephyr --soc sm6225 --dts merged-draft.dts \
      --panel qcom,mdss_dsi_p19a_38_0e_0a_new_p10_video_dphy
```

`dtbo-21` was chosen only because it carries a p19a panel; **it may not be this phone's overlay**.
The live FDT from `/sys/firmware/fdt` (see `workbench/capture_device.sh`) is the authority. Merge
whatever overlay the phone actually uses, then re-run `boards.py new --panel <live panel>` and
`tools/boards.py compare zephyr --dts live.dts`.

## Facts known from the stock trees (HyperOS 4.0.4.0.XBUMIXM)

- CPUs: `cpu@0..3` capacity 0x400, domain 0 (Cortex-A53, MPIDR 0x0..0x3); `cpu@100..103`
  capacity 0x666, domain 1 (Cortex-A73, MPIDR 0x100..0x103); PSCI 1.0 via SMC.
- GICv3: dist 0x0f200000, redist 0x0f300000. UFS host: 0x04804000. GCC 0x01400000,
  DISPCC 0x05f00000, GPUCC 0x05090000 (confirm), TSENS TM 0x04411000.
- cpufreq-hw: `block = "osm"`, domains at 0x0f521000 and 0x0f523000 (4 + 4 cores).
- DSI0 0x05e94000, MDP intf1 0x05e6b800. Panels (p19a, dtbo-21):
  - `qcom,mdss_dsi_p19a_38_0e_0a_new_p10|p11|p20_video_dphy`, `_mp_`, base: 1080x2396 @120 Hz,
    `dsi_video_mode`, DCS brightness 5..4095 (init 265), 4-lane.
  - `qcom,mdss_dsi_p19a_41_02_0b_video_dphy`: 1080x2392 @120 Hz, "nt36532 COST" panel.
  - Other panels in the shared overlay (sim 640x480, nt36672e, td4330 1080x2280) belong to other
    phones and must be ignored.
- GPU: `qcom,kgsl-3d0@5900000`, chipid 0x6010001, model "Adreno610v2", reg 0x5900000 (+0x90000) and
  0x5961000 (+0x800, `cx_dbgc`); kgsl-smmu at 0x59a0000; apps-smmu 0xc600000. There is no GMU node,
  no cx_misc/rscc: it is the older A6xx layout, not the A660/GMU layout of the current `gpu-a660`
  driver. Power levels in the tree (bin 0): 1260, 1115, 1025, 785, 600, 465, 320, 0 MHz;
  bins 1 and 2 are shorter (1115…0 and 1025…0). Verify the active bin
  with `/sys/class/kgsl/kgsl-3d0/gpu_available_frequencies`.
- Radio: `qcom,icnss@C800000` (CNSS-style integrated WLAN/BT), `qcom,wlan-msa-fixed-region`,
  `wlan_msa_region@51900000`, `bt_wcn3990`, smp2p-modem/wlan. Not the WCN6750 ath11k path.
- PMICs: PM6125 (`@0`, `@1`? check live), PM8008 on I2C@8/9 for camera LDOs.
- Codec: WCD937x reset pinctrl; Bolero macros `rx-macro@a600000`, `va-macro@a730000`,
  `tx-macro@a620000` (addresses to confirm from base DTS).
- Buttons draft: PON peripheral 0x008 (PM6125 power-on block at 0x800), volume-up GPIO5 of PM6125
  (key node `gpio_keys` vol_up uses `<&pm6125_gpios 5>`).

## Discrepancies to settle with the live phone

1. Panel resolution: device repo README/docs say 1080x2396; `docs/HARDWARE.md` says 1080x2280
   (the 2280 figure is the td4330 panel from the shared overlay, not a p19a panel).
2. Touch: `dtbo-21` selects `synaptics,tcm-i2c` at I2C 0x20; the kernel module list has both
   `synaptics_tcm_ts.ko` and `focaltech_fts.ko`, and the Android tree docs mention FocalTech
   FT3683G on SPI. Read `/proc/bus/input/devices` and the live overlay to know which one.
3. `small-cores` from `boards.py new` was `<0x1>` (wrong for khaje's MPIDR layout). The loader on
   branch `zephyr` now has `cores-per-cluster`; the package says `cores-per-cluster = <4>` and
   `small-cores = <0x0f>` (core numbers 0-3 are the A53s, 4-7 the A73s). `boards.py new` also
   learned the clustered layout (2026-12-30).
4. RAM size and memory map: the base DTB has a placeholder `/memory`; ABL fills it. Live FDT
   required for reserved-memory regions (including `wlan_msa_region@51900000` and the framebuffer).
5. FB base/stride/format for `loader { fb-base = ... }`: only the live framebuffer or the
   OpenCore dump (`opencore dump --root`) says it.

## Verified on the phone (RAM boots, 2026-12-31)

- Loader runs on the A53 core 0 and starts the kernel on the A73 core `0x100` (MPIDR 0x80000100)
  with `cpus=1`; 16K pages work on the A73.
- Boot args used: `-v cpus=1 console_screen=1 console_scale=2 launchd_unsecure_cache=1 thermal=0 bootcpu=4`.
- Loader log is stored in the last 8 MB of the `rawdump` partition (`LOG_PARTITION "rawdump"`,
  `LOG_PARTITION_OFFSET 0x12400000` in `arch/arm64/boot/src/conventions.h`) and can be read from
  Android with `adb exec-out "su -c 'dd if=/dev/block/by-name/rawdump bs=4096 skip=74752 count=512 2>/dev/null'"`.
  The old `oops` slot 7 is erased by Android's mtdoops at boot; pstore/ramoops is also cleared on this
  phone. The loader's own USB fastboot mode does not start under OpenDuet (`USB: HAKIOS AND VENDOR DEVICE
  PROTOCOLS NOT FOUND`), so live USB logs are not available in this boot path.
  `loader { log-other-cpu; }` makes the loader print heartbeat notes every 2 s. On a kernel hang (50 s
  with no heartbeat) the loader writes the full kernel log to `rawdump` and resets the phone.
- The virtual timer is **PPI 19** on this phone (Android `/proc/interrupts`: `arch_timer` = `GICv3 19`).
  The loader writes `virtual-timer-intid = <19>` from the zephyr `platform { gic-vtimer-intid = <19>; }`
  section into `/arm-io/gic`; the kernel reads it for the enable mask, handler and priority (default 27).
  Trace22 showed the enable mask was computed before the read; trace23 recomputes it after the read and
  takes timer IRQs on INTID 19. The timer arrives about 1 us (20 raw ticks at 19.2 MHz) before `CNTV_CVAL`.
- The A53 loader core and the A73 kernel core do not share data caches. The kernel must clean the
  `loader_live.heartbeat` and `loader_log` lines to memory (`dc cvac` + `dsb sy`, done in
  `loader_return.c`), and the loader must invalidate its copies before reading (`dc civac`, done in
  `othercore.c`/`othercore_start.c`). Without this the loader saw heartbeat 1 while the kernel log
  showed 4, falsely took a live kernel for hung, and reset it with a truncated log. With the fix the
  loader sees the heartbeat and does not reset; clean2 stayed alive >200 s.
- GICv3 on this phone has two security states: `GICD_TYPER` = 0x7904f4, `GICD_CTLR` non-secure
  view needs bit 0 (`EnableGrp1NS`), bit 1 reads 0 (bit 0 + bit 1 + bit 4 = 0x13, as Linux).
  Timer is PPI 19 (virtual timer); enable it after Group 1 is on.
- With that fix the kernel reaches the RAM disk root (`md0`: 6 files, 6 dirs, 53 blocks),
  `MiniIOMobileFramebuffer` (4320 bytes per row) and `load_init_program` for `/sbin/launchd`.
- Trace23/24/25: `/sbin/launchd` runs the OpenCore boot menu. The 5 s timeout picks “HakiOS (RAM disk)”,
  `startup.sh` runs `ls /`, `df`, `ps` (PID 1 `launchd`, PID 0 `kernel_task`), and the console shows the
  shell prompt `#`. The noisy bring-up logs were removed before trace24; trace25 is the clean final
  build with no `hakios:` debug lines in the live log.
- Kernel ARMv8.0 build flags: `XNU_CPU_FLAGS="-march=armv8-a -mtune=cortex-a73 -DHAKIOS_ARM_V80=1"`
  (must be exported for every kernel build; changing flags wipes `BUILD/obj`).

## USB host / OTG keyboard (2026-12-31, works on the phone)

- New files in `upstream/xnu-12377-hakios/bsd/dev/board/`: `usb_host_zephyr.c` and the
  libpayload xHCI/USB stack ported from `workbench/ref-alioth-usb/` as `usb_lp_*.c/h`
  (all globals prefixed `lp_`; `CONFIG_LP_USB_MSC 0`, hubs and HID on). Added to
  `bsd/conf/files` and called from `hakios_drivers_init()` in `bsd/dev/board/drivers.c`.
- Gate: boot-arg `otg=1` (any nonzero). `boot/opencore/out/mivendor/EFI/OC/config.plist`
  now has `otg=3` after `bootcpu=4` for testing. Default without the arg is off.
- Hardware path: GCC QUP0 SE1 votes and RCG (19.2 MHz or DFS preset), TLMM gpio4/5
  function 20 (qup1), GENI I2C SE1 at 400 kHz; probes 0x30/04 (NU6601 expects 0x61),
  0x30/05 (rev), 0x61/00 and 0x3d/00; NU6601 TCPC at 0x33 set to DRP (role 0x65 + LOOK);
  waits for VBUS absent (0x31/0x45 bit7 = 0) before enabling NU6601 OTG boost (5.0 V,
  1.5 A, HIZ, VAC ignore-UV, QRB auto, charger-key sequence, A2 drive settings);
  USB30 GCC GDSC/branches/RCG; DWC3 device stop, core soft reset, UTMI-as-PIPE clock,
  PRTCAP host, PHY suspend clear, wrapper VBUS override off; `xhci_init()` from
  libpayload; polling thread every 2 ms.
- Keyboard: boot-protocol HID keyboard (class 3/1/1), SET_PROTOCOL(boot) + SET_IDLE(0),
  interrupt IN queue; report usages 0x04..0x38 map to ASCII (shift/caps, Enter=CR,
  Backspace=DEL), injected with `cons_cinput()`.
- Verified on the phone (logs/auto5.txt): SC6601 OTG boost comes up, VBUS ADC reads
  about 5006 mV; the keyboard `1a2c:4fe8` (`SEMICO USB Keyboard`, low speed, two HID
  interfaces: boot keyboard on 0x81, mouse on 0x82) sends real key reports and types at the
  console shell (`help` and commands work, RGB change works). The mouse `1bcf:08b8` works
  after `SET_PROTOCOL(boot)` (motion and RGB button). `GET_REPORT` on this keyboard always
  returns zeros, so the periodic control-endpoint diagnostic was removed.
- The 120 s auto-return test exposed a loader bug: the return stub wrote `PAN` and `UAO`
  unconditionally, which is an undefined instruction on the ARMv8.0 A73. Both stubs now
  check `ID_AA64MMFR1_EL1`/`ID_AA64MMFR2_EL1` before the write. Auto-return + full kernel
  log in rawdump now works.
- Normal boot args in `config.plist` are now `... bootcpu=4 otg=3` (no `otg_debug=1`,
  `loader_return_after`, `return_fast`): USB input works and the USB log lines no longer
  print on the screen. `otg_debug=1` still turns the screen logs on when needed.
- Keyboard/mouse USB input is a bring-up and shell tool. Reboot from the shell:
  `sysctl kern.hakios.restart_phone=1`. Next big item: the remaining bring-up drivers.

## USB device mode / console debugging (2026-12-31, works on the phone)

- New kernel file `drivers/board/usb_device_zephyr.c` (called from `drivers.c` before the host
  driver), adapted from `ios-sapphire`'s `sweet_usb.c` CDC-ECM patches with the zephyr GCC/DWC3
  addresses from `usb_host_zephyr.c`. `bsd/conf/files` is patched in `kernel/patches/0001-build.patch`;
  `arch/arm64/kernel/loader_return.c` feeds the console ring.
- Boot gate: `usb=2` starts the DWC3 CDC-ECM gadget; `usb=1` only probes (no writes); absent or
  `usb=0` is off. `otg=` selects host mode; if both `usb` and `otg` are nonzero, neither USB mode
  starts and the device log prints the conflict once. Normal image keeps `otg=3`.
- Link: phone `ue0` = 192.168.7.2/24, host must be 192.168.7.1/24 (fixed USB Ethernet MACs from the
  gadget descriptor). Host helper in the workspace: `workbench/usbdebug.sh {net,log,shell,status}`.
  Host firewall (UFW default DROP) needs a temporary allow rule on the USB interface, removed
  after the test.
- Channels: kernel console ring (256 KiB) streams as UDP datagrams to 192.168.7.1:5140; a new
  UDP reader gets the last 64 KiB first. TCP 192.168.7.2:2323 is a raw console shell
  (`cons_cinput()`); `usblog=0` and `usbshell=0` disable the channels; `usb_debug=1` adds
  per-event logs.
- Verified on the phone with test args `usb=2 loader_return_after=90 return_fast=1`: CDC-ECM
  enumerated (`1209:0001`), `usbdev: ue0 192.168.7.2/24 up`, host ping 3/3, UDP log captured boot
  and shell output, TCP `ls /`, `echo FINAL_SHELL_OK` and `ps` returned correct console output;
  quiet build had 0 `usbdev: event` lines. This is an ADB-like console channel, not the ADB
  protocol. Normal boot args in `config.plist` were restored to `... bootcpu=4 otg=3`.
