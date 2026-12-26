<!-- SPDX-License-Identifier: MIT -->
# OnePlus 7T Pro cameras: what is left

Status 2026-11-13 (`boot_a` = `g8da458f2d9a9`, cameras load at boot). All
four sensors stream; the main IMX586 over C-PHY, the three back cameras
focus (SEMCO module: LC898217XC at 0x72/0x74, AK7374 at 0x0c), and
libcamera's software ISP runs on the GPU at about 60 fps once
`CONFIG_DMABUF_DEBUG` is off. The history and the evidence are in
[CAMERA-PLAN.md](CAMERA-PLAN.md) §7. This file lists the open work, each
item with what is known, what to do and how to tell it is done.

## 1. omacam: a lens table for this phone

omacam reads a lens table from `--lens-table` or
`~/.config/omacam/lenses.toml` and otherwise uses its built-in Pixel 7 Pro
table, so on this phone it takes the first back camera it finds (the IMX481
ultrawide) as the main one and leaves the IMX586 and the telephoto unused.

- **Now:** the table below is in the owner's `~/.config/omacam/lenses.toml`.
  With it, omacam offers 0.5x / 1x / 3x and previews the main camera at
  1992x1500.
- **To do (omacam repository):** ship per-device tables and pick one by
  the board's compatible (`/proc/device-tree/compatible`, first entry
  `oneplus,hotdog`), with the user's file still taking precedence. The
  table's ids are the libcamera ids (`cam -l`).
- **Done when:** a fresh user on this phone gets the three back lenses
  without a file in `~/.config/omacam`.

The table (zoom from OnePlus's published 35 mm equivalents, not
calibrated; preview/still are whole sensor modes, because the software
ISP crops and never scales):

```toml
device = "hotdog"
max_zoom = 10.0

[[lens]]
role = "main"
name = "Main"
id = "/base/soc@0/cci@ac4a000/i2c-bus@1/camera@1a" # Sony IMX586
zoom = 1.0
f_number = 1.6
focal_length_35mm = 26
preview = [1992, 1500]
still = [3992, 3000]
autofocus = true

[[lens]]
role = "ultrawide"
name = "Ultrawide"
id = "/base/soc@0/cci@ac4b000/i2c-bus@1/camera@1a" # Sony IMX481
zoom = 0.5
f_number = 2.2
focal_length_35mm = 13
preview = [4648, 3496]
still = [4648, 3496]
autofocus = true

[[lens]]
role = "tele"
name = "Telephoto"
id = "/base/soc@0/cci@ac4a000/i2c-bus@0/camera@10" # Samsung S5K3M5
zoom = 3.0
f_number = 2.4
focal_length_35mm = 78
preview = [2096, 1184]
still = [4200, 3120]
autofocus = true

[[lens]]
role = "front"
name = "Front"
id = "/base/soc@0/cci@ac4b000/i2c-bus@0/camera@10" # Sony IMX471
zoom = 1.0
f_number = 2.0
focal_length_35mm = 25
preview = [1920, 1088]
still = [1920, 1088]
autofocus = false
mirror = true
```

Follow-ups in the same area:

