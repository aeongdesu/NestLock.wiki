# NestLock

NestLock restores per-boot root on the PICO 4 Ultra (sparrow) without touching
partitions, boot images, vbmeta, or the bootloader.

## How it fits together

```
GhostLock source  ->  libghostlock.so
BakaSU source     ->  ksud, bakasu-sparrow-targetcfg.ko, sparrow.bin
NestLock          ->  APK that runs them at boot
```

NestLock does not contain the exploit, the kernel module, or the su daemon.
Those are fetch-and-verify inputs. See [Payloads](Payloads).

## What the app does

At boot NestLock schedules a persisted job. When it fires it:

1. copies the LKM and ksud into app storage,
2. starts `libghostlock.so`,
3. GhostLock races the kernel and hands off to a root shell,
4. the root shell copies ksud to `/data/adb` and loads the LKM with
   `ksud insmod --run-stages`,
5. ksud runs `post-fs-data`, `services`, and `boot-completed` once per boot,
6. NestLock verifies su and SELinux before reporting success.

The main screen is deliberately small: title, Root button, Start on boot
switch, and the root log.

## Requirements

- PICO 4 Ultra, kernel `5.10.198-perf-gaaf872b28b70-ab117`
- The BakaSU/ReSukiSU manager APK installed
- Android 12 or newer

The manager is the official BakaSU build. NestLock does not re-sign it: the
LKM checks the manager APK signature, so replacing it breaks recognition.

## Start on boot

On by default. The switch only controls the automatic path.

Turning it off cancels the boot job and the watchdog. Manual **Root** still
works.

The vendor blocks third-party boot broadcasts, so the trigger is a persisted
`JobScheduler` job, not a `BOOT_COMPLETED` receiver. The receiver exists but
only schedules the job.

## Root log

The log lives at `files/root.log` inside the app sandbox, capped at 256 KB with
one rotated file. Long-press the **Root log** label to clear it.

It is separate from `SharedPreferences` on purpose: only a short status line is
stored there.
