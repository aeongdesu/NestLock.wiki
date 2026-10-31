# Boot flow

## Trigger

The vendor blocks third-party boot broadcasts, so NestLock relies on a persisted
`JobScheduler` job. `BootReceiver` schedules it on `LOCKED_BOOT_COMPLETED`,
`BOOT_COMPLETED`, or `MY_PACKAGE_REPLACED`, and a watchdog job covers a missed
broadcast.

Both jobs check the **Start on boot** preference before doing anything.

## One attempt per boot

`AppState` stores the boot ID and elapsed time for both attempts and successes.

- If an attempt already started for this boot, the watchdog does nothing.
- If root already succeeded for this boot, both the watchdog and manual **Root**
  stop early.

The second rule matters: running the exploit while the LKM already owns root
drives the re-enforce path into a kernel panic.

## What happens on a successful attempt

```
RootJobService
  copies LKM + ksud into app files
  starts libghostlock.so with the GLK1 profile on stdin
  watches status.txt and native.log

GhostLock
  runs the race, clears SELinux and seccomp
  hands off to a root shell

root shell
  loads the policy, copies ksud to /data/adb
  runs ksud insmod --run-stages
  cannot exec userland after enforcement

ksud
  loads the LKM
  resets its driver cache
  runs post-fs-data, services, boot-completed
  writes /data/adb/.ghostlock_stage_boot

RootJobService
  runs su -c 'id; getenforce'
  succeeds only for uid=0 in u:r:ksu:s0 with Enforcing
```

## Stage marker

The marker file prevents a second `post-fs-data` in the same boot. Module
scripts are not idempotent; a second run starts another `zygiskd`.

If the marker exists with the current boot ID, ksud prints
`Module stages already ran this boot` and returns.

## Failure handling

Each attempt is counted before the native code starts. A run that reboots the
device never reaches the failure handler, so the count has to be persisted up
front or a boot loop would never trip the guard.

After three failed boots the automatic path pauses and the app asks for a
manual **Root** tap.

## What is not automatic

Zygisk Next cannot inject an already-running zygote. On a cold boot the module
daemon starts and module scripts run, but `zygote_states` stays `0` until the
framework restarts. NestLock does not force that restart, because it would
visibly reboot the UI.

If you need full Zygisk injection on the same boot, run:

```sh
su -c /data/adb/ksud soft-reboot
```
