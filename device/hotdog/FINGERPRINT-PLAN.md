<!-- SPDX-License-Identifier: MIT -->
# Fingerprint plan (hotdog / SM8150): fingerprint unlock on the lock screen

**Status (2026-11-29): the capture cycle is OxygenOS 10's, and it runs on
the phone** (§8, results in §8.5): 8 of 8 unlocks on the first touch,
about 260-380 ms from touch to match, where the cycle of 2026-11-04 needed
about five touches. `omamobile-device-hotdog` 0.1.27 and `omamobile-shell`
0.2.165 (the run used the same changes built from the integration tree as
0.1.29 and 0.2.161, commit `f9fb7320`, §8.5). The goodix-fp `ui_disappear`
change is the fork's `omamobile-hotdog-pr/04-fingerprint`
(`0dddf43fac33`); until a kernel carries it, it runs as a module in
`updates/`.

**Status (2026-11-05): works** from the kernel and the package, with no hand
steps (§7 Results). The rest of this section is the plan as written before
the first run.

**Status (2026-11-04): theoretical. Written and compile-checked on the
laptop; nothing has run on the phone, and nothing may until the owner
approves each step below.** Kernel branch `omamobile-hotdog-fingerprint`
(worktree `~/omamobile-kernel/wt-hotdog-fingerprint`, output
`~/omamobile-kernel/out-hotdog-fingerprint`), on top of `omamobile-hotdog`
@ `970d093a4`. Userspace staging in [`fingerprint/`](fingerprint/), not
packaged. Overlays in [`overlays/`](overlays/).

The phone itself is not ready for this yet: [BRINGUP-M1](BRINGUP-M1.md) H2-H4
(the Arch root on userdata, booted from `boot_a`) come first. Every step
below assumes a phone that boots Omamobile with USB SSH.

**Goal.** Omarchy's lock screen accepts a finger on the under-display sensor
as an alternative to the PIN, exactly as on the Pixel 7 Pro
([cheetah FINGERPRINT-PLAN](../cheetah/FINGERPRINT-PLAN.md)). The top of the
chain is the same: Omarchy's lock runs `pam_fprintd` when
`fprintd-list $USER` shows a finger, fprintd uses libfprint's
`omamobile_udfps` driver, and that driver speaks a line protocol to a bridge.
Everything below the bridge is new for this phone:

```
Omarchy lock (PAM "omarchy-lock-fingerprint") / sudo / polkit
  -> fprintd -> libfprint omamobile_udfps            packages/libfprint (unchanged)
       | /run/omamobile-fp/sock/bridge.sock (root only, the cheetah line protocol)
  -> omamobile-fp-hotdog-bridge (bionic, in the chroot)  fingerprint/omamobile-fp-hotdog-bridge.cpp
       | HIDL android.hardware.biometrics.fingerprint@2.1 over hwbinder
  -> OnePlus's Goodix HAL, qseecomd (from the owner's own OxygenOS vendor image)
       | libQSEEComAPI: /dev/qseecom + /dev/ion        | /dev/goodix_fp, netlink 25
       |   ion -> omamobile-fp-ion-shim (LD_PRELOAD)   |
  -> qcom_qseecom_compat (kernel, NEW)               goodix-fp (kernel, existing + hotdog compatible)
       | SCM calls (QSEE app manager, listeners)       | gpio101 supply, gpio131 reset, gpio118 IRQ
  -> QSEE: the Goodix trusted app (capture, matching, templates) -> secure SPI -> sensor
       + the panel lit at full brightness above the sensor (panel driver "hbm")
```

---

## 0. Facts, from our own captures

All from the stock DT in `~/android/reference/hotdog` (`dtbo_b.img.gz`
entry 0, `dtb/lineage17-base-0.dtb`), decoded on the laptop. Nothing below
came from the phone at runtime.

| What | Stock | Used here |
| --- | --- | --- |
| Sensor node | `goodix_fp`, `compatible = "goodix,fingerprint"`, no SPI parent | `fingerprint` node, `oneplus,hotdog-udfps`, goodix-fp driver |
| IRQ | `fp-gpio-irq` tlmm 118; `fp_irq_init`: gpio, 2 mA, no bias, input | `interrupts-extended = <&tlmm 118 IRQ_TYPE_EDGE_RISING>` |
| Reset | `fp-gpio-reset` tlmm 131; `fp_reset_init`: 8 mA, pull-up | `reset-gpios = <&tlmm 131 GPIO_ACTIVE_LOW>` |
| Supply | `fp-gpio-enable` tlmm 101; `fp_vdd_init` output-high pull-up, `fp_vdd_dis_init` output-low pull-down | `regulator-fixed` `fp_vdd` on gpio101 |
| Sensor ID | `fingerprint_detect` (`oneplus,fpdetect`): tlmm 90 and PM8150 GPIO 3 | not used (one sensor type assumed; F2 reads them) |
| SPI | not in Linux's DT: owned by QSEE | nothing; **which QUP serial engine it is, is unknown** (§2) |
| QSEECOM | `qseecom@87900000`: `qcom,commonlib64-loaded-by-uefi`, `qcom,appsbl-qseecom-support`, `qcom,qsee-reentrancy-support = <2>`, `qcom,no-clock-support` | cmnlib is never loaded and no app-region notification is sent; re-entrancy phase 2 handling |
| Shared buffers | `qseecom_region` 0x9e400000, 0x1400000, no-map | mainline's `qseecom_mem` (same address), the compat driver's pool |
| smcinvoke | `smcinvoke@87900000` exists | mainline's `qcomtee` probes smcinvoke itself; not used by this design (§2) |
| Panel HBM | `hbm-on-command-5` (ends `51 0f ff`), `hbm-off-command` | replayed byte for byte by the panel driver's `hbm` attribute |

The command line already has `clk_ignore_unused pd_ignore_unused`
([device.conf](device.conf)), so the QUP clock that QSEE's SPI uses is not
turned off as unused. A Linux node that claims that QUP would still take it
(§2, U2).

