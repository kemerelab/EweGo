# EweGo — working notes for Claude Code sessions

Animal-borne sensor wearable (collar or head-halter variants; sheep first):
Raspberry Pi CM4 on the eweSAW carrier with two USB
cameras (moving from CSI), u-blox ZED-X20P GNSS, BNO055 IMU, stereo mics,
MAX17048 fuel gauge. Plan and decisions live in the bring-up plan artifact:
https://claude.ai/code/artifact/828028de-6284-4f76-b3f8-3f5925ac1dfe

## How to work here

- **Test through GitHub Actions, never locally.** Push, tag a release
  (`gh release create vX.Y.Z --target collar ...`), and watch with
  `gh run list` / `gh run view <id>`. Do not run Docker or image builds on the
  developer's machine, and never install or update software on it.
- The image build (`.github/workflows/build-image.yml`) takes about 14 min:
  `check` job on every push, `image` job on `v*` tags. It downloads
  Raspberry Pi OS Lite arm64 (latest, currently Trixie), runs
  `image/inject-ewego.sh` (grows the image, copies `Firmware/` to
  `/opt/ewego`, runs apt in an emulated chroot, builds the patched uvcvideo
  module, edits config.txt), then publishes the image + `imager.json` to
  the release. Flash with Raspberry Pi Imager via
  `https://github.com/kemerelab/EweGo/releases/latest/download/imager.json`.
- No first-boot steps of any kind: everything is baked in at build time so
  a wearable works in the field with no network.
- Fast iteration for the web console without an image rebuild: scp
  `Firmware/webtest/ewego_webtest.py` to `/opt/ewego/Firmware/webtest/` on
  the wearable and `systemctl restart ewego-webtest`.
- Keep C ports byte-compatible with the existing CSV / .ubx / int64-µs
  timestamp outputs so `play_with_timestamps.py` keeps working.

## State (2026-11-13)

- Branch `collar` (renamed from `phase-a-image` on 2026-12-09; not merged to main; `unified-usb-csi` branches from it to add back CSI-camera support as an option). Releases v0.1.0 … v0.2.3
  built green. Test collar: hostname `ewego`, user `kemerelab`, web console
  at http://ewego.local:8080.
- Recording units (all installed, disabled until started): `ewego-record.target`
  = `ewego-cam@camera1/2` + `ewego-imu-usb` + `ewego-gps` + `ewego-audio` +
  `ewego-fuel`; `ewego-webtest` enabled. Wi-Fi/hostname/user via Imager
  customisation. (Phase A's `ewego-sensors`/`ewego-dualcam` units were
  removed 2026-11-12; see below.)
- GPS: data on UART4 (`/dev/ttyAMA4` @ 460800), module UART2 on GPIO 4/5 is
  unused and left as unpulled inputs (`gpio=4,5=ip,pn`). Nav rate lowered to
  5 Hz (`CFG-RATE-MEAS` 200). TP1 PPS on GPIO 6 → `/dev/pps0`
  (`dtoverlay=pps-gpio,gpiopin=6`). Config decoded in
  `Firmware/gps-test/CONFIGURING_HW.md`.
- USB cameras: MJPEG-only 1080p30. **Bandwidth wall**: the camera requests
  3060 B/µframe at every format; two cannot share the CM4's single USB 2.0
  bus (~6000 B/µframe). `quirks=128` is uncompressed-only on the 6.12
  kernel. Decision: patched uvcvideo with a `max_payload` cap (2048),
  built in the image chroot — see `image/uvcvideo/README.md`. Options
  "different camera" and "second USB bus" are not available.
