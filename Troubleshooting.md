# Troubleshooting

## Root button does nothing

Check the root log. If the last line is `scheduled manual root attempt`, the
job is queued and runs within a few seconds; the status shows `Starting` until
then. The exploit runs in its own `:exploit` process.

If there is no new line at all, notifications may be blocked and the app may be
in a stopped state. Open the app once after installing.

## "Root already restored on this boot"

The per-boot success marker is set. That is expected after a successful run.
Reboot to get a fresh attempt.

## "Auto-root stopped after 3 failed boots"

The failure counter reached the limit. Tap **Root** to reset it and try again.
If it keeps failing, check the log and the native log in app files.

## Module loaded but verification failed

The app prints which part failed: su, enforcing, or registered.

| Failure | Meaning |
|---|---|
| `su` | The manager is missing or not recognised. Confirm the official BakaSU manager is installed and matches the LKM. |
| `enforcing` | SELinux was left permissive. Check the loader log for the policy fixup. |
| `registered` | Dynamic manager registration failed. `register rc=1` is common on this device; the tested path relies on the LKM's built-in manager signature. |

## zn-daemon is missing after boot

Check whether the stage marker matches the current boot:

```sh
su -c cat /data/adb/.ghostlock_stage_boot
su -c cat /proc/sys/kernel/random/boot_id
```

If they differ, the stages ran in an earlier boot and the marker is stale.

Also check that the ksud asset is the patched one:

```sh
su -c /data/adb/ksud --help
```

It must list `insmod`, and the loader must pass `--run-stages`.

## zygote_states stays 0

Expected on a cold boot. Zygisk cannot inject a zygote that is already running.
Restart the framework:

```sh
su -c /data/adb/ksud soft-reboot
```

Then check:

```sh
cd /data/adb/modules/zygisksu
./bin/zygiskd status
```

`zygote_states` should be `2`.

## The device panics

Stop and do not retry in a loop. A panic after module load usually means the
LKM does not match this kernel. Verify the vermagic:

```sh
su -c uname -r
modinfo bakasu-sparrow-targetcfg.ko
```

Rebuild the LKM against this device's kheaders and cold-boot test once.

## Boot loop after installing a module

Boot into Android safe mode, disable **Start on boot**, and remove the module
with the manager. The LKM's own safe mode also disables modules; that is
separate from NestLock.

## NestLock itself bootlooping

The failure counter pauses the automatic path after three attempts. If the
device still loops, boot safe mode and clear app data or uninstall the APK.

## Soft reboot leaves the headset at 5 fps

**Symptom:** after `ksud soft-reboot` (manager *Reboot → Soft reboot*), the
loading screen and the VR shell stutter badly. It does not recover.

Check the compositor:

```sh
adb logcat -d | grep PxrMetric | tail -3
```

A broken compositor reports `FPS=5/90` with `FrmLate=85`, while `FrmCpu` and
`FrmGpu` stay low (around 1.5 ms and 3.5 ms). Frames are cheap but almost never
submitted — the VR shell is starving, not slow.

**Cause:** `soft-reboot` is not a reboot. It runs `stop`, `post-fs-data`, then
`start`, so every Android service is torn down and restarted without the
boot-time ordering the VR stack expects. SurfaceFlinger, the panel and the GPU
all come back healthy (verified: display on, vsync 11111111 ns = 90 Hz, all
`com.pvr.vrshell` layers present), but Pico's VR compositor does not re-arm its
frame timing against reused display hardware.

**Not fixable from this app or the LKM.** It is vendor behaviour, not a fault in
ksud (which matches upstream KernelSU) or in the kernel module. These were tried
and did not help:

| Attempt | Result |
|---|---|
| Panel off/on (`KEYCODE_SLEEP` then `KEYCODE_WAKEUP`) | no change |
| A second `stop; start` | no change |
| Restart the QTI display composer | denied by SELinux, even for root |

**Workaround:** use a real reboot (`reboot` or manager *Reboot → Reboot*) on this
headset. It costs a few seconds more and leaves a working compositor.

## ADB shows "error: closed" during install

The headset's adb server sometimes drops large streamed installs. Retry with:

```sh
adb install --no-streaming -r app-cts-debug.apk
```

## Logs to collect before reporting a problem

```sh
run-as com.nestlock.app.cts cat files/root.log
run-as com.nestlock.app.cts cat files/profiles/bakasu/native.log
run-as com.nestlock.app.cts cat files/profiles/bakasu/status.txt
su -c dmesg | tail -200
adb logcat -d -s KernelSU
```

Include the APK hash, the payload hashes from `fetch.sh --check`, and the device
kernel release.