## 1. What is reused, what is new

| Piece | State | Where |
| --- | --- | --- |
| fprintd, PAM, Omarchy lock | reused | stock packages, `packages/omamobile-fingerprint/vendor/pam.d` |
| libfprint `omamobile_udfps` | reused unchanged | `packages/libfprint` |
| Shell target (`omamobile.fingerprint`) | reused; reads the bridge's `state.json` | `packages/omamobile-shell` |
| goodix-fp kernel driver | **changed**: `oneplus,hotdog-udfps` compatible, root-only `notify` attribute for the HAL's display/touch events (event numbers are module parameters, unconfirmed) | `drivers/misc/goodix-fp.c` |
| Panel HBM | **new**: `hbm` attribute on the DSI device (`/sys/bus/mipi-dsi/devices/*/hbm`), stock sequences, off by itself after `hbm_timeout_ms` (3 s), refused while the panel is off, backlight restored after | `drivers/gpu/drm/panel/panel-samsung-s6e3hc2.c` |
| `/dev/qseecom` | **new**: `qcom_qseecom_compat`, a subset of downstream's ioctl ABI on mainline SCM calls, buffers from `qseecom_mem` as dma-bufs; allow-lists for TAs and listeners, empty by default; RPMB listener refused unless `allow_rpmb` | `drivers/firmware/qcom/qcom_qseecom_compat.c`, `qcom_scm.c` (raw call export) |
| DT | **new**, all `disabled` | `sm8150-oneplus-hotdog.dts`; enabled by [`overlays/fp-sensor.dtso`](overlays/fp-sensor.dtso) and [`overlays/qseecom-compat.dtso`](overlays/qseecom-compat.dtso) |
| ion | **new**: LD_PRELOAD shim, `/dev/ion` allocations become compat dma-bufs | `fingerprint/omamobile-fp-ion-shim.c` |
| Bridge | **new**: HIDL 2.1 client, same line protocol and `state.json` as cheetah's | `fingerprint/omamobile-fp-hotdog-bridge.cpp` |
| Runner, unit | **new**, staged, enabled nowhere | `fingerprint/omamobile-fp-hotdog-chroot`, `fingerprint/omamobile-fp-hotdog.service` |
| Vendor files | **missing**: the HAL, qseecomd, libQSEEComAPI, the Goodix TA, from the owner's own OxygenOS image | F1 |

## 2. Unknowns (each one can sink the design; resolved read-only first)

- **U1. The vendor files and their names.** The HAL binary, its libraries,
  the TA's name and files (`.mdt` + `.bNN`), qseecomd and its listener set.
  The `.ops` in `~/android/reference/hotdog/msm/` is encrypted; the
  vendor image is on the phone's `super` partition (read-only copy) or in an
  OTA zip of the same build. F1.
- **U2. Which QUP serial engine QSEE's SPI uses,** and that no mainline
  node claims it. If Linux owns it, the TA's SPI transfers fail or collide.
  From the TA's strings or QSEE's log (`qcom_tzlog`), F1/F5.
- **U3. The downstream qseecom ABI as the owner's libQSEEComAPI uses it:**
  ioctl numbers, struct layouts (pointer sizes on arm64), which ioctls the
  HAL and qseecomd call. Every one is marked `VERIFY` in
  `qcom_qseecom_compat.c`. Disassembly of the owner's `libQSEEComAPI.so`,
  offline (F1).
- **U4. The SCM command IDs** for app start/shutdown and the listener
  calls (`VERIFY` in the driver), and how re-entrancy phase 2 answers.
  Only the phone can answer that, and a wrong call can wedge QSEE: F5 is
  one call per boot.
- **U5. Which listeners the TA needs.** The Goodix TA probably keeps its
  templates in QSEE's secure file system, through the file-system listener
  (files on userdata) and the RPMB listener (anti-rollback counters).
  F6 runs with every listener refused and records what the TA asks for.
- **U6. The HAL's netlink events** for touch down, touch up and "UI ready"
  (the panel lit). Defaults 4, 5, 6 in goodix-fp are guesses; the HAL's
  disassembly gives the real numbers (F1).
- **U7. The auth token.** Enrollment on Android carries a hardware auth
  token from Gatekeeper, signed by a key the HAL shares with KeyMaster in
  QSEE. Whether this HAL accepts a token with a zero HMAC is unknown; if
  not, the bridge needs the QSEE Gatekeeper and KeyMaster TAs as well (the
  same allow-list, more listeners). F8.
- **U8. The sensor position** on the panel. The bridge's 720/2700/110 is a
  placeholder; F9 measures it on the screen.
- **U9. smcinvoke.** SM8150's QSEE has smcinvoke, and mainline's
  `qcomtee` may bind it. The Goodix HAL uses the legacy qseecom path, so
  this design leaves smcinvoke alone; if `qcomtee` and the compat driver
  both talk to QSEE, their calls are not serialized against each other.
  Keep `qcomtee` unloaded during these steps (F4).

## 3. Rules for this subsystem

These are AGENTS.md section 1 applied to this stack.

- **Nothing in the chroot sees a real Android partition.** No bind mount of
  `/persist`, `/mnt/vendor/persist`, `/dev/block/*` or `/dev/sd*`. The TA's
  file-system listener gets a private state directory on userdata
  (`/var/lib/omamobile-fp-hotdog/{persist,data}`). If the TA needs
  calibration data from `persist`, it is copied **read-only, on the laptop,
  from the existing backup image** (`partitions/persist.img.gz`) and never
  written back.
- **RPMB is a one-way door.** A write through the RPMB listener changes
  counters that can't be rolled back, and stock Android on this phone
  depends on them. `allow_rpmb` defaults to N, the runner also refuses
  without `/etc/omamobile/fp-hotdog-allow-rpmb`, and turning either on is the
  owner's decision, recorded in §7 first (F7).
