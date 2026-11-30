<!-- SPDX-License-Identifier: MIT -->
# Waydroid camera plan (hotdog): the four cameras inside Android

**Status (2026-11-28): works on the phone in Waydroid's single-window
mode** (`MULTI_WINDOWS=false`): Android lists the three back cameras and the
front camera with their facing, and Open Camera shows the main camera's
preview (`7.3.0-rc6-omamobile-crypt1-gf3a11a5f5062`). In multi-window mode a
camera preview crashes Waydroid's display (section 6), so `omamobile-waydroid
camera on` warns there. Packages `omamobile-waydroid` 0.1.7 (the bridge
`omamobile-waydroid-camera`, the provider patch
`omamobile-waydroid-camera-hal`, a unit, a udev rule, `omamobile-waydroid
camera on|off|status`) and `omamobile-device-hotdog` 0.1.28 (the camera
list). The kernel module is v4l2loopback 0.15.4, built out of tree by
`tools/build-v4l2loopback`; no kernel change. The runbook (W-C0 to W-C7)
is in section 5.

**Goal.** Android apps in Waydroid see the main, ultrawide and telephoto
cameras as back cameras and the pop-up as the front camera, take pictures
and video with them, and the pop-up rises only while an Android app uses
it. The phone's own camera nodes stay out of the container.

```
Android app --Camera2/CameraX--> cameraserver
   +-- external/0  the image's USB camera provider (patched: BACK)  -> /dev/video60-62
   +-- external/1  a second copy (patched: FRONT, own config)       -> /dev/video63
        (MJPEG 1280x960 @30, v4l2loopback; only these four nodes are in the container)
/dev/video6N writing end: omamobile-waydroid-camera (host, root)
   on "Android streams" (v4l2loopback CLIENT_USAGE event):
   libcamerasrc (simple pipeline, GPU software ISP) -> videoconvertscale
     -> videoflip -> jpegenc -> write()
   the pop-up follows the front sensor (omamobile-hotdog-popup, unchanged)
```

## 1. Facts

| What | Source |
| --- | --- |
| Waydroid's vendor image `lineage-20.0-20261022-MAINLINE-waydroid_arm64` (sha256 `89d5fb9a…`, as Waydroid's update server lists it) has one camera driver: `android.hardware.camera.provider@2.7-external-service` (instance `external/0`) with `/vendor/etc/external_camera_config.xml`. No `camera.v4l2.so`, although Waydroid's `lxc.py` sets `ro.hardware.camera=v4l2` on MAINLINE images | the image, read with debugfs and a read-only loop mount on the laptop; Waydroid's `tools/helpers/lxc.py`, `android_device_waydroid_waydroid/device.mk` |
| The provider and its device libraries are 32-bit ARM (`/vendor/lib/camera.device@3.4-external-impl.so` and the 3.5, 3.6 and provider libraries); the kernels have `CONFIG_COMPAT=y` | `file`; `out-hotdog-crypt/.config` |
| Android 13's provider accepts only `V4L2_PIX_FMT_MJPEG` (and Z16 depth) with discrete frame sizes and intervals, finds `/dev/video*` once at start and then by inotify, and asks for `NumVideoBuffers` buffers (fails if it gets fewer) | AOSP `android13-release` `camera/device/3.4/default/ExternalCameraDevice.cpp` (`kSupportedFourCCs`), `ExternalCameraDeviceSession.cpp`, `provider/2.4/default/ExternalCameraProviderImpl_2_4.cpp` |
| It reports `ANDROID_LENS_FACING_EXTERNAL` for every camera, a constant in `initDefaultCharsKeys()`; one `Orientation` for all its cameras; `<ignore><id>N</id>` skips `/dev/videoN` | the same files; `ExternalCameraUtils.cpp` |
| In the image's build the facing constant is one Thumb instruction, `movs r0, #2` at file offset 0x23b9a, between `movs r1, #5` and `movt r1, #8` (tag 0x80005, `ANDROID_LENS_FACING`) before `CameraMetadata::update` | `llvm-objdump` of the image's library |
| The service binary holds the instance name as the string `external/0`, once; the device library holds `/vendor/etc/external_camera_config.xml`, once | `strings -t x` |
| Waydroid applies no camera patches of its own | `android_vendor_waydroid` (`lineage-20`): only `libcameraservice: Use listByInterface` |
| v4l2loopback 0.15.4: with `exclusive_caps` and `keep_format`, a device with a streaming writer shows only `VIDEO_CAPTURE`, one format, one discrete size and frame interval; a writer gets the `CLIENT_USAGE` event (count 1 at a reader's STREAMON, 0 at its STREAMOFF or close); buffers are `max_buffers` of 4 bytes a pixel for MJPEG (4.9 MB at 1280x960) | its source; and on the laptop (below) |
| Our cameras: main IMX586 1992x1500, ultrawide IMX481 4648x3496 (its only mode), telephoto S5K3M5 2096x1184 or 4200x3120, front IMX471 1920x1088, all through the simple pipeline's software ISP on the GPU, which crops and never scales | [CAMERA-NEXT](CAMERA-NEXT.md) §1 |

**On the laptop (2026-11-28, kernel 7.3.4, v4l2loopback 0.15.4 from the
distribution; the bridge's code with `videotestsrc` and `avenc_mjpeg` in
place of `libcamerasrc` and `jpegenc`, which the laptop lacks):**

- the bridge makes `/dev/video60-62` as `root:1006 0660` with no ACL (the
  udev rule loaded from `/run/udev/rules.d`); the desktop user's `v4l2-ctl`
  gets "Permission denied";
- `v4l2-ctl --list-formats-ext` shows exactly `MJPG`, `Discrete 640x480`,
  `Discrete 0.033s`; device caps are Video Capture only;
- a reader's STREAMON starts the camera's pipeline ("Android streams"), its
  close stops it; 30 of 30 frames read are JPEGs (SOI markers), the first
  ones the placeholder;
- a camera whose pipeline can't be built (an element missing) still serves
  the placeholder at 10 a second, so the reader doesn't hang;
- SIGTERM removes the devices and empties the LXC include;
- the provider patch on the image's own files: the BACK copy differs from
  the image in one byte (offset 0x23b9a, 2 to 1); the FRONT copy in 11
  (0x23b9a to 0, and the config path); the front service in one (`external/0`
  to `external/1`).

## 2. Design

**Why a loopback device and not the camera nodes.** Android's provider
reads MJPEG. Our nodes are raw Bayer from CAMSS and need libcamera's
software ISP, sensor controls and the pop-up. Binding them would also hand
Android's root the camera hardware (omamobile-waydroid-harden removes them
on purpose). A v4l2loopback device carries finished JPEG frames and nothing
else.