- v0.3.1 = first image with the patched module, built green (image kernel
  6.18.34+rpt-rpi-v8; the injector follows whatever kernel the image has).
  Next: confirm on the collar (Bandwidth probe should log "capping
  requested bandwidth 3060 to 2048", drop test with both cameras PASS).
- v0.4.0 adds `ewego-cam` (`Firmware/uvccam/`, static C V4L2 recorder:
  MJPEG + int64 µs kernel timestamps + index + summary.json, exit 2 on any
  lost frame; `--device port:1.3` selects by hub port), units
  `ewego-cam@camera1/2` reading `/etc/ewego/cam-*.conf` (disabled; set the
  port: values for the collar's hub after `ewego-cam --list`). Bench next:
  single-camera 10 min run, then both units at once; compare the summary
  intervals with hwtimestamps=0/1.
- v0.4.3 (2026-09-09): Raspberry Pi Imager's cloud-init user-data ran apt at
  first boot (avahi-daemon install + package_upgrade) and replaced the kernel
  (6.18.34 -> 6.18.39), so the patched uvcvideo built for the image kernel
  was not loaded. Fixed in the image: cloud-init's package module is
  stripped from `cloud_final_modules` via
  `/etc/cloud/cloud.cfg.d/99-ewego-no-apt.cfg`, avahi-daemon is baked in,
  kernel packages are held. Reflash from v0.4.3 or later; never run apt on
  a wearable. Console has an "apt / first-boot history" button.
- 2026-09-09 bench PASS: two cameras 1080p30 simultaneously, 0 lost, with
  `max_payload=1900` (camera alt table 800/944/1280/1600/1984/2880/3060;
  2048 rounded up to 2880 and failed). 1900 is the image default from v0.4.4.
  Next: ewego-cam record test on both cameras, then a 10-minute run.
- v0.4.5 (2026-09-10): ewego-cam 0.2 (writer thread + steady writeback,
  overrun accounting) and UVC_URBS 5 -> 32 in the patched driver, after
  the recorder lost 5-9 frames per camera at each 5 s fdatasync while
  recording two cameras at 1080p30 to the SD card (v4l2-ctl to /dev/null
  was clean). Bench next: same record test on v0.4.5, then 10 min.
- USB IMU (2026-10-04): the hub_imu module (STM32F042F6P6 + BNO055 on a
  port of the camera hub; board in `Hardware/hub_imu/`,
  firmware in `Hardware/hub_imu/firmware/`) has its own
  workflow `hub-imu-firmware.yml` (gcc-arm-none-eabi on the runner, deps
  fetched by fetch-deps.sh, never committed; tags `hubimu-v*` release the
  .bin). Step 1 (hubimu-v0.1.0) enumerates as CDC console + HID, 12 KB
  flash. Flash via DFU through the hub (BOOT0 high at plug-in -> 0483:df11;
  afterwards the console's `dfu` command). dfu-util is in apt-packages.txt
  for the next image (v0.4.7 has it). Step 1 verified on hardware. Step 2
  (hubimu-v0.2.0) verified on hardware 2026-10-04: chip 0xA0, sys_status 5,
  gravity 9.8, euler follows motion; burst took 4-7 ms at 100 kHz. Step 3
  (hubimu-v0.3.0, 19.6 KB): I2C 400 kHz, TIM2 µs device clock, 100 Hz HID
  reports per `Hardware/hub_imu/firmware/src/report.h` (version, flags, seq,
  dev_ts_us, 46-byte burst, i2c_us, period_us), console stats/stream.
  Host: `Firmware/usbimu/ewego-imu-usb.c` (static C, finds hidraw by
  VID:PID 1209:0001, UART-era CSV columns + host_mono_us/dev_ts_us/seq/
  i2c_us/flags, summary.json with drift ppm, exit 2 on loss), unit
  `ewego-imu-usb` + `/etc/ewego/imu-usb.conf`, console "USB IMU" card.
  Image v0.5.1 carries all of it plus `Firmware/usbimu/bus-test.py`
  (IMU + cameras combined test; stdlib; also runs on macOS via IOKit ctypes
  + ffmpeg, where cameras are bus load only, and on any Linux). Mac bench
  2026-10-05: IMU 100.0 Hz, 0 lost, 9992-10008 us intervals under two-camera
  load. `image/uvcvideo/build-host-module.sh` builds the patched driver on
  any Debian/Ubuntu kernel (e.g. the user's Ubuntu guest in Parallels);
  patch verified against mainline v6.8/v6.14/v6.17 in CI.
- **Collar PASS 2026-10-05:** bus-test.py on v0.5.1: both cameras 600/600
  frames at 1080p30, IMU 100 Hz 0 lost, one bus. Cameras were on hub ports
  1.3 and 1.4 on the hand-wired hub; on hub_cam (in use since 2026-11-12)
  they are `port:1.1` / `port:1.3`.
  udev makes -usb- and -usbv2- by-path links per camera; listings dedupe
  by device node (1d5267b).
- **2026-10-06 production run:** all three units together: 7.5 min clean
  (12.9k frames per camera, 0 lost, 0 overruns, write stalls up to 1.2 s
  absorbed), then the whole hub re-enumerated when the collar was moved
  (`usb 1-1` = hub upstream; user suspects a cold joint on the USB-C cable,
  fixing it next). IMU had 44 lost in 3 gaps (~0.1%: host late polling the
  HID endpoint; watch it). Cameras fell to 24.4 fps in dim light
  (exposure-auto-priority). Fixes in v0.5.3: ewego-cam 0.3 holds the rate
  and waits for its device after a reset; ewego-imu-usb 0.2 waits too;
  units word-split $EXTRA_ARGS. Next: repeat the 10-minute run on v0.5.3
  after the cable fix, open a recording in play_with_timestamps.py, then
  Phase C (GPS/fuel/UART-IMU in C, systemd target).
- 2026-10-30: hub_imu and hub_cam boards copied from the old USB-IMU repo
  (github.com/ckemere/usb-imu keeps their history) into `Hardware/`; each
  has README.md + NOTES.md. hub_cam is laid out, not fabricated; on it the
  cameras move to hub ports 1/3 (expect `port:1.1`/`port:1.3`). The image
  build now ignores `Hardware/**`.
- 2026-11-12: `ewego-sensors` on the collar failed with "Control
  FrameDurationLimits is not advertised by libcamera": with no CSI cameras,
  libcamera handed Picamera2 the USB webcams through its UVC pipeline. The
  USB setup is now the default: `ewego-record.target` wants
  `ewego-cam@camera1/2`, `ewego-imu-usb`, `ewego-gps`, `ewego-audio`
  (record_audio.py/arecord), `ewego-fuel` (new `Firmware/fuel_gauge/
  log_fuel_gauge.py`); members are `PartOf=` the target. `ewego-sensors`
  and `ewego-dualcam` units, `python3-picamera2`, the imx708 overlays and
  `gpu_mem=256` are gone from the image (scripts stay in Firmware/ for
  reference). v0.6.1 shipped cam confs port:1.1/1.3 (hub_cam; the hand-wired hub was
  1.3/1.4, which v0.6.0 shipped and recorded only one camera on the collar).
  v0.6.2: ewego-cam 0.4 adds `--device auto:N[/M]` (Nth camera by hub-port
  order, waits for a stable set of M, falls back to what is there after
  --wait) and the confs default to auto:1/2 / auto:2/2, so no hub port is
  hard-coded anywhere. Console: Recorder card
  drives the target; the unit regex now allows the `.target` dot.
- v0.6.3 (2026-11-13): ewego-imu-usb 0.3 is two-threaded (reader on the
  hidraw node + RAM ring of 8192 + writer; `--rt` SCHED_FIFO for the reader,
  on by default in imu-usb.conf) after 0.2 lost 480 samples in 9 gaps over
  313 s on the collar: host stalls (drift spikes to -4800 ppm, stats
  intervals stretching) while its CSV write blocked on the SD card under
  camera load; the kernel buffers only 64 reports per hidraw reader. Ring
  overruns are counted and fail the exit code. Both C recorders take
  `--live /run/ewego` (newest JPEG <= 5/s + counters JSON for the cameras,
  counters + last 64 samples at 10 Hz for the IMU; files removed at exit)
  and `--preview` (live files only, no recording). Console: `/live` field
  dashboard (two cameras with per-camera 180° flip, view rate 0.5–5 fps
  with measured kB/s, 100 Hz IMU traces on canvas, GPS from the logger's
  .ubx tail, battery/PPS/units, preview start/stop with a 90 s idle
  timeout, start/stop recording, shutdown/reboot); SSE at
  `/api/live/events`, multipart at `/api/live/cam/<name>?fps=`; POST
  `/api/preview/start|stop`, `/api/power/poweroff|reboot` (stop target ->
  sync -> systemctl). `Firmware/tools/ewego-check.py` validates a run
  (console "Check last run"). Bench next: reflash v0.6.3, 10-minute run,
  ewego-check PASS with IMU 0 lost / 0 overruns, live page on a phone.
- v0.6.4 (2026-11-14): ewego-cam 0.5.1, the live JPEG was never written
  (first-frame check started at INT64_MIN and overflowed); live page
  cameras are plain `<img>` multipart streams (a fetch() reader showed
  nothing in the field browser) with the sent kB/s counted on the wearable.
  Live page confirmed working on the collar.
- v0.6.5 (2026-11-14): `ewego-imu-uart` (`Firmware/imuuart/`, C port of
  log_imu_data.py: BNO055 UART protocol on ttyAMA5, NDOF, one 46-byte
  burst per 100 Hz tick, 0x07 retried, reader/writer threads, `--rt`,
  `--live`, `--preview`; CSV = the 28 UART-era columns + host_mono_us,
  tick_mono_us, seq, xfer_us, flags; summary mirrors lost/gaps so
  ewego-check treats both IMUs alike), unit `ewego-imu-uart` in the target
  with `/etc/ewego/imu-uart.conf`. Live page: second IMU panel, "Swap
  cameras" (camera2 left, remembered in the browser). Console's UART IMU
  test refuses while the unit or preview owns the port. Bench next: the
  UART IMU under systemd (chip id retries at boot, 100 Hz with 0 read
  errors), then both IMUs side by side on the live page.
- v0.6.7 (2026-11-14): the C recorders create their output path like
  mkdir -p and the image ships /opt/ewego/recordings (ewego-imu-uart exited
  1 on a fresh card). **hub_imu drops every other sample (hubimu-v0.3.0 on
  the collar, 2026-11-14):** the BNO055 burst now takes 9.5 ms (console
  `stats`: "i2c burst max 9762 us"; was 1-7 ms in earlier notes), the
  firmware's I2C wait loop did not service USB, so the host's fetch of the
  previous report was only noticed after the next burst and that report
  found the endpoint busy and was dropped: 26% lost, all single-sample
  gaps, every received report flagged "host not polling", with nothing
  else on the bus. Fix hubimu-v0.3.1: `bno055_yield()` (tud_task) inside
  `wait_flag`, a report that finds the endpoint busy is held and sent on
  the next main-loop pass (`held` counter in `stats`), DROPPED only when
  the held one is overwritten. After a module reset the burst was 5.25 ms
  and the stream clean (0 lost / 20 s) on the old firmware, so the trigger
  was the BNO055 drifting into a slow-stretching state during a 65-minute
  session; cause unknown, a reset recovers it. ewego-check and the live
  page warn when i2c_us_max > 8 ms. The console `dfu` command reboots the
  module but it comes back in the application (bootloader jump does not
  take on this board): flash with BOOT0 high at plug-in.
- 2026-11-18 robustness programme (`ROBUSTNESS.md`, R1–R41): audit found the
  recorders could stop writing without exiting (no ferror/fdatasync, cam write
  error only at exit), ~30 s of IMU CSV / cam index lost per power cut,
  summaries only at clean exit, the UART BNO055 reset-into-CONFIG read as
  valid zeros (likely the v0.6.5 "freeze"), the console owning devices
  (preview spawned by it, no exclusive opens), no boot autostart, no
  low-battery shutdown, unbounded journal, audio wrapper SIGKILLing arecord,
  gps_logger exit 0 on failure. Five parallel agent lanes implemented and
  were merged: ewego-cam 0.6.0 (exit 4 on output error, writeback for
  index/timestamps, truncate to the last good frame, periodic `in_progress`
  summary, housekeeping on the writer thread, port lock files
  `/run/ewego/port-*.lock`, `-2` session suffix, watchdog fed by real writes,
  `--source FILE` replay for tests); `Firmware/common/ewego-rec.{c,h}`
  shared by ewego-imu-usb 0.4.0 / ewego-imu-uart 0.3.0 (fdatasync 2 s, exit 4,
  periodic summary, TIOCEXCL, POLLOUT deadline, EOF -> exit 3, CONFIG-mode
  detection + re-init with flag bit1, Type=notify + WatchdogSec=30); console:
  preview as `ewego-preview*` units with asymmetric exclusion (recorder
  `ExecStartPre=-systemctl stop <preview>`, preview `ExecStartPre` refuses
  while the recorder is active/activating; no `Conflicts=`), POSTs need
  `X-EweGo: 1`, honest RECORDING badge (`recording_ok`, `recorders{}`),
  socket timeouts/stream cap, battery from the fuel CSV; image:
  `ewego-autostart.service` starts the target when `/boot/firmware/
  ewego-record` exists (a Condition on the target does not stop its Wants=),
  fuel logger low-battery `systemctl poweroff` (SOC<8 % and V<3.5 for 30
  samples, `fuel.conf`), journald capped 100M, `--stats 30`, arecord run
  directly by `ewego-audio-record` on the voicehat card, `ewego-check-space`
  as `ExecCondition=` (ExecStartPre + RestartPreventExitStatus does not
  work), gps_logger exit 1/3 + flush/fsync + TIOCEXCL; `tests/` (stdlib
  unittest, 130 tests, pty fake BNO055, FIFO HID feeder, synthetic sessions,
  console fixtures) run by the CI `Tests` step. All exit codes: 0 ok, 1
  setup/device, 2 lost/flagged, 3 stalled/device gone, 4 output error.
  TIOCEXCL is waived for root (all our processes), so unit state is the real
  exclusion. Not yet on hardware: needs an image tag (v0.7.0) and the bench
  list in ROBUSTNESS.md / the lane reports. Lane D (R38–R41) = check tool and
  console integration of the new keys: merged the same day. ewego-check
  exits 0 PASS / 1 WARN / 2 FAIL / 3 nothing to check, reads `in_progress`
  summaries ("run not complete"), groups a restarted recorder into the same
  run (within 60 s of the run start or before its last session ended), FAILs
  on exit 4 / writer_error. Console starts the target with `--no-block` and
  the badge follows progress; `ewego-imu-usb --wait N`; UART
  `overruns_retried`. Image v0.7.0 tagged from fc29d13+lane D for the bench.
- After that (Phase C): C port of GPS (with NAV-PVT validity flags and a
  configurable NTRIP host), fuel gauge with low-battery shutdown.
- Known limits: NetworkManager still in use (SD corruption after power
  loss, bug 001, until low-battery shutdown lands); no RTC on the CM4.
  (NTRIP is no longer hard-coded: `--ntrip HOST:PORT/MOUNT` with a 5 s
  connect timeout, set via NTRIP_ARGS in /etc/ewego/gps.conf, default off.)