- **No TA loads and no listener registers by default.** `app_allowlist` and
  `listener_allowlist` are empty, and the module parameters are read-only
  after load, so only a human's `modprobe` line sets them.
- **One QSEE change per boot.** The first app start, the first listener
  registration and the first send each get their own boot, with a log
  stream to the laptop and `--watchdog` armed. QSEE errors often show up as
  a hang or a reset into the bootloader's crash dump mode. On this phone
  that means the Volume and Power keys, and **no stock slot to fall back
  to** ([BRINGUP-M1](BRINGUP-M1.md) §1).
- **Never unload `qcom_qseecom_compat` with a TA loaded or a listener
  registered.** Reboot instead. As on cheetah with storageproxyd: QSEE keeps
  its state until a reset.
- **HBM is announced before it is used.** It lights the whole panel at full
  brightness. It turns off by itself after 3 s, but tell the owner first.
- **No vendor file is committed,** and no identifier: no partition dumps,
  no TA, no HAL, no `getprop`.

## 4. Decisions for the owner

1. **Where the vendor files come from** (F1): a read-only copy of `super`
   from the phone, or an OTA of the same build.
2. **RPMB** (F7): whether the TA may write it at all. Without it,
   fingerprint unlock may simply be impossible on this phone under Linux.
3. **Persist calibration** (F6): whether the TA may read a copy of
   `persist`'s fingerprint files, taken from the backup image.

## 5. Kernel build

From the omamobile checkout:

```sh
KERNEL_DIR=~/omamobile-kernel/wt-hotdog-fingerprint \
KERNEL_OUT=~/omamobile-kernel/out-hotdog-fingerprint \
  DEVICE=hotdog bin/omamobile kernel
```

Since the plan passed (section 7), `device/hotdog/kernel.config` has
`CONFIG_QCOM_QSEECOM_COMPAT=m` (goodix-fp comes from `omamobile.config`),
and the DT enables the sensor, its supply switch and `qseecom-compat`, with
the sensor's SPI pins and clocks on the `fingerprint` node (goodix-fp keeps
them on while the sensor is powered). The bring-up overlays in `overlays/`
are no longer needed. Both modules autoload; the compat driver's
allow-lists come from `omamobile-device-hotdog`'s modprobe options, and the
stack starts from `omamobile-fp-hotdog.service`.

## 6. Runbook

Each step is the owner's to run or approve. Read-only first. Each has
Expect/Pass, a **Stop** condition, a Rollback and a risk level. Results go in
§7 with the date and `uname -r`.

### F0: preconditions (read-only; risk none)

- BRINGUP-M1 H4 done: Omamobile boots from `boot_a`, USB SSH works.
- The partition backups in `~/android/reference/hotdog/partitions/` check
  against `SHA256SUMS` (`sha256sum -c`), `persist` among them.
- **Stop** if either fails.

### F1: vendor files, offline (laptop; risk none for the phone)