**When the cameras run.** The bridge holds each device's writing end from
the container's start (Android's provider looks for devices only then) with
a placeholder frame, and starts the real camera only between a reader's
STREAMON and STREAMOFF. While Waydroid freezes the container (no Android
window on screen) the bridge stops the cameras even if an app left a stream
open, so the pop-up goes down; they start again at the thaw.

**Back and front.** `omamobile-waydroid camera on` makes patched copies of
the user's own vendor image's files in Waydroid's overlay
(`omamobile-waydroid-camera-hal`, as `omamobile-waydroid mesa` does for
Mesa): the image's provider with the facing constant BACK, and a second
instance `external/1` (a copy of the service with its instance name
changed, started with `LD_LIBRARY_PATH=/vendor/lib/omamobile-front` so it
loads a FRONT copy of the device library whose config path is
`/vendor/etc/external_camera_front.xml`), plus its init `.rc` and the
image's device manifest with `external/1` added (a separate VINTF fragment
broke Android, section 6), and previews in `YCBCR_420_888` instead of YV12. The bridge writes both configs at every start: the back provider
skips the front camera's device, the front provider the back ones, each with
its own `Orientation`. Each patch is found by its instruction pattern and
must match exactly once, or nothing is written. Without the patch (a vendor
image whose code differs) the cameras still work, all as external cameras;
CameraX's default back and front selectors then find none.

**Formats.** One MJPEG size for every camera, 1280x960 at 30 fps, scaled on
the CPU (`videoconvertscale`, four threads) and encoded by `jpegenc`
(libjpeg-turbo); 16:9 modes are cut to 4:3 by the software ISP (front
1440x1080, telephoto 1576x1184), which narrows their view a little. The
ultrawide's only mode is 16 MP, so it will run slower than the others.
Android re-encodes stills from these frames: photos are 1280x960.

**Isolation.** The devices are made only while the service runs; the udev
rule and the bridge give them to root and Android's camera group (gid 1006;
the container is privileged, so its ids are the host's), mode 0660, without
the seat's uaccess ACL. The LXC include lists each device by its own
major:minor, and `omamobile-waydroid-harden verify` refuses the container's
start if any line in it is not one of our loopback devices by sysfs (a
virtual device with our name), so a CAMSS or sensor node can't be added
there. The module is loaded with `devices=0`; devices are added and removed
through `/dev/v4l2loopback`.