- The ultrawide has only its full 4656x3496 mode (`sony-fwtable` takes the
  modes from the owner's tables), so it previews 16 MP per frame. A binned
  mode from stock's tables (if they carry one) would make its preview
  cheaper.
- The IMX586's 8000x6000 mode is skipped (`link 1166396875 Hz not in the
  device tree`): adding that link frequency to the DT endpoint gives the
  48 MP still.
- Calibrate `zoom` and `axis` per lens on our own frames (CAMERA-PLAN of
  cheetah describes the method).

## 2. Front camera: the pop-up

P3-P5 passed on 2026-11-28, with drop protection from the accelerometer
(CAMERA-PLAN §7). device-hotdog 0.1.26 is installed on the phone and
`omamobile-hotdog-popup.service` is enabled, so the pop-up follows the
front camera from every boot. Left:

- **Faster drop detection:** `ssccli` streams at the SSC's default rate
  (about 26 Hz). libssc has a `sample-rate` property; a small client at
  100 Hz would cut the detection from about 0.1 s to about 0.06 s.
- **Done when:** after a reboot, the front camera rises and lowers five
  times in a row in omacam, picture upright and mirrored.

## 3. The random bad RAM boots

Three of the RAM boots of camera kernels went bad (two on 2026-11-05, one
on 2026-11-12; the log of the last is `logs/hotdog/badboot-*.log`, not
committed). A retry of the same image booted clean each time it was tried.
Signs of a bad boot:

- everything is late from the first second (ufshcd re-probes at 22 s,
  `scsi host0` at 38 s, the partitions at 76 s; a good boot reaches Arch at
  9 s);
- the display controller times out (`frame done timeout`, `ctl 1 reset
  failure`, `vblank wait timed out`): the panel shows noise like an old TV;
- UFS stops answering its link commands (`pwr ctrl cmd 0x17 ... completion
  timeout`, hibern8 enter), and every read after that fails at once
  (`hostbyte=0x07`, the UFS interrupt count frozen), so the root never
  mounts and the initramfs stays up with SSH.

Nothing is written in a bad boot (the root is never mounted), and `boot_a`
boots from ABL didn't show it until 2026-11-29 (below). The common factor of UFS and the display
failing together points at something shared: RPMh votes, the interconnect,
or the clocks ABL leaves running after its fastboot screen. The bad boot
of 2026-11-12 was sent within seconds of fastboot appearing, so the time
spent in fastboot is not the whole story.

**2026-11-29: a bad boot from `boot_a` (ABL), not a RAM boot**
(`7.3.0-rc6-omamobile-crypt1-gf3a11a5f5062`, log
`logs/hotdog/badboot-2026-11-29.log`, not committed). The owner saw a black
screen or TV noise at boot. ABL had started the phone on the charger
(`androidboot.mode=charger`, `startupmode=dc_charger`), so the initramfs was
in its charging wait (`omamobile-pinpad --charger`: dark, Power held 1 s
restarts). Late from the first second again (s6sy761 2 s, `scsi host0` at 4 s,
the storage guard about 80 ms per partition, `msm` bound at 14 s and
initialized at 51 s). UFS worked this time; the display did not: `SET_DISPLAY_ON
failed: -110` (DSI command DMA timeout) at 133 s, then `ctl 1 reset failure`,
`frame done timeout` and `drm_fb_helper_damage_work` stuck in
`drm_crtc_wait_one_vblank`. SSH answered after minutes (ping 2.4 s); no task
in D state, CPUs at normal clocks (1.5/2.0/1.6 GHz), about 40 °C. So it isn't
only RAM boots, and not only after fastboot: the 11-12 bad boot was
`startupmode=pwrkey` from fastboot, this one a charger start.

**2026-11-29: bad boots from `boot_a` (ABL), not RAM boots, five in a
row** (`7.3.0-rc6-omamobile-crypt1-gf3a11a5f5062`, `androidboot.mode=normal`,
the fingerprint runbook's reboots, FINGERPRINT-PLAN §8.5). Restarts tried:
one `systemctl reboot`, two sysrq `b` from the initramfs with the encrypted
root still locked, and one cold start (Power held until off); one clean
boot came between the first and the second. UFS was fine in all of them
(`scsi host0` at 7-8 s, no link errors), and `msm` initialized at 22-37 s.
The panel failed later: either its init (`sending COMPRESSION_MODE failed:
-110`, `sending dcs data c3 00 failed: -110`) at about 96-106 s, black
screen, or no init error and then `frame done timeout` from about 120 s,
with noise on the panel. Blanking and unblanking fb0 in the initramfs did
not bring the panel back (`intf1 ctl start interrupt wait failed`). The
boot after the owner's restart, following a few minutes in the bad state,
was clean. The phone had just run the shell's test suite for about 25
minutes. So it isn't only RAM boots, and not only after fastboot.

- **To do:** compare a good and a bad boot's `dmesg` (ufshcd and DPU probe
  times, `sync_state` messages, which clocks and regulators are on);
  try `fastboot boot` right after reaching fastboot versus after minutes;
  look at `/sys/kernel/debug/interconnect/` and the RPMh votes in a bad
  boot (it answers SSH).
- **Done when:** the cause is named and either fixed or avoided (for
  example, a rule for how RAM boots are done).

## 4. Smaller open points

- **LC898217XC status:** both chips read 0xb3 = 0x20 after power-up where
  stock polls for 0 (10 ms). The lens moves, so it is harmless, but the
  driver warns at every power-up. Find the bit's meaning or poll for the
  bits stock means.
- **Upstream:**
  - the s5k3m5 crop fix (`eaa88b840` on `omamobile-hotdog-af`);
  - the AK7374 support, the LC898217XC driver and the `v4l2-fwnode` change;
  - msm's handling of imported dma-bufs under `DMABUF_DEBUG` (the upstream
    "drm/msm: DMABUF_DEBUG fixes" series covers it); once that lands, the
    option can go back to its default.
- **Pixel 4 (same SoC and GPU):** it was said to need the CPU debayer too.
  Check its kernel for `CONFIG_DMABUF_DEBUG=y`; turning it off should give
  it the GPU path as well.
- **Colour and noise tuning:** the tuning on the phone comes from the
  owner's stock files and stays private
  (`~/android/reference/hotdog/tuning/`). The packaged files in libcamera
  have identity colour matrices. A public calibration needs our own colour
  chart captures, or a tool that derives the tuning from each owner's own
  image on the phone (as `tools/hotdog-camera-tables` does for the sensor
  tables).