1. Get the OxygenOS vendor image of the build the phone's firmware came from
   (owner's decision 1). Unpack it on the laptop under
   `~/android/reference/hotdog/vendor-fp/` (never in the repo).
2. Find: the fingerprint HAL service and its libraries, `qseecomd`,
   `libQSEEComAPI.so`, the Goodix TA (`*.mdt` + `*.b*`), its name as the
   HAL loads it, and any files the HAL reads from `/persist` or
   `/mnt/vendor/persist`.
3. Disassemble `libQSEEComAPI.so` and the HAL (REA, offline) for: the
   qseecom ioctls they issue (U3), the ion heap mask (shim), the netlink
   event numbers (U6), the TA name, the auth-token check (U7).
4. Fix every `VERIFY` the disassembly answers, in the driver, the shim and
   the bridge, and record what it said in §7.
- **Pass:** every name in `fingerprint/README.md`'s list is confirmed or
  corrected. **Stop** if the HAL needs an interface this design lacks
  (for example smcinvoke instead of qseecom: then the compat driver is the
  wrong tool, U9).

### F2: the sensor pins, read-only (risk low)

```sh
tools/phone-ssh 'cat /sys/kernel/debug/gpio | grep -E "gpio(90|101|118|131)\b"'
tools/phone-ssh 'grep -E "^ *(90|101|118|131):" /sys/kernel/debug/pinctrl/*tlmm*/pinmux-pins'
```

- **Expect:** none of the four is claimed. gpio101 is low (sensor
  unpowered).
- **Stop** if another driver owns one of them.

### F3: sensor power and goodix-fp (one boot; risk low)

Kernel of §5, `DTB_OVERLAYS=fp-sensor`, with `blacklist goodix_fp` in
`/etc/modprobe.d/omamobile-fp-hotdog-bringup.conf` before the boot. After
the boot, with a log stream to the laptop:

```sh
tools/phone-ssh 'modprobe goodix-fp && dmesg | tail -5 && ls -l /dev/goodix_fp'
tools/phone-ssh 'exec 3</dev/goodix_fp; sleep 2; cat /sys/kernel/debug/gpio | grep -E "gpio(101|131)\b"; exec 3<&-'
```

- **Expect:** `irq N, supply switched, netlink 25`; while the file is open,
  gpio101 high and gpio131 released; low and held after the close.
- **Stop** on any error, or if the IRQ storms (`/proc/interrupts`).
- **Rollback:** `rmmod goodix-fp` (nothing in the secure world is involved),
  then a boot without the overlay.

### F4: `/dev/qseecom` with nothing allowed (one boot; risk low)

`DTB_OVERLAYS="fp-sensor qseecom-compat"`, `blacklist qcom_qseecom_compat`
and `blacklist qcomtee` before the boot. Then:

```sh
tools/phone-ssh 'modprobe qcom_qseecom_compat && dmesg | tail -5 && ls -l /dev/qseecom'
tools/phone-ssh 'grep . /sys/module/qcom_qseecom_compat/parameters/*'
```

- **Expect:** the device exists, the version query worked (the dmesg line
  prints QSEE's version), every allow-list empty, `allow_rpmb` N.
- **Stop** on any SCM error, or if the version query hangs.
- **Rollback:** reboot (don't unload).

### F5: the first app lookup and start (IRREVERSIBLE only in that it starts QSEE code; one boot; risk medium)

Arm `--watchdog` and the log stream. A small test program (written in F1 from
what the disassembly showed) runs `APP_LOADED_QUERY` for the TA name, then
`LOAD_APP` with the TA's files, with
`modprobe qcom_qseecom_compat app_allowlist=<TA name>`. No listener is
allowed, no command is sent.

- **Expect:** an app id, and `qcom_tzlog` (if readable) shows the app
  loaded.
- **Stop** on a hang, a reset, `INCOMPLETE` at load (the TA wants a
  listener at start: record which), or any QSEE error code.
- **Rollback:** reboot. The TA is gone after the reset.

### F6: first commands, listeners still refused (one boot; risk medium)

The HAL in the chroot (runner `omamobile-fp-hotdog-chroot start hal`: qseecomd
and the HAL, no bridge), with the TA allowed and every listener refused, so
qseecomd's registrations fail by design. The HAL's init commands run.

- **Expect:** either the HAL's init completes (unlikely), or the driver logs
  which listener ids the TA asks for (`INCOMPLETE ... listener 0x...`) and
  answers each with a failure.
- **Record** the listener ids and what the HAL logged. **Stop** here and
  decide (owner) with that list: the file-system listener alone is low
  risk (files under `/var/lib/omamobile-fp-hotdog`); RPMB is F7.

### F7: RPMB (IRREVERSIBLE: needs the owner's written decision in §7)

Only if F6 showed the TA needs RPMB and the owner decided yes (§7,
2026-11-04: it does, and they did). RPMB stays off as packaged: the
package's `omamobile-fp-hotdog.conf` never sets `allow_rpmb`. The owner turns
both gates on together, for the next boot:

```sh
/usr/lib/omamobile-fp-hotdog/omamobile-fp-hotdog-chroot rpmb status   # read-only
/usr/lib/omamobile-fp-hotdog/omamobile-fp-hotdog-chroot rpmb allow    # as root
```

`rpmb allow` writes `/etc/modprobe.d/omamobile-fp-hotdog-rpmb.conf`
(`options qcom_qseecom_compat allow_rpmb=1`) and the consent file
`/etc/omamobile/fp-hotdog-allow-rpmb`. Nothing changes in the running boot:
the module reads `allow_rpmb` when it loads, and QSEE keeps its listeners
until a reboot. Expect after the reboot: `check` says "allow_rpmb=Y and
/etc/omamobile/fp-hotdog-allow-rpmb exists", and the runner's log names the
RPMB LU's bsg node. Stop: `allow_rpmb=Y without …` (the runner refuses to
start), or no bsg node for LU 49476. `rpmb revoke` removes both files;
what the TA already wrote to RPMB stays there (a one-way door, §3).

### F8: the bridge and enrollment (announce: the panel goes to full brightness; risk medium)

Runner `omamobile-fp-hotdog-chroot start bridge`. `hbm` tested alone first:

```sh
tools/phone-ssh 'f=$(ls /sys/bus/mipi-dsi/devices/*/hbm); echo 1 > $f; sleep 1; echo 0 > $f'
```

Then an enrollment through the bridge socket (not fprintd yet), with the
auth-token mode from F1 (U7).

- **Pass:** `ENROLLED <id>`, then `AUTH` gives `MATCH <id>`.
- **Stop** on `ERROR` codes the HAL repeats, or HBM that doesn't turn off.

### F9: the sensor position (risk low)

Draw the target at the placeholder position, move it until the HAL reports
good captures in the middle, and record x, y and r in the bridge's options
and here.

### F10: fprintd and the lock screen

As cheetah F9-F10: `fprintd-enroll`, `fprintd-verify`, then the lock.
Packaging (a hotdog profile in `omamobile-fingerprint`, the unit enabled)
comes only after F10 passes.

## 7. Results

**2026-11-27, the qseecom driver as revised for linux-omamobile#283's
review, RAM-booted** (`7.3.0-rc6-omamobile-prtest2-gd8605e53486d`, the
stacked pull-request branches with #283's head; `boot_a` unchanged,
`fastboot boot`, the owner's yes). The review asked the driver to look the
TA's name up after the load and refuse unless QSEE knows it by the id the
load returned. As written, that refused every load: `TA gfp9558: the
image loaded as app id 3, but the lookup of gfp9558 failed (-2):
refused`, then `shut down app id 3`, the HAL's retry the same with app id
4, and `GF_ERROR_OPEN_TA_FAILED`. QSEE registers a TA under the name in
its signed image's metadata, and the Goodix TA's says `n=fingerprint`
(its `.b03` segment): `gfp9558` is only the name the HAL loads it by. The
fix (a fixup to #283's driver commit) adds `app_signed_names`,
`client:signed` pairs that both lookups use; the package sets
`gfp9558:fingerprint`. With it, after a reboot (the runner starts once
per boot): `loaded TA gfp9558 (signed as fingerprint), app id 3`, the
service active, no failed units, and the owner's finger unlocked the lock
screen. The older driver on `boot_a` (`-crypt1-gf3a11a5f5062`) logs
`unknown parameter 'app_signed_names' ignored` and loads the TA as before.
The run had the owner's RPMB opt-in on (F7, decided 2026-11-04:
`allow_rpmb=Y` and the consent file), so the driver's probe line ends
`RPMB allowed`.

**2026-11-05, the stack from the kernel and the package**
(`7.3.0-rc6-omamobile-push1-g41a6c1235a0b`, `omamobile-device-hotdog`
0.1.2): `boot_a` flashed with that kernel (fastboot, tries back to 7), no
bring-up overlays or hand-loaded modules. At boot the DT's `/fingerprint`
and `/qseecom-compat` bound, `goodix-fp` switched the supply on,
`omamobile-fp-hotdog.service` started from its wants link and loaded
`gfp9558` (app id 3), and the HAL reported `spmt is pass`. The lock screen
asked fprintd at once; the first touch was `NOT_LIVE_FINGER` (quality 15),
the second matched (quality 36) and the owner was unlocked. On the old
kernel (`g5f2e6c289701`, nodes disabled) the same package's unit waited 90 s
for `/dev/goodix_fp` and `/dev/qseecom` and failed: the stack needs this
kernel.

**2026-11-04, owner's decision on RPMB (F7):** yes. Asked with the facts:
QSEE's Gatekeeper (in `keymaster64`, which the fingerprint TA trusts for
its enrollment tokens) keeps its records in an SFS file with anti-replay
data in RPMB, and without the RPMB listener every Gatekeeper enroll fails
(status -30, for any uid) before any listener request. RPMB writes are
permanent (an MSM restore does not undo them); calibration, IMEI and the
radio partitions are not in RPMB. The owner answered "Yes, enable RPMB".
Scope: `allow_rpmb=Y`, `/etc/omamobile/fp-hotdog-allow-rpmb`, and only the
UFS RPMB well-known LU for qseecomd; every partition stays read-only.

**2026-11-04, F2-F8 and fprintd: fingerprint unlock works**
(`7.3.0-rc6-omamobile-push1-g5f2e6c289701`, the compat driver as kernel
`6349bfc48`, built as an external module; the overlays applied at runtime).
The owner enrolled the right index finger through the shell's enrollment
screen (fprintd) and unlocked the lock screen with it. What it took, in
the order it was found:

- F2: gpio90/101/118/131 unclaimed, inputs pulled down. Pass.
- F3: `fp-sensor` applied at runtime; goodix-fp: `irq 187, supply
  switched, netlink 25`; opening `/dev/goodix_fp` raised gpio101 and
  released gpio131, the sensor's IRQ fired once. Pass.
- F4: `/dev/qseecom`, QSEE `0x1400000`, 20 MiB at `0x9e400000`, lists
  empty, `allow_rpmb` N. Pass.
- Driver ABI (kernel commit above): register/unregister/send were 2/3/1,
  the library uses 1/2/3; LOAD_APP's img_len includes the .mdt;
  GET_QSEOS_VERSION must answer 0x14 (or the library's
  QSEECom_receive_req never copies a listener's request); QSEE wants
  page-sized listener buffers.
- qseecomd: needs the runtime APEX (libandroidicu) and the VNDK paths, a
  private ssd file (it starts no listener without one), and to stay root
  (the shim ignores setuid/setgid/capset; the nodes are root 0600).
  Listeners it registers: 0xa FS, 0xb time, 0x7000 GP FS, 0x1100 request
  cancel, 0x9000 QISL, 0x3000 SSD (allowed), 0x2000 RPMB (allowed after
  the owner's decision), 0x4000 secure UI, 0xb000 SPL, 0xc000 output
  protection (refused).
- F5: `loaded TA gfp9558`; keymaster64 is found loaded (app id 1) and is
  never unloaded by the driver (not ours).
- The HAL: OnePlus's HIDL service only wraps the legacy module, so the
  bridge loads `hw/goodix.fod.msmnile.so` itself (fingerprint_device_t,
  no HIDL; built with the NDK). It needs servicemanager,
  vndservicemanager and hwservicemanager, heap 14 (4 MiB secure carve-out,
  CP_CDSP) besides qsecom 27/19, the factory calibration (persist's
  `data/{cali_data,caliParamsInfo,BMatrix,chartbase}.so`, copied from the
  verified backup into the private persist; the real one is untouched)
  or it reports `spmt is not pass`. CDSP isn't there
  (`GF_ERROR_DSP_NOT_AVAILABLE`); the HAL falls back to "normal
  authentication".
- Enrollment tokens: the TA checks them (`GF_ERROR_UNTRUSTED_ENROLL` for an
  unsigned one); keymaster's auth-token key reaches the TA only
  encapsulated (152 bytes). The bridge signs them with QTI's Gatekeeper
  (GatekeeperHalDevice, level 1, keymaster64), which keeps its records in
  RPMB: without the RPMB listener every enroll was -30.
- RPMB: librpmb reaches UFS RPMB as an sg node; the host loads no sg
  driver (it would expose every LU past the guard). The runner binds only
  the RPMB well-known LU's bsg node in, and the shim translates SG_IO
  v3 to bsg v4, GET_IDLUN and the three UFS descriptor fields librpmb
  reads (from sysfs). Gatekeeper enroll and verify then worked (a 58-byte
  handle, a 69-byte token).
- The sensor's SPI: QSEE drives QUP0 SE3 (gpio144-147), and nothing in
  Linux had its clocks on (an empty image: `GF_ERROR_PREPROCESS_FAILED`).
  `fp-spi3` enables the SE node for its pins (spi-geni defers: the SE is
  in GSI mode, no GPI DMA), and a bring-up module holds SE3's and the QUP0
  wrapper's clocks on. TODO: goodix-fp's GF_IOC_ENABLE_SPI_CLK.
- Light: an optical sensor needs the pixels under the finger lit. The
  panel has no LHBM: the shell draws a white disc over the sensor while a
  finger is down (`"illuminate": true` in the bridge's state), the bridge
  turns HBM on and waits 300 ms before `ui_ready`. The sensor's centre is
  720,2728 r 110 (LineageOS hotdog lineage-18.1: top-left 610,2618, size
  220). Dimming the rest of the screen (stock's notify_dim) made it worse
  (7 of 43 captures), and so did the real battery temperature for the
  algorithm (5 of ~40); disc alone at the default 0 C: 15 of 19 and 20 of
  20. Both are switches (OMAMOBILE_FP_DIM, OMAMOBILE_FP_BATTERY_TEMP).
- Vendor error 6 (one bad capture) no longer ends the operation, as
  LineageOS's FingerprintInscreen::handleError ignores it.
- Match: 2 of 4 attempts matched in a direct test (`Auth success`), the
  others `NOT_LIVE_FINGER`; the lock screen unlocked with the finger.

Open: the bring-up pieces (runtime overlays, the clock module, the module
built outside the tree, the test unit) go into the kernel and the device
package; liveness misses half the attempts (CDSP?); the bridge's id is
the HAL's 32-bit id as int32.

**2026-11-04, F1 (laptop only), part 1: the vendor files.** Source: the
owner's MSM package of OxygenOS 10.0.14 (`hotdog_14_O.22_210127`, build
`2101212101`), the one the phone was restored with on 2026-11-01, so its
TrustZone and modem images are the phone's. The `.ops` (md5 as in its
`md5sum_pack.md5`) decrypted with bkerler's `opscrypto.py` (MBox5);
`super.img` is sparse, LP 10.0 with `system_a`, `product_a`, `vendor_a`,
`odm_a`; `vendor_a` and `odm_a` are ext4. Everything is under
`~/android/reference/hotdog/ops/` and `vendor-fp/` (never in the repo).

- HAL: `vendor/bin/hw/android.hardware.biometrics.fingerprint@2.1-service`
  (init service `vendor.fps_hal`, user `system`, `class late_start`, starts
  `vendor.qseecomd`), which loads `hw/goodix.fod.msmnile.so` (needs
  `fp_hal_extension.so` and `vendor.oneplus.fingerprint.extension@1.0.so`),
  which uses `libgf_ud_hal.so` (`libQSEEComAPI.so`, `libion.so`,
  `vendor.goodix.hardware.biometrics.fingerprint@2.1.so`). The service
  checks `persist.vendor.oem.fp.version` against the module's version.
  `qseecomd` and `libQSEEComAPI.so` are in `vendor/`.
- **The TA is `gfp9558`** (U1), signed as `fingerprint`: QSEE knows it by
  the name in its metadata segment (`n=fingerprint`), so the compat
  driver's lookups need `app_signed_names=gfp9558:fingerprint` (Results,
  2026-11-27). `goodix::initCustomizedParams` writes the
  name byte by byte (no plain string), and `CaEntry::startTap` tries
  `QSEECom_start_app(…, path, "gfp9558", 0x1000)` for each of
  `TA_PATH_LIST`: `/vendor/firmware_mnt/image`, `/system/etc/firmware`,
  `/firmware/image`, `/vendor/firmware`. Its files (`gfp9558.mdt`, `.b00`-`.b07`,
  6.5 MB) are in `NON-HLOS.bin`'s `image/`, beside `gfp9508`, `gfp9608`
  (other sensor models) and `fingerpr`. The runner's `TA_DIRS` and its
  `/firmware` bind already cover these paths.
- **The HAL starts a second app, `keymaster64`,** from `/firmware/image`
  (the same function, a second `QSEECom_start_app`). There is no
  `keymaster64.mdt` in `image/`: the keymaster app comes from the `km4`
  partition (`km4.mbn` in the package), which the boot chain loads, so the
  HAL most likely finds it already loaded. So `keymaster64` has to be on
  the compat driver's `app_allowlist` too (an owner's decision: it is the
  keymaster, not the fingerprint TA), and what the HAL sends it is open:
  probably the auth-token key (U7). Next in F1.
- U2: the TA drives the sensor through QSEE's secure SPI
  (`gf_bus_dc_secspi_*`); which QUP that is isn't in the TA. Still open.
- Still open for F1 step 3: the qseecom ioctls `libQSEEComAPI.so` issues
  (U3), the ion heap mask (`carveoutIonInit` in `libgf_ud_hal.so`), the
  netlink events (U6), the auth-token check (U7), and the system libraries
  the chroot needs from `system_a`.

## 8. The capture cycle, as OxygenOS 10 runs it (2026-11-28)

Unlock needed about five touches. The owner asked for the cycle to be
exactly Android's, so it was read out of the owner's own OxygenOS 10.0.14
image (laptop only, nothing on the phone): `libgf_ud_hal.so`,
`goodix.fod.msmnile.so`, OnePlus's SystemUI (`product_a`), `services.jar`,
the display HAL service and the stock kernel in `boot_a`. Function names
and addresses below are file addresses in those binaries. Nothing of them
is in the repository.

### 8.1 What stock does

**The HAL** (`libgf_ud_hal.so`, read in code):

| netlink byte | HAL event | effect |
| --- | --- | --- |
| 1 | IRQ | asks the TA for the IRQ type |
| 2 / 3 | screen off / on | `screenState(0/1)`, a TA command |
| 4 | FINGER_DOWN | starts an attempt (`onAuthDownEvt`) |
| 5 | FINGER_UP | `notifyAuthUpEvt` |
| 6 | UI_READY | **sets the global "finger ready" flag** |
| 7 | UI_DISAPPEAR | **clears it**; nothing else does |

- An attempt (`onAuthDownEvt`): ACQUIRED vendor 0 (finger down), writes
  `notify_dim` 2, wakes the sensor, then `wait_for_finger_ready` polls the
  flag every 2.5 ms for 500 ms (on timeout it logs and goes on), takes a
  CPU perf lock, captures (`Sensor::captureImage` wants the flag set and
  no UP queued before and after, else TOO_FAST), and authenticates in the
  TA with the battery temperature and a "light" value that is always 0.
  The order of touchdown and UI ready doesn't matter.
- **Our bug**: we never sent 7, so after the first touch the flag stayed
  set, and every later capture ran at touchdown, before the disc and HBM
  were lit (the bridge sent touchdown, then HBM, then 300 ms, then UI
  ready). Dark images then come back as NOT_LIVE_FINGER or low quality,
  which is what §7 recorded for about half of all touches. That link is
  inferred; the flag is read in code.
- Within one touch the HAL captures again only on a plain no-match, up to
  the TA's own limit, and only while no UP is queued. NOT_LIVE_FINGER,
  RESIDUAL and NOT_MATCH_NOT_LIVE end the touch at once, as AUTHENTICATED
  with fid 0. Preprocess failures, UI-ready timeouts and DSP errors come as
  ERROR vendor 6.
- After a reject the HAL stays in authenticate: the next FINGER_DOWN starts
  the next attempt. It has no lockout of its own (its fail counter is never
  compared).
- It never writes the `hbm` node in a normal attempt (only factory tests
  do). Without the CDSP it skips a second "cache authenticate" pass on a
  no-match; whether liveness is weaker without it is the TA's business.

**SystemUI, the display HAL and the stock kernel** (read in code and
resources):

- For as long as fingerprint auth listens on an interactive screen,
  SystemUI keeps `notify_dim` on. The kernel then puts a black layer over
  the whole screen, under the fingerprint layers, with an alpha that
  follows the backlight level, and sends `HBM_ON_5` (our panel driver's
  `hbm`). HBM and the dim layer cover the whole listening period, not one
  press. The dim layer keeps the screen as bright as it was.
- The pressed disc: 272 px, a solid disc of RGB 255,255,230 whose edge
  fades out over about 9 px, centred on the sensor (y 2728; x taken as the
  panel's centre). Its touch window is a 232 px square on the same centre.
- On ACTION_DOWN in that window SystemUI shows the disc (`notify_fppress`),
  and the touch driver sends netlink 4. At the frame that shows the disc
  the kernel sends netlink 6. No fixed delay. If the HAL hasn't reported
  the finger down (ACQUIRED vendor 0) within 1 s, SystemUI drops the press.
- On ACTION_UP the disc goes (netlink 7) and the touch driver sends 5. HBM
  and the dim layer stay.
- On a reject, any acquired code other than GOOD or vendor, or an error,
  SystemUI drops the disc even with the finger still down, and the touch
  tracker takes a new press only after a lift.
- FingerprintService keeps `authenticate()` running after a reject and
  locks out after 5 in a row (30 s on AOSP). OnePlus's build may make that
  permanent until the PIN for in-display sensors; not confirmed for hotdog.
- The dim alpha table (backlight level 0-1023 to alpha 0-255), one of two
  in the stock kernel, which differ above 800 only; which one this panel
  uses is unknown, the runner has the first:
  0:255, 1:241, 2:240, 3:238, 4:236, 6:235, 10:231, 20:223, 30:216,
  45:208, 70:197, 100:185, 150:175, 227:153, 300:136, 400:118, 500:102,
  600:89, 800:66, 1023:42 (the other ends 1023:30).

### 8.2 What changed

- **goodix-fp** (kernel, `omamobile-hotdog-pr/04-fingerprint`): the notify word
  `ui_disappear`, netlink 7. A module (`CONFIG_GOODIX_FP=m`).
- **The bridge** (`fingerprint/omamobile-fp-hotdog-bridge.cpp`), its header
  has the whole cycle:
  - HBM on, and the dim alpha published, for as long as an AUTH or ENROLL
    runs with the screen on (the dim layer is drawn first, then HBM);
    refreshed every 2 s; off when nothing listens, the screen goes off or
    the on-screen keyboard covers the sensor.
  - A press is a touch that lands in the 232 px square while a capture is
    wanted: touchdown, the disc ("lit" in the ui-state), and UI ready 20 ms
    after the shell reports the frame with the disc presented (at most
    400 ms after the press). A finger already down, or one that slides in,
    is no press.
  - The press ends with UI disappear on lift, on any result, on a
    bad-capture hint, on ERROR vendor 6, on a sample taken in enrollment,
    or when the HAL reports no finger down within 1 s. touchup goes out at
    the lift.
  - A reject answers NOMATCH and keeps the HAL's authenticate for the
    client's next AUTH (3 s); a result in that gap goes to the next AUTH.
    The fifth reject in a row answers LOCKOUT for 30 s.
  - Screen off and on go to the HAL as fb_black and fb_unblack.
- **The runner**: binds the backlight level and the DSI connector's `dpms`
  read-only, makes `/run/omamobile-fp-ui/shown` (sticky, world-writable)
  and passes stock's values (`OMAMOBILE_FP_DISC_R`, `_DISC_RGB`,
  `_TOUCH_AREA`, `_DIM_TABLE`, `_UI_FRAME_MS`, `_UI_WAIT_MS` override them;
  `OMAMOBILE_FP_HBM_FIRST` is gone).
- **The shell** (`omamobile.fingerprint`): with that bridge's file it draws
  the dim layer over the whole screen under the target, stock's disc
  (`LightDisc.qml`) above it, the same in the enrollment page, and writes
  the frame it presented to `shown/<user>` (`FrameNote.qml`). The Pixels'
  bridge leaves those fields out and nothing changes there.
- **Left as before, on purpose**: the battery temperature stays at the
  algorithm's 0 °C default (§7: the real one left captures too dark, but
  that was measured with the flag bug above; §8.4 C3 tries it again). Not
  done: the HAL's perf lock (no perfd here) and the CDSP path.

### 8.3 Unknowns

- How long after the shell's swap the frame reaches the panel; 20 ms is a
  frame at 60 Hz with some margin.
- What the TA does with screen state 2/3, which it never got before.
- The TA's retry limit and thresholds (`gf.debug.dump_data` writes the
  config dump; the images it also writes are biometric data and stay on
  the phone).