**Other phones.** Nothing changes: the unit needs a camera list (shipped
only by `omamobile-device-hotdog`) and the owner's
`/etc/omamobile/waydroid-camera-enable`, and the camera include is added to
the LXC config only where a camera list exists.

## 3. Files

| File | What |
| --- | --- |
| `packages/omamobile-waydroid/lib/omamobile-waydroid-camera` | The bridge (`run`), `check-conf`, `android-conf`, `pipeline NAME`, `lxc-verify` |
| `packages/omamobile-waydroid/lib/omamobile-waydroid-camera-hal` | `patch VENDOR_IMG`, `remove`, `status`: the back and front providers in the overlay |
| `packages/omamobile-waydroid/systemd/omamobile-waydroid-camera.service` | Before and part of `waydroid-container.service`, which `Wants=` it |
| `packages/omamobile-waydroid/udev/72-omamobile-waydroid-camera.rules` | root:1006 0660, no uaccess, for devices named `Omamobile Waydroid *` |
| `packages/omamobile-waydroid/lib/omamobile-waydroid-harden` | Adds and checks the camera include |
| `packages/omamobile-device-hotdog/waydroid/cameras.conf` | The four cameras: libcamera ids, source sizes, flips, facing |
| `tools/build-v4l2loopback` | The module for a kernel build, into `out/v4l2loopback/<release>/` |

On the phone: the module at `/var/lib/omamobile/modules/<release>/v4l2loopback.ko`
(outside `/usr/lib/modules`, so `modules-push` never meets a hand-installed
module), the LXC include at `/var/lib/omamobile-waydroid/lxc-camera.conf`, the
overlay files under `/var/lib/waydroid/overlay/vendor/`.

## 4. Open questions the runbook answers

- Does Android's provider take our devices as they are (formats, buffer
  count, the placeholder at first), and does `LD_LIBRARY_PATH` reach the
  front service's library through Android 13's linker namespaces?
- Which flips make each camera upright (`flip` per camera, `orientation`
  and `front_orientation`); the defaults are guesses from the mounting.