- Whether this panel uses the first or the second dim table.

### 8.4 Runbook (each step needs the owner's yes)

**C0, read-only (risk none).** `uname -r`; `pacman -Q omamobile-shell
omamobile-device-hotdog`; hand copies under
`/usr/share/omamobile/shell/plugins` (`pacman -Qkk omamobile-shell`);
`systemctl status omamobile-fp-hotdog`; `cat /sys/class/drm/card*-DSI-1/dpms`
and `/sys/class/backlight/*/brightness`. Stop if the shell has hand copies
the new package would overwrite.

**C1, goodix-fp with `ui_disappear` (one reboot; risk low).** Build the
module from `wt-hotdog-fp-cycle` against the running kernel's output
directory, install it under `/usr/lib/modules/$(uname -r)/updates/`,
`depmod`, reboot. Expect: `cat /sys/module/goodix_fp/parameters/ev_ui_disappear`
reads 7; unlock works as before (the old bridge never sends it). Stop if
`/dev/goodix_fp` is missing or the unit fails. Rollback: remove the module
from `updates/`, `depmod`, reboot. (A later `modules-push` refuses while it
is there, as for any hand-installed module.)

**C2, the new cycle (one reboot; risk medium).** Announce first: while the
lock screen waits for a finger the panel is in HBM with a dim layer over
it, so the screen looks the same but the panel runs at full brightness.
Install `omamobile-device-hotdog` 0.1.27 and `omamobile-shell` 0.2.165
(keep the old packages for the rollback), reboot. Then lock, and unlock 20
times, each a plain touch. Expect in `journalctl -u omamobile-fp-hotdog`:
`screen on`, then per touch `ui_ready N ms after the press` with N from
the shell (no "no frame from the shell"), and `press ends`. Pass: at least
18 of 20 unlock on the first touch, and the screen's brightness looks the
same with the lock up as without. Stop: HBM left on after the lock goes
(`echo 0 > /sys/class/backlight/*/device/hbm`, `systemctl stop
omamobile-fp-hotdog`), a HAL error that repeats, or a dark or flashing
screen. Rollback: `pacman -U` the old packages, reboot.

**C3, the real battery temperature (one reboot; risk low).** Android
passes it. `OMAMOBILE_FP_BATTERY_TEMP=1` in a drop-in for
`omamobile-fp-hotdog.service`, reboot, enroll the finger again, 20
unlocks. Keep whichever of C2 and C3 unlocks more often on the first touch.

**C4, screen off (risk low).** With the screen off for 10 minutes: no
`HAL error`, no `ui_ready` and no wakeups from the fingerprint IRQ in the
journal; then the first unlock after the screen comes on works.

### 8.5 Results (2026-11-29, `7.3.0-rc6-omamobile-crypt1-gf3a11a5f5062`)

- **Builds:** C2 to C4 ran on `omamobile-device-hotdog` 0.1.29 and
  `omamobile-shell` 0.2.161, local builds from the integration tree at
  `f9fb7320` (branch `oneplus-7t-pro` of
  [johannSo/omarchy-mobile-oneplus-7t-pro](https://github.com/johannSo/omarchy-mobile-oneplus-7t-pro/commit/f9fb7320a7a239befbc6257537219d51168e6dc9)).
  Its bridge, ION shim, runner, unit and the shell's
  `omamobile.fingerprint` plugin are byte for byte the ones in #931 and
  #932; the device package's build also carried uncommitted pop-up and
  Waydroid changes, which touch no fingerprint file, and the local version
  number. One fingerprint file differs:
  `vendor/modprobe.d/omamobile-fp-hotdog.conf` at `f9fb7320` has no
  `app_signed_names=gfp9558:fingerprint` line (added here in device-hotdog
  0.1.23, 2026-11-27), and the run kernel's `qcom_qseecom_compat` (built
  2026-11-20) has no `app_signed_names` parameter: its driver is from
  before linux-omamobile#283's signed-name check. So this run tests the
  capture cycle only, not the signed-name pair; that rests on the
  2026-11-27 RAM boot (§7).
- **C0:** passed. `omamobile-shell` 0.2.160, `omamobile-device-hotdog`
  0.1.28, no hand copies (every `omamobile.*` plugin a link into the
  package, `pacman -Qkk` clean).
- **C1:** passed. The running kernel's output directory is
  `out-hotdog-merge` (its `goodix-fp.ko` matched the phone's by sha256),
  not `out-hotdog-prtest2`. The module was built from that tree's own
  `goodix-fp.c` with only the `ev_ui_disappear` parameter and its table
  entry added: the copy in `ext-goodix-fp` also carries the PR branch's
  `of_device_is_compatible()` check, which is a second change. `W=1`
  clean. `ev_ui_disappear` reads 7; unlock worked on the old bridge as
  before (four rejects, then a match).
- **C2:** passed so far, 8 of 8 on the first touch (7 in a row, then the
  C4 unlock); the rest of the 20 come from everyday use. Per press:
  `ui_ready` 51-79 ms after the touch, always on the shell's presented
  frame (no "no frame from the shell"), touch to match 258-384 ms, `press
  ends` on every match. After the unlock `hbm` reads 0 and the state's
  `dim` 0. No HAL error. The shell package's `check()` failed on the phone
  under load in `test/keys.sh` (the delay-1 and overlapping power-key
  cases); `keys.sh` alone passed twice on the phone and the whole suite
  on the laptop (400 ok), so 0.2.161 was built with `--nocheck`.
- **C3:** skipped: with 8 of 8 there is nothing for the real battery
  temperature to improve, and it costs a reboot and an enrollment.
- **C4:** passed. Screen off 13:09:08-13:18:07: the lock's authenticate
  was cancelled after 30 s (`ERROR 5`), then nothing from the bridge or
  the HAL; the goodix-fp IRQ fired twice in the whole boot. The first
  unlock after the screen came on matched at the first touch (258 ms).
- **Seen on the way:**
  - "HBM off failed: Device or resource busy" at every screen-off: the
    panel driver clears HBM at unprepare and refuses the write while
    unprepared. Harmless; the bridge no longer writes it then (source and
    `prebuilt/`, for the next package build).
  - The HAL logs `fp_set_touch_irq_enable fail!` at every authenticate
    start and end: it writes a touch-IRQ switch of stock's touchscreen
    driver, which mainline doesn't have. Nothing waits on it.
  - The CDSP (`domain 3`) errors at the HAL's start, as before.
  - Five display bad boots in a row before C2 could run (CAMERA-NEXT §3,
    "bad RAM boot"), described there.