- Does the soft ISP give 1440x1080 and 1576x1184 cuts (else libcamera
  adjusts the size, the caps don't match and the bridge logs an error)?
- Frame rates and CPU load per camera; the ultrawide's rate at 16 MP.
- Behaviour when omacam holds a camera that Android asks for (expected: the
  placeholder, "the camera did not start").

## 5. Runbook

Every step runs with the owner at the phone. The phone answers SSH only
while unlocked with **SSH & network** chosen (USB-LOCK-PLAN). Nothing here
reboots, flashes or writes outside `userdata`. Rollback for the whole plan:
`sudo omamobile-waydroid camera off`, `sudo systemctl restart
waydroid-container`, then `rmmod v4l2loopback` and the package downgrade.

**W-C0, read-only (risk: none).**
```sh
tools/phone-ssh 'uname -r; zcat /proc/config.gz | grep -E "^CONFIG_(COMPAT|VIDEO_DEV)="; \
  pacman -Q waydroid omamobile-waydroid omamobile-device-hotdog python-gobject gst-plugin-libcamera gst-plugins-good gst-plugins-base; \
  ls /var/lib/waydroid/images; systemctl is-active waydroid-container; cam -l'
```
Expect: the release `tools/build-v4l2loopback` built for (else build it
for this one), `COMPAT=y`, `VIDEO_DEV=m`, the GStreamer packages present
(else install them first), four cameras in `cam -l`. Stop if the release has
no matching kernel build on the laptop.

**W-C1, the module (risk: low; announce nothing, no screen effect).**
```sh
tools/build-v4l2loopback ~/omamobile-kernel/out-<that build>
tools/phone-ssh 'install -Dm644 /dev/stdin /var/lib/omamobile/modules/$(uname -r)/v4l2loopback.ko' \
  < out/v4l2loopback/<release>/v4l2loopback.ko
tools/phone-ssh 'modprobe videodev && insmod /var/lib/omamobile/modules/$(uname -r)/v4l2loopback.ko devices=0 \
  && ls -l /dev/v4l2loopback && dmesg | tail -3 && rmmod v4l2loopback'
```
Expect: `/dev/v4l2loopback`, a clean load and unload. Stop on any oops or
"disagrees about version of symbol". Rollback: `rmmod v4l2loopback`.

**W-C2, the packages (risk: low).** Build and install `omamobile-waydroid`
0.1.7 and `omamobile-device-hotdog` 0.1.28 (the port's local-repository flow).
Expect: `omamobile-waydroid camera status` says "cameras: off" and lists
the four cameras (`check-conf`); `/usr/lib/udev/rules.d/72-omamobile-waydroid-camera.rules`
exists. Rollback: the previous packages.

**W-C3, the bridge without Android (risk: low; the pop-up may move).**
Announce: the front camera may rise once.
```sh
sudo touch /etc/omamobile/waydroid-camera-enable
sudo systemctl start omamobile-waydroid-camera   # the container stays stopped
ls -l /dev/video6*; cat /var/lib/omamobile-waydroid/lxc-camera.conf
sudo v4l2-ctl -d /dev/video60 --list-formats-ext
sudo v4l2-ctl -d /dev/video60 --stream-mmap=4 --stream-count=60 --stream-to=/tmp/main.mjpeg
sudo v4l2-ctl -d /dev/video63 --stream-mmap=4 --stream-count=30 --stream-to=/tmp/front.mjpeg
journalctl -u omamobile-waydroid-camera -b --no-pager | tail -20
```
Expect: four nodes `root 1006 crw-rw----`, the include lists four pairs,
`MJPG Discrete 1280x960 30 fps`, the main camera's log "Android streams:
starting", then "stopped after N frames", the pop-up up during the second
read and down after. Copy `/tmp/*.mjpeg` to the laptop and look at a frame
(`ffmpeg -i main.mjpeg -frames:v 1 main.png`). Stop if a stream hangs or a
frame is grey only (the placeholder: read the log). Repeat for 61 and 62.
Rollback: `sudo systemctl stop omamobile-waydroid-camera`.

**W-C4, the providers (risk: low; writes only Waydroid's overlay).**
```sh
sudo omamobile-waydroid camera on
sudo omamobile-waydroid camera status
```
Expect: "back and front providers: installed". Stop if the patch refuses
(the image's code differs): the cameras then stay external; record the
vendor image's date. Rollback: `sudo omamobile-waydroid camera off`.

**W-C5, Android (risk: low; Waydroid restarts).** Announce: Android
restarts.
```sh
sudo systemctl restart waydroid-container   # the bridge starts first
sudo waydroid shell -- dumpsys media.camera | grep -E 'Camera [0-9]+|Facing|Orientation|Number of camera'
sudo waydroid shell -- logcat -d -s ExtCamDev ExtCamPrvdr CamPrvdr CameraService | tail -40
```
Expect: four cameras, ids 160-162 facing BACK orientation 270, 163 facing
FRONT orientation 270. Stop if none appear: the provider's log names the
reason (formats, buffers, the VINTF entry, or the front service's
library). If only the front provider fails, `camera off`, then `on` without
it is not offered: record the log and leave the cameras off.

**W-C6, apps (risk: low; the pop-up moves).** In an Android camera app
(Open Camera from F-Droid): switch through the four cameras, take a photo
and a short video with each; open the front camera five times. Expect: the
picture upright in portrait and landscape, the pop-up up only while the
front camera is open; `journalctl -u omamobile-waydroid-camera` shows each
start and stop. Wrong orientation: change `flip` (or `orientation`,
`front_orientation`) in `/etc/omamobile/waydroid-cameras.conf` (a copy of
the packaged list) and restart the container. Then a CameraX app (any QR
scanner) finds the back camera by itself. Leave the app, wait for the
container to freeze: the log says "container frozen: cameras off" and the
pop-up goes down.

**W-C7, numbers (risk: none).** Per camera: frames per second at the
reader (`v4l2-ctl --stream-mmap` prints them), the bridge's CPU
(`top -p $(pgrep -f omamobile-waydroid-camera)`), and the time from opening
the camera to the first real frame. Record them below with the date and
`uname -r`.

## 6. Results

**2026-11-28, `7.3.0-rc6-omamobile-crypt1-gf3a11a5f5062`, vendor image
`lineage-20.0-20261022-MAINLINE`.** W-C0 to W-C5 passed; W-C6 in part.
Each problem below was found on the phone and fixed in the tools or the
packages before the next step:

1. **v4l2loopback module:** built against `out-hotdog-merge` (its `.config`
   matches `/proc/config.gz`), loads and unloads cleanly.
2. **The bridge alone (W-C3):** four devices `root 1006 0660`, `MJPG Discrete
   1280x960 30 fps`; 60 frames read from each of the four cameras, real
   pictures. libcamera gave the 4:3 cuts (1440x1080 front, 1576x1184 tele).
3. **The front provider's VINTF fragment broke Android:** libvintf refuses
   a second `android.hardware.camera.provider` 2.7 entry ("Conflicting major
   version"), and one refused fragment invalidates the whole device
   manifest, so no HAL could register: keymaster, audio, configstore,
   health, cas and both camera providers aborted and Android didn't finish
   booting. Fixed: `external/1` is added to the image's own `manifest.xml`
   in the overlay, and `omamobile-waydroid-camera-hal check` removes that
   copy whenever the vendor image changes.
4. **The front service still registered as `external/0`:** `main()` builds
   the name from "external" in read-only data plus "/0" from one `movw r2,
   #0x302f`; patching the string alone did nothing. Fixed: that `movw`
   becomes `#0x312f`. Android then lists `external/0` (three cameras, Back,
   orientation 90, 270 since point 9) and `external/1` (one camera, Front, orientation 270).
5. **Camera1 refused every camera** ("generated preview size list is
   empty"). Waydroid's libmedia looks for media profiles in `product/etc`,
   `odm_extra/etc`, `vendor_extra/etc` and `odm/etc`, never `vendor/etc`
   (strace of cameraserver), so it used built-in profiles whose video
   encoders stop at 352x288, and Camera1 found no video size. Fixed: the
   bridge writes `odm/etc/media_profiles_V1_0.xml` (`/odm/etc` is
   `/vendor/odm/etc`) with encoders up to the camera size.
6. **The provider refused v4l2loopback's buffers** ("V4L2 buffer size:
   4915200 looks invalid. Expected maximum size: 2457600"): v4l2loopback
   sizes MJPEG at 4 bytes a pixel and ignores the writer's sizeimage. Fixed:
   `tools/v4l2loopback/0001-*` makes it 2 bytes a pixel.
7. **The preview crashed Waydroid's display in multi-window mode.** The
   provider gives a preview stream YV12 buffers; surfaceflinger can't import
   YV12 here ("Failed to create a valid texture"), and in multi-window mode
   Waydroid's hwcomposer hands every layer to Hyprland as a dmabuf with one
   plane. Hyprland advertises no YUV format at all (Waydroid's
   `waydroid.modifiers.*` properties list only RGB, R8, R16 and GR88
   formats), the buffer is never created, the attach that follows is a
   protocol error ("unknown object (40), message attach"), and the composer
   aborts; surfaceflinger follows and Android hangs on its boot animation.
   The provider patch now also gives previews `YCBCR_420_888` (NV12 here),
   which surfaceflinger can composite, but multi-window mode crashed the
   same way with it. **In single-window mode** (surfaceflinger composites,
   Hyprland gets one RGB buffer) the preview shows and nothing crashes.
   This applies to any YUV layer in multi-window mode, video in a
   SurfaceView too.
8. A host-side `strace` attached to cameraserver made Android's
   `crash_dump64` fail to ptrace and recurse (1,734 processes, about 9
   coredumps a second, each a desktop notification) until they were killed
   with `pkill -9 -x crash_dump64`. **Never attach strace to a container
   process that may crash**; reading `newfstatat` this way was what found
   point 5.
9. **Photos in Open Camera came out upside down** (the owner). The back
   provider said orientation 90, a guess from the vendor's roll; but every
   sensor reads out the same way up (device tree rotation 90 on all four)
   and a frame needs a 270 degree clockwise turn to stand upright, as omacam
   turns them (CAMERA-PLAN §6, "Orientation"). Waydroid has no sensors (its
   sensors service finds no HAL module), so Open Camera's device rotation
   stays 0 and a photo gets the camera's orientation alone, like the
   preview. Fixed in device-hotdog 0.1.28: both providers say 270, and the
   ultrawide's half-turn flip (from the vendor's roll of 270, which the DT
   no longer uses) is gone.

**Open:** flips per camera, the other three cameras in an app, photos and
video, frame rates and CPU (W-C6, W-C7). The bridge used about 150 % CPU
while the main camera streamed.

**Multi-window mode, the real fix:** Waydroid's hwcomposer
(`android_hardware_waydroid`, `hwcomposer/gralloc_handler.cpp`,
`create_dmabuf_wl_buffer`) would have to keep YUV layers from Hyprland:
either convert them to RGB on its EGL thread before attaching, or leave them
to surfaceflinger and show the client target in multi-window mode. It needs
a rebuild of `hwcomposer.waydroid.so` (a LineageOS 20 tree with Waydroid's
manifests; the HIDL interfaces it links make a standalone build impractical)
and is an upstream change for Waydroid.
